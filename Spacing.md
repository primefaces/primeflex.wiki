### Getting Started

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