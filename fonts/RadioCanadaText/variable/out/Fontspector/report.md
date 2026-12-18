## FontSpector report

fontspector version: 1.7.1






## Check results




<details><summary>[4] </summary>
<div>


<details>
    <summary>🔥 <b>FAIL</b> Checking OS/2 usWinAscent & usWinDescent (family/win_ascent_and_descent)</summary>
    <div>








- 🔥 **FAIL** OS/2.usWinAscent value should be equal or greater than 1123, but got 950 instead. [code: ascent]
  
  


- 🔥 **FAIL** OS/2.usWinDescent value should be equal or greater than 310, but got 250 instead. [code: descent]
  
  


- 🔥 **FAIL** OS/2.usWinAscent value should be equal or greater than 1123, but got 950 instead. [code: ascent]
  
  


- 🔥 **FAIL** OS/2.usWinDescent value should be equal or greater than 310, but got 250 instead. [code: descent]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check for codepoints not covered by METADATA subsets. (googlefonts/metadata/unreachable_subsetting)</summary>
    <div>








- ⚠️ **WARN** RadioCanadaText-Italic[wdth,wght].ttf: The following codepoints supported by the font are not covered by any subsets defined in the font's metadata file, and will never be served. You can solve this by either manually adding additional subset declarations to METADATA.pb, or by editing the glyphset definitions.

* U+02D8 BREVE: try adding one of: canadian-aboriginal, yi
* U+02D9 DOT ABOVE: try adding one of: canadian-aboriginal, yi
* U+02DB OGONEK: try adding one of: yi, canadian-aboriginal
* U+0302 COMBINING CIRCUMFLEX ACCENT: try adding one of: tifinagh, math, coptic, cherokee
* U+0306 COMBINING BREVE: try adding one of: tifinagh, old-permic
* U+0307 COMBINING DOT ABOVE: try adding one of: malayalam, todhri, duployan, coptic, syriac, tai-le, tifinagh, hebrew, math, old-permic, canadian-aboriginal
* U+030A COMBINING RING ABOVE: try adding one of: syriac, duployan
* U+030B COMBINING DOUBLE ACUTE ACCENT: try adding one of: osage, cherokee
* U+030C COMBINING CARON: try adding one of: tai-le, cherokee
... and 36 others

Or you can add the above codepoints to one of the subsets supported by the font: latin-ext, latin [code: unreachable-subsetting]
  
  


- ⚠️ **WARN** RadioCanadaText[wdth,wght].ttf: The following codepoints supported by the font are not covered by any subsets defined in the font's metadata file, and will never be served. You can solve this by either manually adding additional subset declarations to METADATA.pb, or by editing the glyphset definitions.

* U+02D8 BREVE: try adding one of: canadian-aboriginal, yi
* U+02D9 DOT ABOVE: try adding one of: canadian-aboriginal, yi
* U+02DB OGONEK: try adding one of: yi, canadian-aboriginal
* U+0302 COMBINING CIRCUMFLEX ACCENT: try adding one of: tifinagh, math, coptic, cherokee
* U+0306 COMBINING BREVE: try adding one of: tifinagh, old-permic
* U+0307 COMBINING DOT ABOVE: try adding one of: malayalam, todhri, duployan, coptic, syriac, tai-le, tifinagh, hebrew, math, old-permic, canadian-aboriginal
* U+030A COMBINING RING ABOVE: try adding one of: syriac, duployan
* U+030B COMBINING DOUBLE ACUTE ACCENT: try adding one of: osage, cherokee
* U+030C COMBINING CARON: try adding one of: tai-le, cherokee
... and 36 others

Or you can add the above codepoints to one of the subsets supported by the font: latin-ext, latin [code: unreachable-subsetting]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Check for presence of an ARTICLE.en_us.html file (googlefonts/description/has_article)</summary>
    <div>








- ℹ️ **INFO** This font doesn't have an ARTICLE.en_us.html file. [code: missing-article]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Check axis ordering on the STAT table. (googlefonts/STAT/axis_order)</summary>
    <div>








- ℹ️ **INFO** None of the fonts lack a STAT table.

	And these are the most common STAT axis orderings:
	wdth-wght-ital: 2 [code: summary]
  
  

