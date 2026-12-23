# Forms and Input
>
> Forms are essential for collecting user input on web pages. They allow users to submit data to a server, such as contact details, feedback, or any other information

## Form Elements

1. The `<form>` Tag
>
> - The `<form>` tag is the container for all form elements. It defines how and where the form data should be sent when the form is submitted.

1. The `<input>` Tag
>
> - The `<input>` tag is used to create various types of input fields. It is the most versatile form element and can be configured to accept different types of data.

1. The `<label>` Tag
>
> - The `<label>` tag provides a user-readable description for form elements. It improves accessibility and usability by associating a label with a specific input field.

1. The `<textarea>`
>
> - The `<textarea>` tag is used for multi-line text input. It allows users to enter longer pieces

1. The `<button>` Tag
>
> - The `<button>` tag is used to create clickable buttons. It can be used to submit forms or trigger JavaScript functions

## Input Types
>
> HTML provides various input types to handle different kinds of user input. The type attribute of the `<input>` tag specifies the type of data the field should accept.

>
> - <type="text">
> - <type="password">
> - <type="email">
> - <type="number">
> - <type="radio">
> - <type="checkbox">
> - <type="date">
> - <type="file">
> - <type="password">
> - <type="password">
> - <type="password">

## Form Attributes
>
> - action: `<form action="/submit_form" method="post">`
> - method: `<form action="/submit_form" method="post">`
> - name, value: `<input type="text" name="username" value="JohnDoe">` :- used to identify them in the server-side script or JavaScript.
>
- > value: Sets the default value of an input field.
>
> - Defines the HTTP method used to submit the form. Common methods are GET and POST.
> - GET appends form data to the URL (suitable for search forms).
> - POST sends form data as part of the request body (suitable for sensitive data).
>
