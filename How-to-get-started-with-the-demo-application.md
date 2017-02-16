ffwdme.js comes bundled with a demo page. You can use it either [online](https://dev.ffwdmejs.org/demo.html?debug=true) or, if you have the ffwdme.js `gulp` task running, you can view it on [your local computer](http://localhost:3000/demo.html?debug=true). It may be a little bit confusing in the beginning, so here is a short explanation.

---

ffwdme.js is a framework to build turn by turn navigation systems. Of course, most of the time the apps built with ffwdme.js will be running on mobile devices. But for development, it would be a little tedious to debug everything on the go, so we have some helpers that simulate movement in the browser of your desktop computer.

I think the best way to understand ffwdme.js is to give it a try. You can do this by opening the [online demo page](https://dev.ffwdmejs.org/demo.html?debug=true). 

__Important__: Remember to use a modern browser like Chrome and to allow the site to access your geolocation.

Once the site is ready, you should see a map with a green arrow in the middle, which represents your location.

To see how ffwdme.js works, we will start the simulator on the __Routing__ tab in the upper right:

![](https://i.imgur.com/NPjvQOT.png)

First, click __1__ to preload a fixture pair: A previously recorded geotrack that we can replay (GeoProvider) and a route that we want to drive.

Clicking __2__ will start to replay a previously recorded geotrack, in this case in Germany, and will simulate the movement in your browser. The green arrow (representing your location) will start to move and rotate.

By clicking __3__ you advise ffwdme.js to calculate a route from the start coordinates to the destination. It will do this using an external routing service. The route will be drawn on the map, the arrow will now move along the route.

Now you can see different information that ffwdme.js extracted from the calculated route and provides it to the user:

![](https://i.imgur.com/2cBcoWJ.png)

__Congrats! You got it running!__

---

Once it worked, I think there are several ways to proceed:

* Read the guides to see what's already possible: https://ffwdmejs.org/guides.html
* Look at the code of the demo app you just tried out: https://github.com/ffwdme/ffwdme.js/tree/master/static/demo
* Try to get a local version of ffwdme.js running on your computer: https://github.com/ffwdme/ffwdme.js/blob/master/README.md#requirements

If any of this does not work for some reasons, please let me know by [creating an new issue](https://github.com/ffwdme/ffwdme.js/issues)!


I hope this helps. Again, just let me know if I can be of any help.

