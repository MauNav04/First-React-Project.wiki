# Link JS into a project

JavaScript is imported into html using the `<script src="">` tag

We need to make sure the the .js files are loaded after the html file is **parsed**, because in another case, if the js file uses any of the html elements, these won't exist when required.


* putting `<script>` at the end of the body.
* putting `<script>` in the header, but use the attribute **differ**
* declare `<scprit>` in the header, but declare its type as **module** (this will unlock the `export`, `import` feature)

None of this will be required when using React, since it automatically binds the files.