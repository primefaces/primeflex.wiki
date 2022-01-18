## Grid System

FlexGrid is a CSS utility based on flexbox. For more information about Flex, visit [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/). A basic grid is defined by giving a container ```p-grid``` class and children the ```p-col``` class. Children of the grid will have the same width and scale according to the width of the parent.

```html

<div class="p-grid">
    <div class="p-col">1</div>
    <div class="p-col">2</div>
    <div class="p-col">3</div>
</div>

```

### 12 Column Grid

FlexGrid includes a 12 column based layout utility where width of a column is defined with the ```p-col-{number}``` style class. Columns with prefined widths can be used with columns with auto width (p-col) as well.

In the first example below, first column covers the 4 units out of 12 and the rest of the columns share the remaining space whereas in the second example, all three columns have explicit units.

```html

<div class="p-grid">
    <div class="p-col-4">4</div>
    <div class="p-col">1 </div>
    <div class="p-col">1 </div>
    <div class="p-col">1 </div>
    <div class="p-col">1 </div>
    <div class="p-col">1 </div>
    <div class="p-col">1 </div>
    <div class="p-col">1 </div>
    <div class="p-col">1 </div>
</div>

<div class="p-grid">
    <div class="p-col-2">2</div>
    <div class="p-col-6">6</div>
    <div class="p-col-4">4</div>
</div>

```

### MultiLine

When the number of columns exceed 12, columns wrap to a new line.

```html

<div class="p-grid">
    <div class="p-col-6">6</div>
    <div class="p-col-6">6</div>
    <div class="p-col-6">6</div>
    <div class="p-col-6">6</div>
</div>

```

### Fixed Width Column

A column can have a fixed width while siblings having auto width. Apply ```p-col-fixed``` class to fix a column width.

```html

<div class="p-grid">
    <div class="p-col-fixed" style="width:100px">Fixed</div>
    <div class="p-col">Auto</div>
</div>

```

### Responsive

Responsive layout is achieved by applying breakpoint specific classes to the columns whereas ```p-col-*``` define the default behavior for mobile devices with small screens. Four screen sizes are supported with different breakpoints.

| Prefix | Devices | Media Query | Example |
| --- | --- | --- | --- |
| p-sm-* | Small devices | min-width: 576px | p-sm-6, p-sm-4 |
| p-md-* | Medium sized devices such as tablets | min-width: 768px | p-md-2, p-md-8 |
| p-lg-* | Devices with large screen like desktops | min-width: 992px | p-lg-6, p-lg-12 |
| p-xl-* | Big screen monitors | min-width: 1200px | p-xl-2, p-xl-10 |

In example below, large screens display 4 columns, medium screens display 2 columns in 2 rows and finally on small devices, columns are stacked.

```html

<div class="p-grid">
    <div class="p-col-12 p-md-6 p-lg-3">A</div>
    <div class="p-col-12 p-md-6 p-lg-3">B</div>
    <div class="p-col-12 p-md-6 p-lg-3">C</div>
    <div class="p-col-12 p-md-6 p-lg-3">D</div>
</div>

```

### Offset

Offset classes allow defining a left margin on a column to avoid adding empty columns for spacing.

```html

<div class="p-grid">
    <div class="p-col-6 p-offset-3">6</div>
</div>

<div class="p-grid">
    <div class="p-col-4">4 </div>
    <div class="p-col-4 p-offset-4">4</div>
</div>

```

The list of offset classes varying within a range of 1 to 12.

| Prefix | Devices | Media Query | Example |
| --- | --- | --- | --- |
| p-col-offset-* | All devices | All screens | p-col-offset-6, p-col-offset-4 |
| p-sm-offset-* | Small devices | min-width: 576px | p-sm-offset-6, p-sm-offset-4 |
| p-md-offset-* | Medium sized devices such as tablets | min-width: 768px | p-md-offset-6, p-md-offset-4 |
| p-lg-offset-* | Devices with large screen like desktops | min-width: 992px | p-lg-offset-6, p-lg-offset-4 |
| p-xl-offset-* | Big screen monitors | min-width: 1200px | p-xl-offset-6, p-xl-offset-4 |

### Nested

Columns can be nested to create more complex layouts.

```html

<div class="p-grid">
    <div class="p-col-8">
        <div class="p-grid">
            <div class="p-col-6">
                6
            </div>
            <div class="p-col-6">
                6
            </div>
            <div class="p-col-12">
                12
            </div>
        </div>
    </div>
    <div class="p-col-4">
        4
    </div>
</div>

```

### Gutter

A .5rem padding is applied to each column along with negative margins on the container element, in case you'd like to remove these gutters, apply ```.p-nogutter``` class to the container. Gutters can also be removed on an ndividual columns with the same class name.

```html

<div class="p-grid p-nogutter">
    <div class="p-col">1</div>
    <div class="p-col p-nogutter">2</div>
    <div class="p-col">3</div>
</div>

```