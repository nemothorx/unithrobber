# tally marks in unicode. A rant. 

So what I want here is vertical tally marks. One through Four. (I to IIII)
However, the unicode consortium only included tally marks for One and Five
on the stated logic that:

> The original proposal included five characters for this tally mark system,
> but this proposal reduces it to two, given that three of the characters,
> which represent the digits two through four, can be handled as sequences of
> the character that represents the digit one.
-- https://unicode.org/L2/L2016/16065-tally-marks.pdf

This is in contrast to the "COUNTING ROD UNIT DIGIT" and "COUNTING ROD TENS
DIGIT" characters from the very same "Counting Rod Numerals" block having
a single glyph for groups of TWO, THREE and FOUR, and also in contast to the
obvious (to me) logic that if a block of five is a single glyph, then so is
a block of two, three and four.  The Counting Rod Numerals block can be seen
here:  http://unicode.org/charts/PDF/U1D360.pdf

Stepping into a different part of unicode, the "ROMAN NUMERAL TWO" and
"THREE" are implemented as single characters in tally style as expected.
However ROMAN NUMERAL FOUR is a glyph of "IV" style, so as a group are not
a complete substitute for the lack of tally glyphs. 

So, back to looking at that Counting Rod Numerals block, perhaps you wonder
why I dont just use COUNTING ROD TENS DIGIT TWO through DIGIT FOUR, as they
have exactly the look I seek. And indeed they do - in that reference PDF.
However, real world usage is inconsistent. 

My ubuntu desktop displays the Counting Rod Numerals block characters in
accordance with the unicode reference. However my macOS desktop displays them
differently. The horizontals are vertical and vice versa - so to get the look
correct, I would need TENS DIGIT TWO through FOUR if the terminal is linux, but
UNIT DIGIT TWO through FOUR if the terminal is macOS. 

I note that the UNIT DIGIT FIVE through NINE and TENS DIGIT FIVE through NINE have similar vertical/horizontal swaps!


    # Ubuntu 26.04: Horizontal lines stacking up
    # macOS 15 & iOS 26: vertical lines
    𝍠   1D360    COUNTING ROD UNIT DIGIT ONE
    𝍡   1D361    COUNTING ROD UNIT DIGIT TWO
    𝍢   1D362    COUNTING ROD UNIT DIGIT THREE
    𝍣   1D363    COUNTING ROD UNIT DIGIT FOUR
    𝍤   1D364    COUNTING ROD UNIT DIGIT FIVE

    # Ubuntu 26.04: single vertical line above 1,2,3,4 horizontal stack
    # macOS 15 & iOS 26: single horizontal line above, vertical descending
    𝍥   1D365    COUNTING ROD UNIT DIGIT SIX
    𝍦   1D366    COUNTING ROD UNIT DIGIT SEVEN
    𝍧   1D367    COUNTING ROD UNIT DIGIT EIGHT
    𝍨   1D368    COUNTING ROD UNIT DIGIT NINE

    # Ubuntu 26.04: vertical lines (like western tally marks)
    # macOS 15 & iOS 26: horizontal stack
    𝍩   1D369    COUNTING ROD TENS DIGIT ONE
    𝍪   1D36A    COUNTING ROD TENS DIGIT TWO
    𝍫   1D36B    COUNTING ROD TENS DIGIT THREE
    𝍬   1D36C    COUNTING ROD TENS DIGIT FOUR
    𝍭   1D36D    COUNTING ROD TENS DIGIT FIVE

    # Ubuntu 26.04: single horizontal line above 1,2,3,4 vertical lines descending 
    # macOS 15 & iOS 26: vertical line above a horizontal stack
    𝍮   1D36E    COUNTING ROD TENS DIGIT SIX
    𝍯   1D36F    COUNTING ROD TENS DIGIT SEVEN
    𝍰   1D370    COUNTING ROD TENS DIGIT EIGHT
    𝍱   1D371    COUNTING ROD TENS DIGIT NINE

    # Ubuntu 26.04: expected One and Five (four with stroke)
    # macOS & iOS 26: unknown glyphs [?]
    𝍷   1D377    TALLY MARK ONE
    𝍸   1D378    TALLY MARK FIVE

    # Ubuntu 26.04: IDEOGRAPHIC style, kind of this: "_", "T", "TF" "iTF" "iIE"
    # macOS 15 & iOS 26: unknown glyphs [?]
    𝍲   1D372    IDEOGRAPHIC TALLY MARK ONE
    𝍳   1D373    IDEOGRAPHIC TALLY MARK TWO
    𝍴   1D374    IDEOGRAPHIC TALLY MARK THREE
    𝍵   1D375    IDEOGRAPHIC TALLY MARK FOUR
    𝍶   1D376    IDEOGRAPHIC TALLY MARK FIVE

    # Ubuntu 26.04: tally mark style for 1,2,3 but IV for 4 (no serifs tho)
    # macOS 15: 1 is "I" style, 2,3 are tally style, 4 is IV style (no serif)
    # iOS 26: same as Ubuntu
    Ⅰ   2160    ROMAN NUMERAL ONE
    Ⅱ   2161    ROMAN NUMERAL TWO
    Ⅲ   2162    ROMAN NUMERAL THREE
    Ⅳ   2163    ROMAN NUMERAL FOUR

* Ubuntu and macOS tested May 2023
* Ubuntu 26.04, macOS 15 and iOS 26 (on an iPhone) tested Dec 2026



Wikipedia has a reference page with both an images of each glyph, and the
local font rendering of the same:
https://en.wiktionary.org/wiki/Appendix:Unicode/Counting_Rod_Numerals

Finally, over on omniglot, https://omniglot.com/chinese/numerals.htm the "Rod
numerals (筹 [籌] chóu)" section matches the macOS implementation, but is
clearly the closest match to the counting rods implemented in unicode, with
the alternates on that page being Shang, Suzhou, Modern Chinese Simple and
Modern Chinese Complex - all of which have obviously different logical
structure after the first three or four. 


# Solution? 

I think it's obvious that the COUNTING ROD NUMERALS unicode block simply needs
to add TALLY MARK TWO, TALLY MARK THREE and TALLY MARK FOUR. 


# Tangent note

Tangent note is related, but outside the scope of this specific rant/solution:
there are other tally mark systems in use around the world (as per mention on
https://en.wikipedia.org/wiki/Tally_marks ) that do not appear to have explicit
representation as of Unicode 15.0. It's likely that their look may be
reproducable with other box drawing characters and similar glyphs. 
