# What is HTML?

- HTML stands for HyperText Markup Language. It is the standard language used to create and design documents that are displayed in web browsers

- It structure of web content using a series of elements and tags.

- These elements tell the browser how to display or render the content to us/devices, which can include text, images, links, videos, and more.

- It's a markup language that defines the structure and layout of a webpage

### Key Characteristics of HTML

- Platform Independent: HTML documents can be viewed on any device with a web browser.

- Text-Based: HTML documents are written in plain text, allowing them to be created and edited using any text editor.

- Hypertext: Refers to the way HTML allows for linking documents to each other through hyperlinks.

### Tags, Elements, and Attributes

#### Tags

- Tags: Tags are the building blocks of an HTML document. They consist of an opening tag (<tagname>) and a closing tag (</tagname>). Some tags, like `<img>` and `<br>`, are self-closing

#### Elements

- An HTML element includes the opening tag, the content, and the closing tag. For example:
  - `<p>`This is a paragraph.`</p>`

#### Attributes

- Attributes provide additional information about HTML elements. They are included within the opening tag and consist of a name and a value.

  - For example:
        1. `<img src="image.jpg" alt="Description of image">`
- Here, src is an attribute specifying the source of the image, and alt is an attribute providing alternative text for the image.

#### Best Practices

- Use `<p>` tags to break up long sections of text into manageable chunks.

- Avoid nesting `<p>` tags within each other; they should contain only text and inline elements.

- Use `<br>` sparingly, typically for addresses, poems, or other content where line breaks are semantically meaningful.

- Avoid using `<br>` to create space between paragraphs or other blocks of content; use CSS for styling.

##### Horizontal Rules `<hr>`.

- Horizontal rules are used to visually separate content on a webpage. The `<hr>` tag creates a thematic break or shift in the content.

## Working with Attributes

- In HTML, attributes provide additional information about elements and help customize the behavior or presentation of those elements.

- Eg: `alt` attribute in images.

##### 1. id Attribute

- The id attribute specifies a unique identifier for an HTML element and `manipulate elements with JavaScript`.

##### 2. class Attribute

- The class attribute specifies one or more class names for an HTML element `or interact with elements in JavaScript.`

##### 3. style Attribute

- The style attribute allows you to apply inline CSS styles directly to an HTML element

  - it is generally recommended to use external or internal stylesheets for maintainability.

# Element-Specific Attributes

- Element-specific attributes are attributes that are applicable only to certain elements.
  - Examples:
  - href for `<a>` (Anchor) Tags
  - src for `<img>` (Image) Tags
  - type for `<input>` (Input) Tags

  ### The Role of the alt Attribute in Images

  - The alt attribute is used with the `<img>` tag to provide alternative text for an image
