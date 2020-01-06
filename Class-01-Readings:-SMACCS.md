## What is Float? ##

It is a postioning property for CCS. Ex: `float: left;`

- an example of float is allowing your text to wrap around your images instead of just going through the image.
- float stays in the flow of the webpage and can affect other elements unlike absolute positioning.

There are four float values:
1. left
2. right
3. none - makes element not float
4. inherit - sets the float value from the parent element

**Clearing a Float**  
`clear: ____;` is the sister property. It does not let the element be adjacent to the floated element, but will move itself down.  
Four values are: 
1. left
2. right
3. both - clears floats from each side
4. none - default, usually unnecessary

**Techniques to clear floats**  
Easiest way would be to `clear: both;` if you know what the next elem is. Other ways are: 
1. Empty div method: create and empty div and clear it. But looked down upon.
2. Overflow Method: setting the overflow property(auto or hidden) on the parent elem. It will get bigger to contain the floated elem. Be careful of hiding content or adding scrollbars.
3. Easy Clearing Method: it is a psuedo selector using `:after`. Just add an additional class to the parent and apply it to the css.  


## Responsive Web Design ##
It is the practiec of making a website that works on every device possible. No matter the size.

**Flexible Layouts**  
Building a website with a flexible grid that can resize to any width. Used using relative length unites such as percentages or em units.  

Formula that takes the target width, dividing it by the width of the parent and getting the relative width result:  
`target / context = result`  
px of target elem divided by px of parent = relative size (percentage)  

**Media Queries**  
Provides to ability of specify diff. styles for different browsers using `@media` in the style sheet.  
- media queries include a media type such as: all, screen, print, tv, braille.
- the type includes media feature and values that are either true or false. If true, styles are applied. If not, the styles are ignored.

*Local Operators*  
Three different logical operators:
 1. and - allows extra condition to be added. 
 2. not - specifies any query but the one identified
 3. only - hides styles from devices/brosers that do not support media queries. 

 *Height and Width Media Features*  
 Can be prefixed with min or max.  
Ex: `@media all and (min-width: 320px{...})`  

 *Orientation Media Feature*  
 Can make the device in landscape or portrait orientation.  
Ex: ` @media all and (orientation:landscape) {...}`  

 **Mobile First**  
 Using styles for smaller viewports as the default then use media queries to add styles as it grows.  
 Ex: `@media screen and (min-width:300px){...}`  

 When styling, it's good to avoid shadows, gradients, transforms, and animation as they have take awhile to load and drain battery. 



[Resource](https://css-tricks.com/all-about-floats/)