# Page Layout
>
> Creating effective page layouts is essential for building visually appealing and functional web pages.

## Using <div> and <span> for Layout and Style

1. `<div>` Element
>
> - The `<div>` element is a block-level container used to group and style sections of content. It does not inherently provide any semantic meaning but is commonly used for layout purposes and applying CSS styles.

1. 2. `<span>` Element
>
> - The `<span>` element is an inline container used to apply styles or group text and other inline elements. It does not create line breaks or change the document's flow.

## Layout Techniques with Semantic Elements

1. Flexbox
>
> - Flexbox is a CSS layout module designed to distribute space and align items within a container efficiently. It works well for creating responsive layouts.
>
> - `flex: 1;` allows flex items to grow and shrink equally.

1. Grid Layout
>
> - CSS Grid Layout provides a two-dimensional grid-based layout system, allowing you to design complex web layouts with rows and columns.
>
> - grid-template-rows and grid-template-columns define the grid layout.

## Basic Responsive Design Principles

> ## 1. Fluid Layouts
>
> Fluid layouts use percentage-based widths to allow content to adapt to different screen sizes.
>
> - `.container {width: 100%;
    max-width: 1200px;
    margin: 0 auto;
}`
> - width: 100%; allows the container to expand and contract with the screen size.
> - max-width ensures the container does not exceed a maximum width.
>
> ## 2. Media Queries
>
> Media queries are used to apply different styles based on device characteristics, such as screen width.

> /*Default styles*/
    body {
        font-size: 16px;
    }

    /*Styles for screens narrower than 600px*/

    @media (max-width: 600px) {
        body {
            font-size: 14px;
        }
    }
>
> - Media queries use the @media rule to apply styles conditionally based on screen size.

> ## 3. Mobile-First Design
>
> Mobile-first design starts with designing for smaller screens and progressively enhances the design for larger screens.

> /*Mobile-first styles*/
    body {
        font-size: 14px;
    }

    /*Styles for larger screens*/

    @media (min-width: 768px) {
        body {
            font-size: 16px;
        }
    }
>
> - Mobile-first design ensures that the base styles are optimized for mobile devices.
