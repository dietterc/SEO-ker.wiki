# SEO-ker Coding Standards
The following standards are to be followed by all members of the team

## Naming Standards: 
Names should be succinct and descriptive

Camel Case for methods and variables.
Eg. `myVar` or `methodName`

Socket messages are all lowercase and use dashes in the place of white-space. 
Eg: `'join-lobby'`

Static constant variables are to be uppercase

Class names have the first letter of each word capitalized

## Commenting standards
Comments are to be used for pieces of code that are more complex. They should of the be on top of the related code section, or inline, depending on readability. Methods names should be descriptive enough that they don't need any commenting, if a method is unclear in it's usage it should be renamed, or commented if there is no descriptive name possible. 

## Organization Standards

Classes are written in the same location, message handling methods are is written in the same location, and render methods are at the end of each class.

## Bracket Style
Opening brace is on same line, closing braces are on a line of their own. 
Complex React syntax can be modified from this standard for readability, at our discretion. 


## Organizational Structure
Files should be organized according to the Next.js framework specifications. This means that any pages go in /pages, server side code goes in /server, React components go in /components, utility files go in /util, images resources go in /public, tests go in /tests and styling goes in /styles.