In `custom-post-types/index.php` you can add/modify custom post types.

There is an `$custom_post_types` array.

```
$custom_post_types = [
	[
		'slug' 		=> 'example', 
		'single'	=> 'Example', 
		'plural' 	=> 'Examples', 
		'description' 	=> 'Example Post Type', 
		'taxonomies' 	=> ['category'], 
		'menu_icon' 	=> 'dashicons-lightbulb'
	]
];
```

You can add any number of custom post types to that array. Adding another custom post type would look like this:
```
$custom_post_types = [
	[
		'slug' 		=> 'example', 
		'single'	=> 'Example', 
		'plural' 	=> 'Examples', 
		'description' 	=> 'Example Post Type', 
		'taxonomies' 	=> ['category'], 
		'menu_icon' 	=> 'dashicons-lightbulb'
	],
	[
		'slug' 		=> 'something', 
		'single'	=> 'Something', 
		'plural' 	=> 'Somethings', 
		'description' 	=> 'Something Post Type', 
		'taxonomies' 	=> [], 
		'menu_icon' 	=> 'dashicons-carrot'
	]
];
```