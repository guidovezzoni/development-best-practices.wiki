In order to format dates and times we should use whatever format Android provides for the specific Locale (language and country). This way we will always have the most suitable format for each country supported by the operating system.
Currently Android provides [4 formats](https://developer.android.com/reference/java/text/DateFormat), the exact result depends on the locale, but generally:
1. SHORT is completely numeric, such as 12.13.52 or 3:30pm
2. MEDIUM is longer, such as Jan 12, 1952
3. LONG is longer, such as January 12, 1952 or 3:30:32pm
4. FULL is pretty completely specified, such as Tuesday, April 12, 1952 AD or 3:30:42pm PST. 

Same example:
<Add example table>

Consideration:
1. Using the OS recommended formats will guarantee a reasonable formatting for any Locale
2. Custom formatting might clash with other country formatting when supporting other markets etc
3. Designers should prioritise OS recommendation rather than custom implementation. If design requires a SHORT format with 4 digits year - and that is not usually supported - then the designer should be told what are the Android OS recommendations