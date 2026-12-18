# Tables
>
> are a fundamental part of HTML, used to organize data into rows and columns. They can display data in a structured format, making it easier to understand and analyze

## Creating a Basic Table
>
> A basic HTML table is created using the `<table>` tag. Inside the table, rows are defined using the `<tr>` (table row) tag, and each row contains cells defined using either the `<th>` (table header) or `<td>` (table data) tags

> ## Example
>
> <table>
  <caption>Table Caption</caption>
  <!-- Table rows and cells -->
  <tr>
    <th>Header 1</th>
    <th>Header 2</th>
    <th>Header 3</th>
  </tr>

  <tr>
    <td colspan="2">Row 1, Cell 1</td>
    <td>Row 1, Cell 2</td>
    <td>Row 1, Cell 3</td>
  </tr>

  <tr>
  <td rowspan="2">Row 2, Merged Cell</td>
    <td>Row 2, Cell 1</td>
    <td>Row 2, Cell 2</td>
    <td>Row 2, Cell 3</td>
  </tr>
  </table>

- To merge: Use colspan and rowspan sparingly for better table accessibility.
- Always provide a `<caption>` and/or summary for tables, especially if the data is complex