</div>
</details>


</div>
</details>


<details><summary>[23] RadioCanadaText-Italic[wdth,wght].ttf</summary>
<div>


<details>
    <summary>🔥 <b>FAIL</b> Check base characters have non-zero advance width. (base_has_width)</summary>
    <div>








- 🔥 **FAIL** The following glyphs had zero advance width:

* uni02C9 (Some(713)) [code: zero-width-bases]
  
  

</div>
</details>





<details>
    <summary>🔥 <b>FAIL</b> Combined length of family and style must not exceed 32 characters. (name/family_and_style_max_length)</summary>
    <div>








- 🔥 **FAIL** Variable font instance name 'Radio Canada Text SemiBold Italic' formed by space-separated concatenation of font family name (nameID FAMILY_NAME) and instance subfamily nameID SemiBold Italic exceeds 32 characterss (1 characters too long).

This has been found to cause shaping issues for some accented letters in Microsoft Word on Windows 10 and 11. [code: instance-too-long]
  
  

</div>
</details>





<details>
    <summary>🔥 <b>FAIL</b> Checking OS/2 Metrics match hhea Metrics. (os2_metrics_match_hhea)</summary>
    <div>








- 🔥 **FAIL** OS/2 sTypoLineGap (295) and hhea lineGap (0) must be equal. [code: lineGap]
  
  

</div>
</details>





<details>
    <summary>🔥 <b>FAIL</b> Check font follows the Google Fonts vertical metric schema (googlefonts/vertical_metrics)</summary>
    <div>








- 🔥 **FAIL** OS/2.sTypoLineGap is 295; it should be 0 [code: bad-OS/2.sTypoLineGap]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check if each glyph has the recommended amount of contours. (contour_count)</summary>
    <div>








- ⚠️ **WARN** This check inspects the glyph outlines and detects the total number of contours in each of them. The expected values are
     inferred from the typical amounts of contours observed in a
     large collection of reference font families. The divergences
     listed below may simply indicate a significantly different
     design on some of your glyphs. On the other hand, some of these
     may flag actual bugs in the font such as glyphs mapped to an
     incorrect codepoint. Please consider reviewing the design and
     codepoint assignment of these to make sure they are correct.


    The following glyphs do not have the recommended number of contours:
* Gcaron (U+01E6): found 5, expected one of: [2, 3, 4]
* Ibreve (U+012C): found 4, expected one of: [2, 3, 6]
* Idotaccent (U+0130): found 4, expected one of: [2, 3, 6]
* uni1ECA (U+1ECA): found 4, expected one of: [2, 3, 6]
* Imacron (U+012A): found 4, expected one of: [2, 3, 6]
* Itilde (U+0128): found 4, expected one of: [2, 3, 6]
* Jcircumflex (U+0134): found 4, expected one of: [2, 3, 6]
* uni0394 (U+0394): found 3, expected one of: [2]
* one (U+0031): found 3, expected one of: [1, 2, 5]
... and 18 others [code: contour-count]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Are there caret positions declared for every ligature? (ligature_carets)</summary>
    <div>








- ⚠️ **WARN** This font lacks caret position values for ligature glyphs on its GDEF table. [code: lacks-caret-pos]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Checking Vertical Metric linegaps. (linegaps)</summary>
    <div>








- ⚠️ **WARN** OS/2 sTypoLineGap is not equal to 0. [code: OS/2]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure variable fonts include an avar table. (mandatory_avar_table)</summary>
    <div>








- ⚠️ **WARN** The font does not include an avar table.  If the progression rates of axes is linear and no user-mapping is expected, this is fine, and this check can be ignored or excluded. [code: missing-avar]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure indic fonts have the Indian Rupee Sign glyph. (rupee)</summary>
    <div>








- ⚠️ **WARN** Font is missing the Indian Rupee Sign glyph. Please add a glyph for Indian Rupee Sign (₹) at codepoint U+20B9. [code: missing-rupee]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Does the font contain a soft hyphen? (soft_hyphen)</summary>
    <div>








- ⚠️ **WARN** This font has a 'Soft Hyphen' character. [code: softhyphen]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check font contains no unreachable glyphs (unreachable_glyphs)</summary>
    <div>








