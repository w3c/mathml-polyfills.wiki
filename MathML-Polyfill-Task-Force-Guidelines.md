Note: this is meant to be an evolving wiki page that starts with examples, moves on to possible strategies for the polyfills, and ends up with strategy/guidelines for how the polyfills should be written and work together. The focus is on polyfill writers, with a separate page eventually for those who (might) want to use the MathML polyfills.

Note: some discussion on polyfills are [in this issue](https://github.com/mathml-refresh/mathml/issues/188).

# Examples of MathML polyfills

## Existing Polyfills
* `mfenced` -- rewrite mfenced to use the equivalent MathML elements via `mrow` and `mo`.
* `ms` -- `ms` is supported in core, but not the attributes and not escaping quotes. The existing polyfill adds the quotes and escapes to the contents of the 'ms' and leaves it to core to render the 'ms'. This means that core is responsible for handling writing direction. An alternative is to put the quotes in `mo` and build an `mrow` around the `ms`. The content of the `ms` still needs to be potentially changed to handling escaping. The polyfill leaves the attrs unchanged so they can be examined if needed.
  * Because Firefox implements full MathML's 'ms', this polyfill is not compatible with Firefox or Safari.
* elementary math -- elementary math consists of many elements. The top-level ones are `mstack` and `mlondiv`. Children elements include `msrow`, `mscarries`, `mline`, and others. The current implementation converts the elementary math to an HTML table. This means it only works if the elementary math is the only content inside of the `math` element.
  * It would probably be better to use mtable. That would allow other MathML content besides elementary math inside the `math` element (that is very rare, I believe). It would allow the crossout to be done better via menclose... except that `menclose` appears to have been [deleted from core](https://github.com/mathml-refresh/mathml/issues/105#issuecomment-626180895).
  * Another implementation option might have been to use `display: inline-grid`. I didn't explore how feasible this is.
  * There was some exploration of using shadow-dom, both with a custom element and by adding a div above the mathml and attaching a shadow DOM to that. Probably better would have been to replace the elementary math with `<mtext> <div> ...`
and attach a shadow DOM to that div. Using a shadow DOM for a complex element potentially creates problems because the children of the toplevel elements have no links to what is created in the shadow DOM. `slot` unfortunately doesn't help out because it only works for direct children of the top level element (`mstack` or `mlongdiv`)     

## Not yet written polyfills based on existing issues
* `mfrac@bevelled` -- [#29](https://github.com/mathml-refresh/mathml/issues/29). This looks like it can rewrite to `mrow` with `mpadded` around the numerator to shift it up a fixed amount. "/" (maybe stretchy?) would be used for the division sign.
* `mlabeledtr` -- [#72](https://github.com/mathml-refresh/mathml/issues/72). At a minimum, this needs to turn into a `tr` with the first element (the label) dropped. But dropping the label is bad. The initial comment in the issue suggests that CSS could be used to place it properly outside the table, but I don't see how to do that and keep the baseline's aligned. The alternative is to expand the table to add an extra column at the front or end (maybe playing some games to get it to be all the way on the left/right of the page). That column is empty except for the label(s) -- care needs to be taken to make sure only one extra column is created even if there are multiple `mlabeledtr`s.
* `mpadded@"pseudo-unit"` -- [#103](https://github.com/mathml-refresh/mathml/issues/103). What is missing from core is the ability to size vertically based on the width and size horizontally based on the height or depth. Although full is not specific, a circularity where width depends on height and height on width is resolved by first calculating the intrinsic dimensions and then changing them. Potentially a polyfill could work by laying out mpadded without the attrs, getting it's bounds, and then modifying the attrs with pseudo-units to use the measured quantities in place of the pseudo-units.
* replace a character -- [#146](https://github.com/mathml-refresh/mathml/issues/146). This is about changing "-" to U+2212. Given that this would break a ton of existing MathML, it seems like a bad idea (and also trivial to do in core). It is symptomatic of a bigger issue in that there are a lot of equivalent characters. E.g, what character should be used to draw an overbar or underbar? There are several possibilities... This would be a polyfill that just changes content. Probably care needs to be taken as to when to make specific changes (e.g., the underbar/overbar change only happens in the mo parts of limits in munder/mover/munderover. Same for primes, etc. The full spec lists some equivalents.
* `maligngroup/malignmark` -- [#181](https://github.com/mathml-refresh/mathml/issues/181). Very hard to do. Might deprecate from full, so probably nothing to do unless we replace them with something else.
* `mo@accent` -- [#210](https://github.com/mathml-refresh/mathml/issues/210). The `accent` property is given in the operator dictionary and can be specified directly on mo. If core doesn't pick this out of the operator dictionary, virtually all existing MathML that uses this (which is probably a majority of munder/mover usages) will break. To write a polyfill, we would need to look at every mo that is part of a munder/mover/munderover element and see if it has the accent attr, and if not, if its content is a single character that has the accent property in the operator dictionary. If so, then set the accent/accentunder on the parent munder/mover/munderover element.

### Labeled as needing polyfills but I don't see why
* [Clarify MathML integration points #101 ](https://github.com/mathml-refresh/mathml/issues/101)

### Not labeled as needing a polyfill but likely to be desired by users
#### Line breaking/indentation
`mo` has a set of attributes used for linebreaking and also a set that is used for indentation following the linebreak. None of these are in core.

One of the linebreaking attributes is `linebreak` and has values `"auto" | "newline" | "nobreak" | "goodbreak" | "badbreak"`. For legacy reasons, `mspace` also allows `linebreak`.
`newline` forces a linebreak; this is an obvious starting point for getting linebreaking to work. The indentation after the linebreak is important; that is controlled by a number of `mo` indent attrs. 
[A reasonable linebreaking algorithm is given in the full spec](https://mathml-refresh.github.io/mathml/#presm_lbalgorithm). It is based on breaking before or after `mo` (based on the value of the `linebreakstyle` attr).
It requires knowing:
1. the block width,
2. the amount of the line that is used up to the point of the `mo`,
3. the depth in the mathml tree at the point of the `mo`,
4. the amount the next line will indent, and
5. whether a linebreak value has been specified

To do this polyfill, the polyfill will need to layout the `mrow` to be line wrapped *and* be able to determine the horizontal offset from the start of the line/mrow at each `mo` element. Maybe the result ends up using absolute positions to position (x,y) of the subsequent lines, or maybe a table is used (one line == one row in the table with columns to deal with alignment), maybe grid or flexbox layout can be used. Or maybe this is a case where a little pre-planning for supporting linebreaks in core leads to a few features that a polyfill could take advantage of such as allowing children to get a block layout.