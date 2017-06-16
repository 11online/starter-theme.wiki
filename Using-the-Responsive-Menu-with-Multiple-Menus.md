# Using the Responsive Menu with Multiple Menus

By default, the mobile menu will work on any menu, no matter where on the page it is. This is to make it easy to use if you only have one menu because it will just work.

If you have multiple menus, for instance a primary menu and a menu in header right, the script will then show two mobile menu hamburger icons. If you don't want this, go to js/responsive-menu.js and change this line:

`$("nav").before('<div class="responsive-menu-icon"></div>');` to not select every nav, but just the one you want, for instance, `$(".header-widget-area nav").before('<div class="responsive-menu-icon"></div>');`. This will show the hamburger just for the header right menu, but when you click on it, all the menus will open.