- ⚠️ **WARN** The following glyphs could not be reached by codepoint or substitution rules:

* NULL
* IJacute
* ijacute [code: unreachable-glyphs]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Shapes languages in all GF glyphsets. (googlefonts/glyphsets/shape_languages)</summary>
    <div>








- ⚠️ **WARN** Warning language shaping:

| Message                                                               | Languages                    |
|-----------------------------------------------------------------------|------------------------------|
| Auxiliary orthography codepoints:                                     | * en_Latn (English)          |
|   The following auxiliary characters are missing from the font: ʻ     |                              |
| Auxiliary orthography codepoints:                                     | * fi_Latn (Finnish)          |
|   The following auxiliary characters are missing from the font: Ǥ     |                              |
|   The following auxiliary characters are missing from the font: Ȟ     |                              |
|   The following auxiliary characters are missing from the font: Ǩ     |                              |
|   The following auxiliary characters are missing from the font: Ʒ     |                              |
|   The following auxiliary characters are missing from the font: Ǯ     |                              |
|   The following auxiliary characters are missing from the font: ǥ     |                              |
|   The following auxiliary characters are missing from the font: ȟ     |                              |
|   The following auxiliary characters are missing from the font: ǩ     |                              |
|   The following auxiliary characters are missing from the font: ʒ     |                              |
|   The following auxiliary characters are missing from the font: ǯ     |                              |
| Auxiliary orthography codepoints:                                     | * lt_Latn (Lithuanian)       |
|   Shaper didn't attach tildecomb to M when shaping the text 'M̃'       |                              |
|   Shaper didn't attach acutecomb to Uogonek when shaping the text 'Ų́' |                              |
|   Shaper didn't attach tildecomb to Uogonek when shaping the text 'Ų̃' |                              |
|   Shaper didn't attach acutecomb to eogonek when shaping the text 'ę́' |                              |
|   Shaper didn't attach tildecomb to eogonek when shaping the text 'ę̃' |                              |
|   Shaper didn't attach acutecomb to iogonek when shaping the text 'į́' |                              |
|   Shaper didn't attach uni0307 to iogonek when shaping the text 'į̇́'   |                              |
|   Shaper didn't attach acutecomb to uni0307 when shaping the text 'į̇́' |                              |
|   Shaper didn't attach tildecomb to iogonek when shaping the text 'į̃' |                              |
|   Shaper didn't attach uni0307 to iogonek when shaping the text 'į̇̃'   |                              |
|   Shaper didn't attach tildecomb to uni0307 when shaping the text 'į̇̃' |                              |
| Auxiliary orthography codepoints:                                     | * fr_Latn (French)           |
|   The following auxiliary characters are missing from the font: Ǔ     |                              |
|   The following auxiliary characters are missing from the font: ſ     |                              |
|   The following auxiliary characters are missing from the font: ǔ     |                              |
| Auxiliary orthography codepoints:                                     | * de_Latn (German)           |
|   The following auxiliary characters are missing from the font: ſ     |                              |
| Auxiliary orthography codepoints:                                     | * nb_Latn (Norwegian Bokmål) |
|   The following auxiliary characters are missing from the font: Ǎ     |                              |
|   The following auxiliary characters are missing from the font: ǎ     |                              | [code: warning-language-shaping]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Font has correct separator glyphs? (googlefonts/separator_glyphs)</summary>
    <div>








- ⚠️ **WARN** Missing separator glyph U+2028 [code: missing-separator-glyphs]
  
  


- ⚠️ **WARN** Missing separator glyph U+2029 [code: missing-separator-glyphs]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure dotted circle glyph is present and can attach marks. (dotted_circle)</summary>
    <div>








- ⚠️ **WARN** No dotted circle glyph present [code: missing-dotted-circle]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure soft_dotted characters lose their dot when combined with marks that
replace the dot. (soft_dotted)</summary>
    <div>








- ⚠️ **WARN** The dot of soft dotted characters used in orthographies _must_ disappear in the following strings:

* į́
* į̂
* į̃
* į̄
* į̀
* į̌
* ị́
* ị̂
* ị̃
... and 2 othersThe dot of soft dotted characters _should_ disappear in other cases, for example:

