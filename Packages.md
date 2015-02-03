# jquery
### Returns an array of elements with the given IDs
`q( ... );`
> Example:

`q(``"main"``,`` "foo"``, ``"bar"``);`

`=> [ div#main, span#foo, input#bar ]`
### Asserts that a selection matches the given IDs
`t( testName, selector, [ "array", "of", "ids" ] );`
> Example:
`
t(``"Check for something"``,`` "//[a]"``, [``"foo"``,`` "baar"``]);`
***