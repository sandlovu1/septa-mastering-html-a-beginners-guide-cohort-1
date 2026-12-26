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

    document.getElementById('get-location').addEventListener('click', ()  => {
    navigator.geolocation.getCurrentPosition((position) => {
    const latitude = position.coords.latitude;
    const longitude = position.coords.longitude;

    document.getElementById('location').textContent = `
        Latitude: ${latitude}, Longitude: ${longitude}`;
        }, (error) => {
                console.error(error);
        });
    });

## 3. Web Storage API
>
> The Web Storage API provides two storage mechanisms: localStorage and sessionStorage. These allow web applications to store data on the client side
>
> - `localStorage`: Stores data with no expiration time.
>
> - `sessionStorage`: Stores data for the duration of the page session.

- Key Methods:
>
> - `setItem(key, value)`: Stores a value in storage.
> - `getItem(key)`: Retrieves a value from storage.
> - `removeItem(key)`: Removes a value from storage.
> - `clear()`: Clears all data from storage.

- `<meta name="description" content="Learn HTML and CSS with comprehensive tutorials.">`

## 2. Structured Data
>
> -Structured data helps search engines understand the content of your pages. It is often implemented using JSON-LD (JavaScript Object Notation for Linked Data).
>
> `<script type="application/ld+json">
    {
    "@context": "https://schema.org",
    "@type": "Organization",
    "name": "My Company",
    "url": "http://www.mycompany.com",
    "logo": "http://www.mycompany.com/logo.png"
    }
    </script>`

- Lazy loading is a technique that delays the loading of non-critical resources (such as images and iframes) until they are needed. This improves initial page load times and reduces overall resource consumption.

- `<img src="large-image.jpg" alt="Large Image" loading="lazy">`
- `<iframe src="https://www.example.com" loading="lazy"></iframe>`

### 1. Browser Caching

- Browser caching involves setting cache headers so that browsers store files locally without re-downloading them on subsequent visits.
>
> - `Cache-Control: max-age=3600, must-revalidate`

### 2. CDN (Content Delivery Network)

- A CDN is a network of distributed servers that cache and deliver content from a location closer to the user. This reduces latency and improves load times for users globally.
>
> - `<link rel="stylesheet" href="https://cdn.example.com/styles.css">`
