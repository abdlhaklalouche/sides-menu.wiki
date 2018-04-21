### Buttons

#### Toggle button

Button to toggle the menu will contain class name `class="sides-menu-toggle"` and target as html attribute `data-sides-menu-target="..."`.

```sh
<button class="sides-menu-toggle" data-sides-menu-target="...">Toggle navigation</button>
```

#### Close button

It's same as [toggle button](https://github.com/abdlhaklalouche/sides-menu/wiki/Usage#toggle-button) only the different in class name will be `class="sides-menu-close"`.


```sh
<button class="sides-menu-close" data-sides-menu-target="...">Close navigation</button>
```

### Target

The target will be a `<div>` element contains class attribute `class="sides-menu-nav"` and that class attribute also has an optional class names for the direction of the content and id attribute with the same name of toggle button's `data-sides-menu-target="..."`, and inside the element there is another `<div>` contains class attribute `class="sides-menu-nav-content"` and that class attribute also has optional class name `full` to make the content full width or not.

```sh
<div class="sides-menu-nav" id="...">
   <div class="sides-menu-nav-content"></div>
</div>
```

### Examples

#### one direction example

This is the basic example the menu will appear just from one side.

##### available directions:

* `left` (default)
* `right`
* `top`
* `bottom`
* `top right`
* `bottom right`

##### example:

```sh
<button class="sides-menu-toggle" data-sides-menu-target="simple-menu">Toggle navigation</button>

<div class="sides-menu-nav" id="simple-menu">
   <div class="sides-menu-nav-content">
      <button class="sides-menu-close" data-sides-menu-target="simple-menu">Close navigation</button>
      <!-- here content -->
   </div>
</div>
```

#### both direction example

In this case the menu has to contain two directions at the same time and `both` class name to the element to make the side menu appear with both directions in the same time.

##### available directions:

* `top left both`
* `top right both`
* `bottom left both`
* `bottom right both`

##### example:

```sh
<button class="sides-menu-toggle" data-sides-menu-target="both-menu">Toggle navigation</button>

<div class="sides-menu-nav top left both" id="both-menu">
   <div class="sides-menu-nav-content">
      <button class="sides-menu-close" data-sides-menu-target="both-menu">Close navigation</button>
      <!-- here content -->
   </div>
</div>
```

#### full width menu

To make the menu take the full width of the page you have just to add `full` class name to `<div class="sides-menu-nav-content">`.

##### one direction example:

```sh
<button class="sides-menu-toggle" data-sides-menu-target="full-menu">Toggle navigation</button>

<div class="sides-menu-nav" id="full-menu">
   <div class="sides-menu-nav-content full">
      <button class="sides-menu-close" data-sides-menu-target="full-menu">Close navigation</button>
      <!-- here content -->
   </div>
</div>
```


##### both direction example:

```sh
<button class="sides-menu-toggle" data-sides-menu-target="both-full-menu">Toggle navigation</button>

<div class="sides-menu-nav top left both" id="both-full-menu">
   <div class="sides-menu-nav-content full">
      <button class="sides-menu-close" data-sides-menu-target="both-full-menu">Close navigation</button>
      <!-- here content -->
   </div>
</div>
```

### Live examples

[https://codepen.io/abdlhaklalouche/full/yjYBzy/](https://codepen.io/abdlhaklalouche/full/yjYBzy/)