* į̇
* į̋
* į̆
* į̊
* į̈
* ị̇
* ị̋
* ị̌
* ị̆
... and 2 others [code: soft-dotted]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Are there any misaligned on-curve points? (outline_alignment_miss)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have on-curve points which have potentially incorrect y coordinates:

* - G (U+0047): X=394,Y=1 (should be at baseline 0?)
* - Gbreve (U+011E): X=394,Y=1 (should be at baseline 0?)
* - Gcaron (U+01E6): X=394,Y=1 (should be at baseline 0?)
* - Gcircumflex (U+011C): X=394,Y=1 (should be at baseline 0?)
* - uni0122 (U+0122): X=394,Y=1 (should be at baseline 0?)
* - Gdotaccent (U+0120): X=394,Y=1 (should be at baseline 0?)
* - germandbls (U+00DF): X=491.5,Y=691 (should be at cap-height 690?)
* - pi (U+03C0): X=368.5,Y=1.5 (should be at baseline 0?)
* - two (U+0032): X=272.5,Y=688 (should be at cap-height 690?)
... and 7 others [code: found-misalignments]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check there are no overlapping path segments (overlapping_path_segments)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have overlapping path segments:

* f_f: Line(Line { p0: (390.0, 442.0), p1: (405.0, 515.0) }) has the same coordinates as a previous segment.
* f_f_i: Line(Line { p0: (390.0, 442.0), p1: (405.0, 515.0) }) has the same coordinates as a previous segment.
* f_f_ij: Line(Line { p0: (390.0, 442.0), p1: (405.0, 515.0) }) has the same coordinates as a previous segment.
* f_f_l: Line(Line { p0: (390.0, 442.0), p1: (405.0, 515.0) }) has the same coordinates as a previous segment.
* guillemotleft (U+00AB): Line(Line { p0: (35.0, 250.0), p1: (46.0, 294.0) }) has the same coordinates as a previous segment.
* guillemotleft (U+00AB): Line(Line { p0: (233.0, 250.0), p1: (244.0, 294.0) }) has the same coordinates as a previous segment.
* guillemotright (U+00BB): Line(Line { p0: (257.0, 288.0), p1: (247.0, 243.0) }) has the same coordinates as a previous segment.
* guillemotright (U+00BB): Line(Line { p0: (455.0, 288.0), p1: (445.0, 243.0) }) has the same coordinates as a previous segment.
* guilsinglleft (U+2039): Line(Line { p0: (35.0, 250.0), p1: (46.0, 294.0) }) has the same coordinates as a previous segment.
... and 7 others [code: overlapping-path-segments]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure fonts have ScriptLangTags declared on the 'meta' table. (googlefonts/meta/script_lang_tags)</summary>
    <div>








- ⚠️ **WARN** This font file does not have a 'meta' table. [code: lacks-meta-table]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Checking OS/2 fsSelection value. (opentype/xavgcharwidth)</summary>
    <div>








- ℹ️ **INFO** OS/2 xAvgCharWidth is 567 but it should be 566 which corresponds to the average of the widths of all glyphs in the font. These are similar values, which may be a symptom of the slightly different calculation of the xAvgCharWidth value in font editors. There's further discussion on this at https://github.com/fonttools/fontbakery/issues/1622 [code: xAvgCharWidth-close]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Show hinting filesize impact. (hinting_impact)</summary>
    <div>








- ℹ️ **INFO** Hinting filesize impact:

 |               | RadioCanadaText-Italic[wdth,wght].ttf     |
 |:------------- | ---------------:|
 | Dehinted Size | 144124 |
 | Hinted Size   | 144148   |
 | Increase      | 24      |
 | Change        | 0.0 %  | [code: size-impact]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Font contains all required tables? (required_tables)</summary>
    <div>








- ℹ️ **INFO** This font contains the following optional tables:

    loca
    prep
    GPOS
    GSUB
    gasp [code: optional-tables]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Is the Grid-fitting and Scan-conversion Procedure ('gasp') table
set to optimize rendering? (googlefonts/gasp)</summary>
    <div>








- ℹ️ **INFO** These are the ppm ranges declared on the gasp table:

