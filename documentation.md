The library will help to read html-files and to load webpages.  Here is an example:
`
var htmlReader = require("htmlReader");

var html = "<html><head><title>This is html</title></head><body>This page is written in html</body></html>";
var element = new htmlReader.htmlElement(html);

console.log("The title value: " + element.childNodes[0].childNodes[0].value);
//The title value: This is html

console.log("The body-element: " + element.childNodes[1].rawHTML);
//The body-element: <body>This page is written in html</body>

console.log("The whole html-elemnt: " + element.rawHTML);
//The whole html-elemnt: <html><head><title>This is html</title></head><body>This page is written in html</body></html>
`

The childNode is an array of other htmlElements under the current htmlElement. This is how you easy can read a html element.  You can also pick use the function `getChildNode()` to pick spesiffic childNodes and find it by the type of the htmlElement.
`
var htmlReader = require("htmlReader");

var html = "<html><head><title>This is html</title></head><body>This page is written in html</body></html>";
var element = new htmlReader.htmlElement(html);

console.log("The title value: " + element.childNodes[0].getChildNode("title").value);
//The title value: This is html

console.log("The body-element: " + element.getChildNode("body").rawHTML);
//The body-element: <body>This page is written in html</body>

console.log("The whole html-elemnt: " + element.rawHTML);
//The whole html-elemnt: <html><head><title>This is html</title></head><body>This page is written in html</body></html>
`

If it is more elements with the same type you will only get the first.  However if you use a second argument you can specify it.
`
console.log(element.getChildNode("head", 0));
//returns the head element
`

If you want the type of a html element you find the element and add `.type`.
`
var htmlReader = require("htmlReader");

var html = "<html><head><title>This is html</title></head><body>This page is written in html</body></html>";
var element = new htmlReader.htmlElement(html);

console.log(element.childNodes[0].childNodes[0].type);
//title
`