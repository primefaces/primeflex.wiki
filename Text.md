### Getting Started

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