| PPM <= 65535 | - Use grid-fitting                                    |
|              | 	- Use grayscale rendering                            |
|              | 	- Use gridfitting with ClearType symmetric smoothing |
|              | 	- Use smoothing along multiple axes with ClearType®  |
|--------------|-------------------------------------------------------|
 [code: ranges]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Font has old ttfautohint applied? (googlefonts/old_ttfautohint)</summary>
    <div>








- ℹ️ **INFO** Could not detect which version of ttfautohint was used in this font. It is typically specified as a comment in the font version entries of the 'name' table. Such font version strings are currently: Version 1.400 [code: version-not-detected]
  
  

</div>
</details>


</div>
</details>


<details><summary>[21] RadioCanadaText[wdth,wght].ttf</summary>
<div>


<details>
    <summary>🔥 <b>FAIL</b> Check base characters have non-zero advance width. (base_has_width)</summary>
    <div>








- 🔥 **FAIL** The following glyphs had zero advance width:

* uni02C9 (Some(713)) [code: zero-width-bases]
  
  

</div>
</details>





<details>
    <summary>🔥 <b>FAIL</b> Checking OS/2 Metrics match hhea Metrics. (os2_metrics_match_hhea)</summary>
    <div>








- 🔥 **FAIL** OS/2 sTypoLineGap (295) and hhea lineGap (0) must be equal. [code: lineGap]
  
  

</div>
</details>





<details>
    <summary>🔥 <b>FAIL</b> Check font follows the Google Fonts vertical metric schema (googlefonts/vertical_metrics)</summary>
    <div>








- 🔥 **FAIL** OS/2.sTypoLineGap is 295; it should be 0 [code: bad-OS/2.sTypoLineGap]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check if each glyph has the recommended amount of contours. (contour_count)</summary>
    <div>








- ⚠️ **WARN** This check inspects the glyph outlines and detects the total number of contours in each of them. The expected values are
     inferred from the typical amounts of contours observed in a
     large collection of reference font families. The divergences
     listed below may simply indicate a significantly different
     design on some of your glyphs. On the other hand, some of these
     may flag actual bugs in the font such as glyphs mapped to an
     incorrect codepoint. Please consider reviewing the design and
     codepoint assignment of these to make sure they are correct.


    The following glyphs do not have the recommended number of contours:
* Gcaron (U+01E6): found 5, expected one of: [2, 3, 4]
* Ibreve (U+012C): found 4, expected one of: [2, 3, 6]
* Idotaccent (U+0130): found 4, expected one of: [2, 3, 6]
* uni1ECA (U+1ECA): found 4, expected one of: [2, 3, 6]
* Imacron (U+012A): found 4, expected one of: [2, 3, 6]
* Itilde (U+0128): found 4, expected one of: [2, 3, 6]
* Jcircumflex (U+0134): found 4, expected one of: [2, 3, 6]
* rcaron (U+0159): found 4, expected one of: [2, 3, 6]
* ucircumflex (U+00FB): found 4, expected one of: [2, 3, 6]
... and 20 others [code: contour-count]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Are there caret positions declared for every ligature? (ligature_carets)</summary>
    <div>








- ⚠️ **WARN** This font lacks caret position values for ligature glyphs on its GDEF table. [code: lacks-caret-pos]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Checking Vertical Metric linegaps. (linegaps)</summary>
    <div>








- ⚠️ **WARN** OS/2 sTypoLineGap is not equal to 0. [code: OS/2]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure variable fonts include an avar table. (mandatory_avar_table)</summary>
    <div>








- ⚠️ **WARN** The font does not include an avar table.  If the progression rates of axes is linear and no user-mapping is expected, this is fine, and this check can be ignored or excluded. [code: missing-avar]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure indic fonts have the Indian Rupee Sign glyph. (rupee)</summary>
    <div>








- ⚠️ **WARN** Font is missing the Indian Rupee Sign glyph. Please add a glyph for Indian Rupee Sign (₹) at codepoint U+20B9. [code: missing-rupee]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Does the font contain a soft hyphen? (soft_hyphen)</summary>
    <div>








- ⚠️ **WARN** This font has a 'Soft Hyphen' character. [code: softhyphen]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check font contains no unreachable glyphs (unreachable_glyphs)</summary>
    <div>








- ⚠️ **WARN** The following glyphs could not be reached by codepoint or substitution rules:

