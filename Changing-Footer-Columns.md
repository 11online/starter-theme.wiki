# Changing Footer Columns

You can change the number of footer widgets in functions.php in the following snippet:

```
//* Add support for 3-column footer widgets
add_theme_support( 'genesis-footer-widgets', 3 );
```

Just change `add_theme_support( 'genesis-footer-widgets', 3 );` to `add_theme_support( 'genesis-footer-widgets', 2 );` for 2 columns or whatever number you want.

If you change the number, you will also need to adjust the styling. You will find the relevant styles in sass-partials/_footer-widgets.sass and sass-partials/_media-queries.sass