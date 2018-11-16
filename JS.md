This setup uses [loadjs](https://github.com/muicss/loadjs) to asynchronously load in js dependencies and trigger init functions. The loadjs script is included in the [head](https://github.com/madmadmad/parksmart/blob/master/templates/includes/global/head.html), and is available right away. The loadjs function is defined in the [scripts](https://github.com/madmadmad/parksmart/blob/master/templates/includes/global/scripts.html) include.

```
loadjs('/js/main.js?v=1.0', function() {
    initMain();

    if ($('#map').length) {
      loadjs(['https://maps.googleapis.com/maps/api/js?key=XXX', '/js/map.js?v=1.0'], function() {
        initMap();
      });
    }
  });
```

1. The loadjs function loads in the main js file, then triggers a callback function
2. The callback function calls `initMain()`, defined in [/public/js/main/init.js](https://github.com/madmadmad/parksmart/blob/master/public/js/main/init.js)
3. The callback function checks to see if a `#map` element exists on the page
4. If it does, a second loadjs function loads in the Google map api and the map js file, then triggers a callback function
5. The callback function calls `initMap()`, defined in [/public/js/map/init.js](https://github.com/madmadmad/parksmart/blob/master/public/js/map/init.js)

### 1. Grunt

Grunt compiles js files in bundles, so that we can separate out unique functionality like the map, from general functionality like nav and scroll animations. The folder structure looks like this:

```
js/
  main/
    dependencies/
      jquery.js
      wow.js
      ...
    init.js
  map/
    dependencies/
      ...
    init.js
```

And the grunt file looks like this:

```
uglify: {
  options: {
    mangle: false,
    beautify: false
  },
  scripts: {
    files: {
      'public/js/main.js': ['public/js/main/dependencies/*.js', 'public/js/main/init.js'],
      'public/js/map.js': ['public/js/map/dependencies/*.js', 'public/js/map/init.js']
    }
  }
},
```

### 2. JS Lib

The following third-party plugins are included in a lib directory for convenience. To add them to a bundle, you'll need to move them to a dependencies folder. Try to avoid dumping everything in the main bundle unless it will be loaded on every page.

* [imagesLoaded](http://imagesloaded.desandro.com/)
* [Isotope](http://isotope.metafizzy.co/)
* [FitVids](http://fitvidsjs.com/)
* [jQuery Flex Vertical Center](https://github.com/PaulSpr/jQuery-Flex-Vertical-Center)
* [matchHeight](http://brm.io/jquery-match-height/)
* [Sticky](http://stickyjs.com/)
* [Modernizr](https://modernizr.com/)
* [Owl Carousel](http://owlcarousel2.github.io/OwlCarousel2/)
* [Packery](http://isotope.metafizzy.co/layout-modes/packery.html)
* [Skippr](http://austenpayan.github.io/skippr/)
* [Tether (required by some Bootstrap components)](http://github.hubspot.com/tether/)
* [Transition (required by Zoom)](https://raw.githubusercontent.com/twbs/bootstrap/master/js/transition.js)
* [Wow](http://mynameismatthieu.com/WOW/)
* [Zoom](https://github.com/fat/zoom.js/tree/master)