* NULL
* IJacute
* ijacute [code: unreachable-glyphs]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Shapes languages in all GF glyphsets. (googlefonts/glyphsets/shape_languages)</summary>
    <div>








- ⚠️ **WARN** Warning language shaping:

| Message                                                               | Languages                    |
|-----------------------------------------------------------------------|------------------------------|
| Auxiliary orthography codepoints:                                     | * lt_Latn (Lithuanian)       |
|   Shaper didn't attach tildecomb to M when shaping the text 'M̃'       |                              |
|   Shaper didn't attach acutecomb to Uogonek when shaping the text 'Ų́' |                              |
|   Shaper didn't attach tildecomb to Uogonek when shaping the text 'Ų̃' |                              |
|   Shaper didn't attach acutecomb to eogonek when shaping the text 'ę́' |                              |
|   Shaper didn't attach tildecomb to eogonek when shaping the text 'ę̃' |                              |
|   Shaper didn't attach acutecomb to iogonek when shaping the text 'į́' |                              |
|   Shaper didn't attach uni0307 to iogonek when shaping the text 'į̇́'   |                              |
|   Shaper didn't attach acutecomb to uni0307 when shaping the text 'į̇́' |                              |
|   Shaper didn't attach tildecomb to iogonek when shaping the text 'į̃' |                              |
|   Shaper didn't attach uni0307 to iogonek when shaping the text 'į̇̃'   |                              |
|   Shaper didn't attach tildecomb to uni0307 when shaping the text 'į̇̃' |                              |
|   Shaper didn't attach tildecomb to m when shaping the text 'm̃'       |                              |
| Auxiliary orthography codepoints:                                     | * nb_Latn (Norwegian Bokmål) |
|   The following auxiliary characters are missing from the font: Ǎ     |                              |
|   The following auxiliary characters are missing from the font: ǎ     |                              |
| Auxiliary orthography codepoints:                                     | * de_Latn (German)           |
|   The following auxiliary characters are missing from the font: ſ     |                              |
| Auxiliary orthography codepoints:                                     | * en_Latn (English)          |
|   The following auxiliary characters are missing from the font: ʻ     |                              |
| Auxiliary orthography codepoints:                                     | * fi_Latn (Finnish)          |
|   The following auxiliary characters are missing from the font: Ǥ     |                              |
|   The following auxiliary characters are missing from the font: Ȟ     |                              |
|   The following auxiliary characters are missing from the font: Ǩ     |                              |
|   The following auxiliary characters are missing from the font: Ʒ     |                              |
|   The following auxiliary characters are missing from the font: Ǯ     |                              |
|   The following auxiliary characters are missing from the font: ǥ     |                              |
|   The following auxiliary characters are missing from the font: ȟ     |                              |
|   The following auxiliary characters are missing from the font: ǩ     |                              |
|   The following auxiliary characters are missing from the font: ʒ     |                              |
|   The following auxiliary characters are missing from the font: ǯ     |                              |
| Auxiliary orthography codepoints:                                     | * fr_Latn (French)           |
|   The following auxiliary characters are missing from the font: Ǔ     |                              |
|   The following auxiliary characters are missing from the font: ſ     |                              |
|   The following auxiliary characters are missing from the font: ǔ     |                              | [code: warning-language-shaping]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Font has correct separator glyphs? (googlefonts/separator_glyphs)</summary>
    <div>








- ⚠️ **WARN** Missing separator glyph U+2028 [code: missing-separator-glyphs]
  
  


- ⚠️ **WARN** Missing separator glyph U+2029 [code: missing-separator-glyphs]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure dotted circle glyph is present and can attach marks. (dotted_circle)</summary>
    <div>








- ⚠️ **WARN** No dotted circle glyph present [code: missing-dotted-circle]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure soft_dotted characters lose their dot when combined with marks that
replace the dot. (soft_dotted)</summary>
    <div>








- ⚠️ **WARN** The dot of soft dotted characters used in orthographies _must_ disappear in the following strings:

* ị̄
* ị́
* ị̃
* ị̂
* ị̀
* į̄
* į́
* į̌
* į̃
... and 2 othersThe dot of soft dotted characters _should_ disappear in other cases, for example:

