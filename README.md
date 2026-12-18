# de-tools

**JSON to table, side by side.** A single-page tool for comparing JSON data.

- Add up to 10 columns; paste JSON into each and it becomes a table instantly.
- Nested objects and arrays fold open inside their cell. Wrapped responses such as `{"data": [...]}` use the inner list as rows (switch with *Rows from*).
- **Scroll together:** the column under your mouse leads; the others snap so the hovered row's top edge lines up — by row number, or by a field you pick in *Align by* (nested fields like `user.id` work too).
- Edit cells, add / rename / delete fields, add or delete rows, sort, search, undo.
- Copy as JSON, CSV, or tab-separated for Excel. *Zoom in* hides the JSON boxes so tables fill the screen.

Everything runs in the browser; your data is saved only in your own browser's local storage.

Open `index.html` directly, or use the GitHub Pages site.
