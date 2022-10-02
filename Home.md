
# **React Component Code Review**

***

## **Introduction**

***

Based on the code below answer the following queries:

1. Explain what the simple List component does.
2. What problems / warnings are there with code?
3. Please fix, optimize, and/or modify the component as much as you think is necessary.

## Code

`import React, { useState, useEffect, memo } from "react";`
`import PropTypes from "prop-types";`

`// List Component`
`const WrappedListComponent = ({ items }) => {`
  `const [selectedIndex, setSelectedIndex] = useState();`

  `useEffect(() => {`
    `setSelectedIndex(false);`
  `}, [items]);`

  `const handleClick = () => {`
    `setSelectedIndex(true);`
  `};`

  `return (`
    `<ul style={{ textAlign: "left" }}>`
      `{items?.map((item, index) => (`
        `<li`
          `style={{ backgroundColor: selectedIndex ? "green" : "red" }}`
          `onClick={handleClick(index)}`
        `>`
          `{item.text}`
        `</li>`
      `))}`
    `</ul>`
  `);`
`};`

`WrappedListComponent.propTypes = {`
  `items: PropTypes.arrayOf(`
    `PropTypes.shape({`
      `text: PropTypes.string.isRequired,`
    `})`
  `),`
`};`

`WrappedListComponent.defaultProps = {`
  `items: null,`
`};`

`const List = memo(WrappedListComponent);`

`export default List;`
