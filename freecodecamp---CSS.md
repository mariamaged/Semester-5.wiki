# Basic CSS

## 1. Cascading Style Sheets (inline)
 - attribute: style="styling rules"

## 2. Applying CSS rules on elements using style blocks 
 - syntax: `<style>element-name {styling rules}</style>`

## 3. Creating CSS classes using style blocks
 - syntax: `<style>.class-name {styling rules}</style>`
 - attribute: `class="class-name"`

## 4. Applying CSS rules on a unique id using style blocks

 - syntax: `<style>#id {styling rules}</style>`

## 5. Applying CSS rules on elements with certain attributes using style blocks
 - syntax: `<style>[attribute="value"] {styling rules}</style>`


## CSS Borders
 - --> clockwise from top to right to bottom to left
 - `border-property: all;`
 - `border-property: top_bottom left_right;`
 - `border-property: top right_left bottom;`
 - `border-property: top right bottom left;`

 - --> each property can be divided into individual top/right/bottom/left.
 - --> border: border-width border-style border-color;
 - --> border can be divided to border-top/border-right/border-bottom/border-left.  

 1. border-style: no other CSS borders properties will have any effect unless the border-style is set.
 - dotted;
 - dashed;
 - solid;
 - double;
 - groove;
 - ridge;
 - outset;
 - none;
 - hidden;

2. border-width:
 - using units.
 - pre-defined values: thin, medium, thick.

3. border-color: if border color is not set it inherits the color of the element.
 - using conventional color names.
 - using hex values.
 - using rgb values.
 - transparent.

4. border-radius:
 - using units.

## Styling Rules:
 1. color:
 2. width: 
 3. font-size:
 4. font-family: FAMILY_NAME, GENERIC_NAME; 
 FAMILY_NAME is case-sensitive and double quotes are needed when there is a space between. GENERIC_NAME is not case sensitive and doesn't need double quotes because they are css keywords. This includes `monospace`, `serif` and `sans-serif`.
 5. line-height:
 6. text-align:
 7. background-color:
 8. padding-top/right/left/bottom: distance from content and its border;
 9. margin-top/right/left/bottom: distance from element and another elements;
 

## Absolute Units:
 - 1cm = 10mm
 - 1in = 96px = 2.54cm = 72pt
 - 1pc = 12pt

## Relative Units:  
 - em: Relative to the font-size of the element (2em means 2 times the size of the current font).
 - rem: Relative to font-size of the root element .

## Precedence: 
 - Class declarations have higher precedence than inheritence from parent elements.
 - A class declared after another class has higher precedence.
 - ID declarations have higher precedence than class declarations.
 - inline declarations have higher precedence than id declarations.
 - !important after any styling rule has the highest precedence.

## CSS variables:
 - syntax: `--variable-name: value;`
 - usage: `var(variable-name,alternative-fallback-value);`
 - When you create a variable, it becomes available for you to use inside the element in which you create it. It also becomes available within any elements nested within it. This effect is known as cascading.
