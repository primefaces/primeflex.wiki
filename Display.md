# Documentation

##### Getting Started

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

