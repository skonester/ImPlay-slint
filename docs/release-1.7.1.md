# ImPlay 1.7.1 release note

## Windows release icon

The Slint CMake integration defaults to loading `@image-url()` assets from
absolute build-machine paths. The generated app therefore looked for
`resources/icon.png` in the CI runner's checkout after installation, so the
window could lose its logo even though the executable and package contained
other icon resources.

The app target now embeds Slint resources in the executable. Verify the logo
appears in the title bar when running both the portable build and the installed
app.
