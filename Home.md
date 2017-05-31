### Glide V4
如果想了解Glide V4的话，可以查阅[文档][4]。这个wiki只包含Glide v3相关介绍。

***


###  3.0新特性
Glide3.0版本包含了很多新特性。其中比较值得关注的特性如下:
* **GIF动画解码** - 当需要加载GIF动画时，只需调用``Glide.with(...).load(...)``即可。如果需要更多的操作，使用``Glide.with(context).load(...).asBitmap()``可以永远加载静态的图片，或者使用``Glide.with(context).load(...).asGif()``加载GIF(如果图片不是GIF格式，则会调用失败)。

* **本地视频截图(stills)** - Glide除了可以加载GIF，现在还支持从你的设备上获取视频的截图。就像加载GIF一样，任何Android可以解码的本地视频，通过调用``Glide.with(...).load(...)``均可工作。(这个特性没试过，估计获取视频的一些帧然后以类似GIF动画的形式展示)

* **支持缩略图** -  

* **Thumbnail support** - You can now load multiple images into the same view at the same time so you can minimize the amount of time your users spend looking at loading spinners without sacrificing quality. To first load a thumbnail at 1/10th the size of your view and then load the full image on top, use:  ``Glide.with(yourFragment).load(yourUrl).thumbnail(0.1f).into(yourView)``. For more control you can also pass in a completely new request into the ``.thumbnail()`` call.

* **Lifecycle integration** - Requests are now paused automatically in onStop and restarted in onStart. Animated GIFs are also paused in onStop to avoid draining battery in the background. In addition when the device's connectivity status changes, all failed requests are automatically restarted to make sure no request permanently fails because of transient connectivity problems.

* **Transcoding** - In addition to decoding resources, Glide's ``.toBytes()`` and ``.transcode()`` methods allow you to fetch, decode, and transform an image in the background as normal, but also in the same call, transcode the image into some more useful format. For example, to upload the bytes of a 250px by 250px profile photo for a user:

```java
Glide.with(context)
	.load(“/user/profile/photo/path”)
	.asBitmap()
	.toBytes()
	.centerCrop()
	.into(new SimpleTarget<byte[]>(250, 250) {
		@Override
		public void onResourceReady(byte[] data, GlideAnimation anim) {
			// Post your bytes to a background thread and upload them here.
		}
	});
```

* **Animations** - Glide 3.x adds support for cross fades (``.crossFade()``), and view property animations (``.animate(ViewPropertyAnimation.Animator)``), in addition to the original [view animations](http://developer.android.com/reference/android/view/animation/package-summary.html) introduced in Glide 2.0.

* **OkHttp and Volley Support** - You can now choose to use either OkHttp, or Volley, or Glide's HttpUrlConnection default as your network stack. OkHttp and Volley can be included by adding a dependency on the corresponding integration library and registering the corresponding ModelLoaderFactory. See the ReadMe for more details.

* **Many More** - Including the ability to use Drawables objects as placeholders during loads, request prioritization, width and height overrides and the ability to cache transformed thumbnails and/or the original source. 

### Migrating from 2.0 to 3.0

* All ``Glide.load()`` calls are now ``Glide.with([fragment/activity/context]).load()``

* All custom load calls, ``Glide.load(url).into(new SimpleTarget(){ ... }).with(context)`` are now just ``Glide.with(context).load(url).into(new SimpleTarget(width, height) { ... })``

### Features
In addition to the new features introduced in the the 3.x version, Glide carries over all of the originals from the 2.x version:

* Background image loading.

* Automatic job cancellation in lists where views are re-used.

* Memory and disk caching

* Bitmap and resource pooling to minimize jank.

* Arbitrary transformations.

[1]: https://github.com/bumptech/glide/issues/new?body=**Glide%20Version/Integration%20library%20(if%20any)**:%0A**Device/Android%20Version**:%0A**Issue%20details/Repro%20steps**:%0A%0A**Glide%20load%20line**:%0A```%0AGlide.with(context)...%3B%0A```%0A%0A**Stack%20trace**:%0A```%0Apaste%20stack%20trace%20here%0A```
[2]: https://groups.google.com/forum/#!forum/glidelibrary
[3]: http://webchat.freenode.net/?channels=glide-library
[4]: http://bumptech.github.io/glide/
