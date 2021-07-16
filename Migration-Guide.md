## 3.0.0

### Breaking Changes

PrimeFlex was initially designed to be a grid library and as of v3 has evolved into a fully features CSS utility library to be the foundation of the PrimeBlocks project. As as result, it has to be rewritten from ground up.

#### p Prefix

**p- ** prefix is removed from all of the classes in favor of the simplicity.

#### Grid

: is now used to define responsive breakpoints. 

Before
```xml
<div class="p-grid">
    <div class="p-col-12 p-md-6 p-lg-3">A</div>
    <div class="p-col-12 p-md-6 p-lg-3">B</div>
    <div class="p-col-12 p-md-6 p-lg-3">C</div>
    <div class="p-col-12 p-md-6 p-lg-3">D</div>
</div>
```

After
```xml
<div class="grid">
    <div class="col-12 md:col-6 lg:col-3">A</div>
    <div class="col-12 md:col-6 lg:col-3">B</div>
    <div class="col-12 md:col-6 lg:col-3">C</div>
    <div class="col-12 md:col-6 lg:col-3">D</div>
</div>
```

#### Elevation

Number of shadow classes have been reduced from 24 to 8. [View the documentation](https://www.primefaces.org/primeflex/elevation) for more information.

#### Display

**d** prefix has been removed from the display classes.

Before
```xml
<div class="p-d-inline">Displayed as inline.</div>
<div class="p-d-flex">Displayed as a flexbox container.</div>
<div class="p-d-block p-d-lg-inline">Inline for larger screens and block for others.</div>
<div class="p-d-md-none">Visible on a Small Screen</div>
<div class="p-d-none p-d-md-inline-flex">Hidden on a Small Screen</div>
```

After
```xml
<div class="inline">Displayed as inline.</div>
<div class="flex">Displayed as a flexbox container.</div>
<div class="block lg:inline">Inline for larger screens and block for others.</div>
<div class="md:hidden">Visible on a Small Screen</div>
<div class="hidden md:inline-flex">Hidden on a Small Screen</div>
```

#### FlexBox
Flexbox classes names have been reimplemented. Please refer to the [https://www.primefaces.org/primeflex/](documentation) for details.