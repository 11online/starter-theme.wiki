Sometimes you need to add home page specific styling to a website. This is fortunately very easy. The home page body tag gets a class of `home` added to it. So in your `sass-partials`, all you need to do is nest all of your home page styling under the `home` class. 

```
.home
  .site-header
    background: red
```