* ị̈
* ị̋
* ị̊
* ị̌
* ị̇
* ị̆
* į̈
* į̋
* į̊
... and 2 others [code: soft-dotted]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Are there any misaligned on-curve points? (outline_alignment_miss)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have on-curve points which have potentially incorrect y coordinates:

* - Aring (U+00C5): X=328,Y=948 (should be at ascender 950?)
* - Aringacute (U+01FA): X=328,Y=948 (should be at ascender 950?)
* - IJ (U+0132): X=356,Y=-1 (should be at baseline 0?)
* - Uring (U+016E): X=353,Y=948 (should be at ascender 950?)
* - ae (U+00E6): X=694.5,Y=2.5 (should be at baseline 0?)
* - aeacute (U+01FD): X=694.5,Y=2.5 (should be at baseline 0?)
* - e (U+0065): X=394.5,Y=2.5 (should be at baseline 0?)
* - eacute (U+00E9): X=394.5,Y=2.5 (should be at baseline 0?)
* - ebreve (U+0115): X=394.5,Y=2.5 (should be at baseline 0?)
... and 17 others [code: found-misalignments]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check there are no overlapping path segments (overlapping_path_segments)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have overlapping path segments:

* f_f: Line(Line { p0: (356.0, 435.0), p1: (356.0, 515.0) }) has the same coordinates as a previous segment.
* f_f_i: Line(Line { p0: (356.0, 435.0), p1: (356.0, 515.0) }) has the same coordinates as a previous segment.
* f_f_ij: Line(Line { p0: (356.0, 435.0), p1: (356.0, 515.0) }) has the same coordinates as a previous segment.
* f_f_l: Line(Line { p0: (356.0, 435.0), p1: (356.0, 515.0) }) has the same coordinates as a previous segment.
* cent (U+00A2): Line(Line { p0: (365.0, 280.0), p1: (289.0, 280.0) }) has the same coordinates as a previous segment.
* dollar (U+0024): Line(Line { p0: (349.0, 340.0), p1: (273.0, 364.0) }) has the same coordinates as a previous segment. [code: overlapping-path-segments]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure fonts have ScriptLangTags declared on the 'meta' table. (googlefonts/meta/script_lang_tags)</summary>
    <div>








- ⚠️ **WARN** This font file does not have a 'meta' table. [code: lacks-meta-table]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Show hinting filesize impact. (hinting_impact)</summary>
    <div>








- ℹ️ **INFO** Hinting filesize impact:

 |               | RadioCanadaText[wdth,wght].ttf     |
 |:------------- | ---------------:|
 | Dehinted Size | 136920 |
 | Hinted Size   | 136944   |
 | Increase      | 24      |
 | Change        | 0.0 %  | [code: size-impact]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Font contains all required tables? (required_tables)</summary>
    <div>








- ℹ️ **INFO** This font contains the following optional tables:

    loca
    prep
    GPOS
    GSUB
    gasp [code: optional-tables]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Is the Grid-fitting and Scan-conversion Procedure ('gasp') table
set to optimize rendering? (googlefonts/gasp)</summary>
    <div>








- ℹ️ **INFO** These are the ppm ranges declared on the gasp table:

| PPM <= 65535 | - Use grid-fitting                                    |
|              | 	- Use grayscale rendering                            |
|              | 	- Use gridfitting with ClearType symmetric smoothing |
|              | 	- Use smoothing along multiple axes with ClearType®  |
|--------------|-------------------------------------------------------|
 [code: ranges]
  
  

</div>
</details>





<details>
    <summary>ℹ️ <b>INFO</b> Font has old ttfautohint applied? (googlefonts/old_ttfautohint)</summary>
    <div>








- ℹ️ **INFO** Could not detect which version of ttfautohint was used in this font. It is typically specified as a comment in the font version entries of the 'name' table. Such font version strings are currently: Version 1.400 [code: version-not-detected]
  
  

</div>
</details>


</div>
</details>






### Summary

| 🔥 FAIL | ⚠️ WARN | ℹ️ INFO | ✅ PASS | ⏩ SKIP | 
| ---|---|---|---|---|
| 11 | 32 | 11 | 226 | 84 | 
| 3% | 9% | 3% | 63% | 23% | 



