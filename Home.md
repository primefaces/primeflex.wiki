PrimeFlex
=========

PrimeFlex is a CSS utility library featuring various helpers such as a grid system, flexbox, spacing, elevation and more. Although it is not required, it is highly recommended to add PrimeFlex as it is likely to need such utilities when developing applications with PrimeNG.

##### Download

PrimeFlex is available at [npm](https://www.npmjs.com/package/primeflex), if you have an existing application begin with the installation first.

```

npm install primeflex --save

```

##### Import

Next step is adding the primeflex.css to your application to include all utilities. If you prefer to pick the utilities, move to next step instead.

###### angular.json

```json

"styles": [
    "src/styles.scss",
    "./node_modules/primeflex/primeflex.css"
],

```

PrimeFlex is a lightweight library still if you have an application such as one based on angular-cli that is able to import scss then you will be able to pick the utilities you need to make the app bundle even smaller.

###### angular.json

```json

"styles": [
    "src/styles.scss",
    "./node_modules/primeflex/src/_variables.scss",
    "./node_modules/primeflex/src/_grid.scss",
    "./node_modules/primeflex/src/_formlayout.scss",
    "./node_modules/primeflex/src/_display.scss",
    "./node_modules/primeflex/src/_text.scss",
    "./node_modules/primeflex/src/flexbox/_flexbox.scss",
    "./node_modules/primeflex/src/_spacing.scss",
    "./node_modules/primeflex/src/_elevation.scss"
],

```

##### Variables

| Variable | Description | Default |
| --- | --- | --- |
| $sm | Breakpoint of screens such as phones. | 576px |
| $md | Breakpoint of screens such as tablets. | 768px |
| $lg | Breakpoint of screens such as notebook monitors. | 992px |
| $xl | Breakpoint of smaller screens such as desktop monitors. | 1200px |
| $gutter | Padding of a grid column. | .5rem |
| $fieldMargin | Spacing of a field. Can be vertical of horizontal depending on form layout. | .5rem |
| $fieldLabelMargin | Spacing of a field label. Can be vertical of horizontal depending on form layout. | .5rem |
| $helperTextMargin | Top spacing of a helper text. | .5rem |
| $spacer | Base value to use in spacing utilities, view spacing documentation for details. | .5rem |

There are two ways to use these variables, one option is getting the source code of PrimeFlex from github, compile your own primeflex and importing the css file. Other alternative is importing your own variables to override the defaults if your application can import scss files. Example below overrides breakpoints;

**_overrides.scss**

```scss

$sm:640px;
$md:720px;
$lg:960px;
$xl:1080px;

```

```json

"styles": [
    "src/styles.scss",
    "src/_overrides.scss",
    "./node_modules/primeflex/src/_variables.scss",
    "./node_modules/primeflex/src/_grid.scss",
    "./node_modules/primeflex/src/_formlayout.scss",
    "./node_modules/primeflex/src/_display.scss",
    "./node_modules/primeflex/src/_text.scss",
    "./node_modules/primeflex/src/flexbox/_flexbox.scss",
    "./node_modules/primeflex/src/_spacing.scss",
    "./node_modules/primeflex/src/_elevation.scss"
],

```