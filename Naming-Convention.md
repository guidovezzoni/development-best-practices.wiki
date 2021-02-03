# Rules and Guidelines for naming conventions

## Acronyms
There is an unwritten rule that acronyms should be treated as regular words, for a number of reasons - although there are not strong opinions about that.
Some of the reasons are:
* consistency with the camelCasing or PascalCasing
* issues with multiple acronyms/abbreviations: f.i. XmlRefId is much more readable than XMLREFID

Here are some resources:
* https://stackoverflow.com/questions/15526107/acronyms-in-camelcase
* https://www.approxion.com/capital-offenses-how-to-handle-abbreviations-in-camelcase/

I personally prefer to treat all acronyms as words, but other solutions might be acceptable too as long as they apply to the whole codebase and team.

## Abbreviations
Abbreviations should be avoided because make code less readable and more prone to misunderstanding, for example:
* label could be `l` or `lbl` or `lab` depending on the code author
* `sw` could be switch or could be ScrollView or SearchView or SurfaceView
So the apparent gain in readability actually adds confusion and the reader will actually stop, think at what `swMain` really refers to rather than trying to understand the logic of the code.

Abbreviation for variable types (also known as Hungarian Notation) are widely discouraged - see [Wikipedia's Hungarian notation page](https://en.wikipedia.org/wiki/Hungarian_notation#Disadvantages)

Abbreviation for UI elements could also be considered a sort of Hungarian notation and it shares some of the same disadvantages:
* It makes code less readable, by obfuscating the purpose of the variable with needless type and scoping prefixes
* It may lead to inconsistency when code is modified - for example a LinearLayout is changed to another layout, the name of its instance and potentially other methods r variable linking its name will have to be updated
* It reduces the benefits of using code editors that support completion on variable names, for the programmer has to input the type specifier first, which is more likely to collide with other variables than when using other naming schemes
* The additional type information can insufficiently replace more descriptive names. E.g. llUser does not tell the reader what it is. userProfileLayout might be a more descriptive name.
* When names are sufficiently descriptive, the additional type information can be redundant making the code less readable
* It's harder to remember the names

(Source [Wikipedia's Hungarian notation page](https://en.wikipedia.org/wiki/Hungarian_notation#Disadvantages))

Some quotes about code readability:
* Code is written to be read by humans, not computers
* Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live
* “Any fool can write code that a computer can understand. Good programmers write code that humans can understand.” -- Martin Fowler, "Refactoring: Improving the Design of Existing Code"

(Source [Are short abbreviated method/function names that don't use full words bad practice or a matter of style?](https://softwareengineering.stackexchange.com/questions/46894/are-short-abbreviated-method-function-names-that-dont-use-full-words-bad-practi) )