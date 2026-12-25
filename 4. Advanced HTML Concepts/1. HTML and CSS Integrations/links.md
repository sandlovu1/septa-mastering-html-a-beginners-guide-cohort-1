# HTML and CSS Integrations
>
> CSS (Cascading Style Sheets) is used to control the presentation of HTML elements. Integrating CSS with HTML allows you to design visually appealing and well-structured web pages.

> p {
    color: blue;
    }
    .highlight {
        background-color: yellow;
    }
    #main-heading {
        font-size: 24px;
    }

> ## 2 . Properties and Values
>
> CSS properties define the style of an element, and values specify how the properties should be applied.
>
> - `font-size: 16px;`

# Introduction to the DOM (Document Object Model)
>
> The Document Object Model (DOM) is a programming interface for web documents. It represents the structure of a web page as a tree of objects, where each node corresponds to a part of the document (elements, attributes, text). JavaScript can be used to interact with and manipulate the DOM, enabling dynamic content updates and interactive features.
>
> - Document: Represents the entire HTML document.
> - Element Nodes: Represent HTML tags (e.g., `<div>`, `<p>`, `<a>`).
> - Text Nodes: Represent the text inside elements.
> - Attribute Nodes: Represent attributes of elements (e.g., id, class).

## 2. Common DOM Methods
>
> - `getElementById(id)`: Returns the element with the specified ID.
> - `getElementsByClassName(className)`: Returns a live HTMLCollection of elements with the specified class name.
> - `querySelector(selector)`: Returns the first element that matches the CSS selector.
> - `createElement(tagName)`: Creates a new element of the specified type.

## Canvas API

- The Canvas API allows for dynamic, scriptable rendering of 2D shapes and bitmap images. It is useful for creating graphics, animations, and games.

- Key Methods:

    > `getContext('2d')`: Returns a drawing context on the canvas.

    > `beginPath()`: Starts a new path.

    > `moveTo(x, y)`: Moves the drawing cursor to the specified coordinates.

    > `lineTo(x, y)`: Draws a line to the specified coordinates.

    > `fill()`: Fills the path with the current fill style.

## 2. Geolocation API
>
> -The Geolocation API allows web applications to access the geographical location of the user.
>
- Key Methods:
>
> - `navigator.geolocation.getCurrentPosition(success, error, options)`: Retrieves the current position of the user.
>
> - `navigator.geolocation.watchPosition(success, error, options)`: Continuously watches the user’s position.
