PrimeFlex V2.0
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

## Display


The display classes use the p-d-{value} format and p-d-{breakpoint}-{value} format for responsive design.

##### Values

Value field can be one of the following options.

-   none
-   inline
-   inline-block
-   block
-   flex
-   inline-flex

##### Breakpoint

Breakpoints define how the display property should be defined depending on the screen size. Design is mobile first so smaller values can also apply to larger values e.g. md also applies to lg or xl if they are not explicitly defined.

-   **sm**: small screens e.g. phones
-   **md**: medium screens e.g. tablets
-   **lg**: large screens e.g. notebooks
-   **xl**: larger screens .e.g monitors

##### Examples

```HTML

<div class="p-d-inline">Displayed as inline.</div>
<div class="p-d-flex">Displayed as a flexbox container.</div>
<div class="p-d-block p-d-lg-inline">Inline for larger screens and block for others.</div>
<div class="p-d-md-none">Visible on a Small Screen</div>
<div class="p-d-none p-d-md-inline-flex">Hidden on a Small Screen</div>
<div class="p-d-none p-d-print-block">Only visible when printed.</div>
<div class="p-d-block p-d-print-none">Not available for printing.</div>

```

##### Customization

A custom build with different values can be obtained from [PrimeFlex](https://github.com/primefaces/primeflex) using the _variables.scss file.

## Elevation

Elevation is added to an element using the ```.p-shadow-{level}``` class.

```html

<div class="p-shadow-1" />

```

##### Levels

There are 24 depths available varying from 1 to 24.

```html

<div class="p-shadow-1" />
<div class="p-shadow-24" />

```

## FormLayout

Core member of the FormLayout is the ```.p-field``` class that wraps the input field and the associated label.

```html

<div class="p-field">
    <label for="fieldId">Label</label>
    <input id="fieldId" type="text" pInputText>
</div>

```

### Vertical Layout

In its simplest form, a vertical layout is created when used within ```.p-fluid``` that makes the components use all available width.

```html

<div class="p-fluid">
    <div class="p-field">
        <label for="firstname1">Firstname</label>
        <input id="firstname1" type="text" pInputText>
    </div>
    <div class="p-field">
        <label for="lastname1">Lastname</label>
        <input id="lastname1" type="text" pInputText>
    </div>
</div>

```

### Vertical Layout with Grid

This is where FormLayout actually hooks-in to PrimeFlex with the help of ```.p-formgrid``` class to optimize the content for form design. Example below arranges two fields to be displayed next two each other.

```html

<div class="p-fluid p-formgrid p-grid">
    <div class="p-field p-col">
        <label for="firstname1">Firstname</label>
        <input id="firstname1" type="text" pInputText>
    </div>
    <div class="p-field p-col">
        <label for="lastname1">Lastname</label>
        <input id="lastname1" type="text" pInputText>
    </div>
</div>

```

### Horizontal and Fixed Width

In horizontal form, label of the field is displayed on the same row of the input as opposed to the vertical alternative. In this example, label has a fixed width where container of the inputs gets the remaining space.

```html

<div class="p-field p-grid">
    <label for="firstname3" class="p-col-fixed" style="width:100px">Firstname</label>
    <div class="p-col">
        <input id="firstname3" type="text" pInputText>
    </div>
</div>
<div class="p-field p-grid">
    <label for="lastname3" class="p-col-fixed" style="width:100px">Lastname</label>
    <div class="p-col">
        <input id="lastname3" type="text" pInputText>
    </div>
</div>

```

### Horizontal and Fluid

Wrapping the form in the previous example with ```.p-fluid``` and removing the fixed width results in a fluid layout.

```html

<div class="p-fluid">
    <div class="p-field p-grid">
        <label for="firstname" class="p-col-12 p-mb-2 p-md-2 p-mb-md-0">Firstname</label>
        <div class="p-col-12 p-md-10">
            <input id="firstname" type="text" pInputText>
        </div>
    </div>
    <div class="p-field p-grid">
        <label for="lastname" class="p-col-12 p-mb-2 p-md-2 p-mb-md-0">Lastname</label>
        <div class="p-col-12 p-md-10">
            <input id="lastname" type="text" pInputText>
        </div>
    </div>
</div>

```

### Inline

Inline forms are used to display the content on the same row and can simply be implemented by adding ```.p-formgroup-inline``` to the form container. Note that per design requirements, if labels are not visually hidden, it is suggested to use ```.p-sr-only``` to still support screen readers.

```html

<div class="p-formgroup-inline">
    <div class="p-field">
        <label for="firstname" class="p-sr-only">Firstname</label>
        <input id="firstname" type="text" pInputText placeholder="Firstname">
    </div>
    <div class="p-field">
        <label for="lastname" class="p-sr-only">Lastname</label>
        <input id="lastname" type="text" pInputText placeholder="Lastname">
    </div>
    <button pButton type="button" label="Submit"></button>
</div>

```

### Checkbox and RadioButton

Checkbox and RadioButton have exclusive layout support via ```.p-field-checkbox``` and ```.p-field-radiobutton``` classes respectively. Examples here demonstrates vertical and horizontal layout alternatives.

```html

<h3>Vertical Checkbox</h3>
<div class="p-field-checkbox">
    <p-checkbox name="city1" value="Chicago" [(ngModel)]="cities1" inputId="city1"></p-checkbox>
    <label for="city1">Chicago</label>
</div>
<div class="p-field-checkbox">
    <p-checkbox name="city2" value="Los Angeles" [(ngModel)]="cities1" inputId="city2"></p-checkbox>
    <label for="city2">Los Angeles</label>
</div>

<h3>Horizontal Checkbox</h3>
<div class="p-formgroup-inline">
    <div class="p-field-checkbox">
        <p-checkbox name="city3" value="Chicago" [(ngModel)]="cities2" inputId="city3"></p-checkbox>
        <label for="city3">Chicago</label>
    </div>
    <div class="p-field-checkbox">
        <p-checkbox name="city4" value="Los Angeles" [(ngModel)]="cities2" inputId="city4"></p-checkbox>
        <label for="city4">Los Angeles</label>
    </div>
</div>

```

```html

<h3>Vertical RadioButton</h3>
<div class="p-field-radiobutton">
    <p-radioButton name="city5" value="Chicago" [(ngModel)]="city1" inputId="city5"></p-radioButton>
    <label for="city5">Chicago</label>
</div>
<div class="p-field-radiobutton">
    <p-radioButton name="city6" value="Los Angeles" [(ngModel)]="city1" inputId="city6"></p-radioButton>
    <label for="city6">Los Angeles</label>
</div>

<h3>Horizontal RadioButton</h3>
<div class="p-formgroup-inline">
    <div class="p-field-checkbox">
    <p-radioButton name="city7" value="Chicago" [(ngModel)]="city2" inputId="city7"></p-radioButton>
    <label for="city7">Chicago</label>
    </div>
    <div class="p-field-checkbox">
        <p-radioButton name="city8" value="Los Angeles" [(ngModel)]="city2" inputId="city8"></p-radioButton>
        <label for="city8">Los Angeles</label>
    </div>
</div>

```

### Helper text

Helper text is an optional element defined with the ```small``` tag to display additional information about the input field.

```html

<div class="p-field p-fluid">
    <label for="username">Username</label>
    <input id="username" type="username" pInputText aria-describedby="username-help">
    <small id="username-help">Enter your username to reset your password.</small>
</div>

```

### Advanced Forms

A responsive form with various input fields can easily be implemented using a combination of ```.p-field```, ```.p-formgrid``` and ```.p-fluid.```

```html

<div class="p-fluid p-formgrid p-grid">
    <div class="p-field p-col-12 p-md-6">
        <label for="firstname">Firstname</label>
        <input id="firstname" type="text" pInputText>
    </div>
    <div class="p-field p-col-12 p-md-6">
        <label for="lastname">Lastname</label>
        <input id="lastname" type="text" pInputText>
    </div>
    <div class="p-field p-col-12">
        <label for="address">Address</label>
        <textarea id="address" type="text" rows="4" pInputTextarea></textarea>
    </div>
    <div class="p-field p-col-12 p-md-6">
        <label for="city">City</label>
        <input id="city" type="text" pInputText>
    </div>
    <div class="p-field p-col-12 p-md-3">
        <label for="state">State</label>
        <p-dropdown inputId="state" [options]="states" [(ngModel)]="selectedState" placeholder="Select" optionLabel="name"></p-dropdown>
    </div>
    <div class="p-field p-col-12 p-md-3">
        <label for="zip">Zip</label>
        <input id="zip" type="text" pInputText>
    </div>
</div>

```

### Customization

FormLayout comes with sensible defaults, in case these values need to be customized suggested way is building [primeflex.scss](https://github.com/primefaces/primeflex/blob/master/primeflex.scss) with your on variables.

| Variable | Default |
| --- | --- |
| $fieldMargin | 1em |
| $fieldLabelMargin | .5em |


## Spacing

The spacing classes use the ```p-{property}{position}-{value}``` syntax whereas for responsive values ```p-{property}{position}-{breakpoint}-{value}``` format is used.

### Property

Property can either be a margin or a padding.

-   **m**: margin
-   **p**: padding

### Position

Position are available for the individual sides, the x-y axis or blank for the shortand of all sides.

-   **t**: top
-   **b**: bottom
-   **l**: left
-   **r**: right
-   **x**: left and right
-   **y**: top and bottom
-   **blank**: all sides

### Value

Value field varies from 0 to 6 where default value of the ```$spacer``` is 1rem. The special ```auto``` value is available to margins only and used to center elements.

-   **0**: $spacer * 0
-   **1**: $spacer * .25
-   **2**: $spacer * .5
-   **3**: $spacer * 1
-   **4**: $spacer * 1.5
-   **5**: $spacer * 2
-   **6**: $spacer * 3
-   **auto**: auto margin

### Breakpoint

Breakpoints define how the spacing should be defined depending on the screen size. Design is mobile first so smaller values can also apply to larger values e.g. md also applies to lg or xl if they are not explicitly defined.

-   **sm**: small screens e.g. phones
-   **md**: medium screens e.g. tablets
-   **lg**: large screens e.g. notebooks
-   **xl**: larger screens .e.g monitors

### Examples

```html

<div class="p-mb-2">Margin bottom with level 2</div>
<div class="p-mt-4">Margin top with level 4</div>
<div class="p-m-2">Margin for all sides with level 2</div>
<div class="p-mx-auto">Auto margins for left and right side</div>
<div class="p-pb-4">Padding bottom with level 4</div>
<div class="p-p-1">Padding for all sides with level 1</div>
<div class="p-m-1 p-p-1 p-m-lg-3 p-b-lg-3">Level 3 spacing for lg screens and level 1 for smaller screens (xs).</div>

```

## Text

The text classes use the ```p-text-{value}``` syntax.

### Alignment

Four options are available for alignment.

-   left
-   center
-   right
-   justify

```html

<div class="p-text-left">Left</div>
<div class="p-text-center">Center</div>
<div class="p-text-right">Right</div>
<div class="p-text-justify">Justify</div>

```

### Wrap

Text wrapping defines how the text would be displayed when it exceeds the size of its container.

-   nowrap
-   wrap
-   truncate

```html

<div style="width: 10rem">Long text wraps and does not overlow.</div>
<div class="p-text-nowrap" style="width: 10rem">Long text does not wrap and overflows the parent.</div>
<div class="p-text-nowrap p-text-truncate" style="width: 10rem">Long text does not wrap and overflows the parent.</div>

```

### Transform

Transform property changes the case of the text.

-   lowercase
-   uppercase
-   capitalize

```html

<div class="p-text-lowercase">LOWERCASE</div>
<div class="p-text-uppercase">uppercase</div>
<div class="p-text-capitalize">capitalize</div>

```

### Style

Text styling applies to font weight and style.

-   bold
-   normal
-   light
-   italic

```html

<div class="p-text-bold">Bold</div>
<div class="p-text-normal">Normal</div>
<div class="p-text-light">Light</div>
<div class="p-text-italic">Italic</div>

```

