## CSS Grid Layout

1. Set your container to `display: grid;`. 
2. Then in the same elem, to get the column and rows do `grid-template-columns` or `grid-template-rows`
3. Then you put the child elem into the grid using `grid-column or grid-row`

**Selecting your Grids**

To get the location of your grids the syntax you will use is:  
`grid-column-start:`, `grid-column-end:`, `grid-row-start:`, `grid-row-end:`.  
You can also use `grid-area` which is the combination of everything above so you do not have to keep writing it all the time. Syntax: `grid-area: 1 / 1 / 4 / 5`

**Align Self and Justify Self**

`align-self: ` aligns the item along the _column_ block.  
`justify-self: ` aligns along the _row_ block.  
The values are start, end, center, stretch. Stretch fills the entire width or height of the block.