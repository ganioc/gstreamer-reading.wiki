Welcome to the gstreamer-reading wiki!

## References
- GStreamer officail website

  [The Basics of Writing a Simple Plugin](https://gstreamer.freedesktop.org/documentation/plugin-development/index.html)

- GStreamer source code base

  [Source code on Gitlab](https://gitlab.freedesktop.org/gstreamer/gstreamer.git)

- GStreamer Plugin Template

  [ Official Plugin Template ](https://github.com/freedesktop/gstreamer-gst-template) 

## Building your own plugin

  Download the gst-plugin template project from above github link. Run following commands to build the project. Meson and Ninja should be installed first.

```shell
cd [ root of the project GST-TEMPLATE ]
// make build/ as the output directory, you can change it as well
meson build
// building,
ninja -C build

```

### build from gstplugin template

```shell
cd gst-plugin/src
../tools/make_element myfilter
```
You will get 2 files gstmyfilter.c, gstmyfilter.h, based on gstplugin.h|c.  

The plugin's name is myfilter. If you are entering in camel format, such as MyFilter, the plugin name will be "my_filter". Be careful! It's hard to change all occurrences of "my_filter" to "myfilter" afterwards.

### build from gsttransform template

```shell
cd gst-plugin/src
../tools/make_element myfilter gsttransform
```

## Plugin source code reading





