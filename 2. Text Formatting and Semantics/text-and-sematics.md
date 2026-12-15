# Text Formatting and Semantics

> Text Styles

- Text styles in HTML allow you to highlight and differentiate specific parts of your text, enhancing readability and visual appeal.

1. `<b>` and `<strong>`

- `<b>`: This tag makes the enclosed text bold but does not convey any extra importance or emphasis

> `<strong>`: This tag also makes the text bold, but it indicates that the text is of strong importance or urgency

1. `<i>` and `<em>`

- `<i>`: This tag italicizes the text but does not imply any special emphasis.

> `<em>`: This tag italicizes the text and also emphasizes the importance or stress.

1. `<u>`: This tag <u>underlines</u> the text.

4. `<mark>` : This tag highlights text, indicating relevance or importance. <mark>highlighted</mark>

1. `<small>`: This tag is used for fine print or disclaimers, making the text smaller than the surrounding content.

- <p>All rights reserved <small>© 2024</small>.</p>

# Semantic Text Elements

> `<article>`: Represents a self-contained composition that can be independently distributed or reused, such as a blog post, article, or comment.

1. `<section>`: Defines a section in a document, often with a thematic grouping of content.

1. `<aside>`: Used for content that is tangentially related to the main content, such as sidebars, pull quotes, or callout boxes.

1. `<nav>`: Defines a set of navigation links, typically used for menus or site navigation.

1. `<header>`: Represents a group of introductory or navigational aids, usually containing headings, logos, or navigation links.

1. `<footer>`: Defines a footer for a document or section, often containing contact information, copyrights, or related links.

# Lists and Quotes

> 1. Ordered Lists `(<ol>)`
>
- An ordered list is used when the order of the list items is important, such as a set of instructions or a ranking

> 1. Unordered Lists `(<ul>)`
>
- An unordered list is used when the order of the items is not important.

> 1. List Items `(<li>)`
>
- The `<li>` tag is used to define each item in a list, whether the list is ordered or unordered. It is a child element of either the `<ol>` or `<ul>` tag.

> 1. Definition Lists `(<dl>, <dt>, <dd>)`
>
- A definition list is used to create a list of terms and their descriptions. It consists of a `<dl>` (definition list) element, containing one or more `<dt>` (definition term) elements and `<dd>` (definition description) elements.

### Example

`<dl>`
    `<dt>`HTML`</dt>`
    `<dd>`HyperText Markup Language, the language used to create web pages.`</dd>`
    `<dt>`CSS`</dt>`
    `<dd>`Cascading Style Sheets, a language used to style HTML documents.`</dd>`
    `<dt>`JavaScript`</dt>`
    `<dd>`A programming language used to make web pages interactive.`</dd>`
`</dl>`

## Quotes

>1. Blockquotes `(<blockquote>)`
>
- The `<blockquote>` tag is used for quoting a large section of text from another source

> 1. Inline Quotes `(<q>)`
