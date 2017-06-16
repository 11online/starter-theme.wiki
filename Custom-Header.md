# Custom Header

## Adding an Image

Go to Appearance -> Customize -> Header Image and add the image

## Changing the Image Dimensions

Go to functions.php

Look for this code snippet

```
//* Add support for custom header
add_theme_support('custom-header', array(
    'width' => 160,
    'height' => 58,
    'header-selector' => '.site-title a',
    'header-text' => false,
    )
);
```

Change the height and width.

Then in sass-partials/_site-header.sass you may need to change the following styling:

```
/* # Site Header
 *----------------------------------------------------------------------------------------------------

.site-header
  background-color: $thirdBackgroundColor
  min-height: 160px
  .wrap
    padding: 40px 0
```

If the width is more than 360px, you will need to change this styling also in sass-partials/_site-header.sass

```
/* ## Title Area
 *---------------------------------------------

.title-area
  float: left
  padding: 10px 0
  width: 360px
```

and whatever you add to the 360px, you'll need to subtract from below

```
/* ## Widget Area
 *---------------------------------------------

.site-header .widget-area
  float: right
  text-align: right
  width: 800px
```