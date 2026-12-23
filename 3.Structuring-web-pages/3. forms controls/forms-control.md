# Radio Buttons, Checkboxes, and Dropdowns

## Radio Buttons
>
> Radio buttons allow users to select one option from a set of choices. Each radio button in a group shares the same `name attribute`, ensuring that only one option can be selected at a time.
>
> - radio button has a unique id and shares the same name (color)

## Checkboxes
>
> - Checkboxes allow users to select one or more options from a set of choices.

## Dropdowns (Select Menus)
>
> - Dropdowns (or select menus) provide a compact way to present a list of options. Users can select one option from the dropdown menu.
>
> - The `<select>` tag creates a dropdown menu, with each `<option>` representing a selectable item

## File Uploads
>
> File upload inputs allow users to select and upload files from their local system. This is useful for forms that require document submissions or image uploads.
>
> - The `enctype="multipart/form-data"` attribute is necessary for file uploads.
> - The `<input type="file">` tag creates a file selection control.

## Hidden Fields
>
>Hidden fields store data that is not visible to the user but can be submitted with the form. They are useful for storing additional information or form states.
>
> - The `<input type="hidden">` tag creates a field that is not displayed on the form but is sent with the form data.

## Form Validation and Accessibility
>
> HTML5 provides various attributes for client-side validation of form inputs:
>
> - `required`: Ensures that the field must be filled out before submitting.
> - `minlength / maxlength`: Sets the minimum and maximum length for text fields.
> - `pattern`: Specifies a regular expression that the input value must match.

### Accessibility
>
> Ensuring forms are accessible to all users, including those using screen readers.
>
> - Labels: Always use `<label>` elements to describe form controls. The for attribute in the `<label>` tag should match the id of the corresponding input.
> - Tab Index: Ensure form elements are in a logical tab order using the tabindex attribute.
> - The `aria-required="true"` attribute indicates that the field is mandatory.
> - The `aria-live="polite"` attribute ensures error messages are announced by screen readers.
