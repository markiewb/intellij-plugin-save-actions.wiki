Welcome to the intellij-plugin-save-actions wiki!
[Constructor(USVString url, optional USVString base),
 Exposed=(Window,Worker),
 LegacyWindowAlias=webkitURL]
interface URL {
  stringifier attribute USVString href;
  readonly attribute USVString origin;
           attribute USVString protocol;
           attribute USVString username;
           attribute USVString password;
           attribute USVString host;
           attribute USVString hostname;
           attribute USVString port;
           attribute USVString pathname;
           attribute USVString search;
  [SameObject] readonly attribute URLSearchParams searchParams;
           attribute USVString hash;

  USVString toJSON();
}var url = new URL("🏳️‍🌈", new URL("https://pride.example/hello-world"))
url.pathname // "/%F0%9F%8F%B3%EF%B8%8F%E2%80%8D%F0%9F%8C%88"blob:https://whatwg.org/d0360e2f-caee-469f-9a2f-87d5b0456f6f is the tuple (https, whatwg.org, 443, null).redirect_uri=storagerelay://https/www.scribd.com?id=auth209214
response_type=permission id_token
scope=email profile openid
openid.realm=
client_id=491264573595-hs5hu9ijbfl9g6khnkn2retrfr6lcua7.apps.googleusercontent.com
ss_domain=https://www.scribd.com
fetch_basic_profile=true
gsiwebsdk=2* -*- Mode: IDL; tab-width: 2; indent-tabs-mode: nil; c-basic-offset: 2 -*- */
/* This Source Code Form is subject to the terms of the Mozilla Public
 * License, v. 2.0. If a copy of the MPL was not distributed with this file,
 * You can obtain one at http://mozilla.org/MPL/2.0/.
 *
 * The origin of this IDL file is
 * http://w3c.github.io/web-animations/#animationeffectreadonly
 *
 * Copyright © 2015 W3C® (MIT, ERCIM, Keio), All Rights Reserved. W3C
 * liability, trademark and document use rules apply.
 */

enum FillMode {
  "none",
  "forwards",
  "backwards",
  "both",
  "auto"
};

enum PlaybackDirection {
  "normal",
  "reverse",
  "alternate",
  "alternate-reverse"
};

dictionary AnimationEffectTimingProperties {
  double                              delay = 0.0;
  double                              endDelay = 0.0;
  FillMode                            fill = "auto";
  double                              iterationStart = 0.0;
  unrestricted double                 iterations = 1.0;
  (unrestricted double or DOMString)  duration = "auto";
  PlaybackDirection                   direction = "normal";
  DOMString                           easing = "linear";
};

dictionary ComputedTimingProperties : AnimationEffectTimingProperties {
  unrestricted double   endTime = 0.0;
  unrestricted double   activeDuration = 0.0;
  double?               localTime = null;
  double?               progress = null;
  unrestricted double?  currentIteration = null;
};

[Func="nsDocument::IsWebAnimationsEnabled"]
interface AnimationEffectReadOnly {
  [Cached, Constant]
  readonly attribute AnimationEffectTimingReadOnly timing;
  [BinaryName="getComputedTimingAsDict"]
  ComputedTimingProperties getComputedTiming();
};[PrimaryGlobal]
interface Window {
  // ...
};

// By using the same identifier Worker for both SharedWorkerGlobalScope
// and DedicatedWorkerGlobalScope, both can be addressed in an [Exposed]
// extended attribute at once.
[Global=Worker]
interface SharedWorkerGlobalScope : WorkerGlobalScope {
  // ...
};

[Global=Worker]
interface DedicatedWorkerGlobalScope : WorkerGlobalScope {
  // ...
};

// Dimensions is available for use in workers and on the main thread.
[Exposed=(Window,Worker), Constructor(double width, double height)]
interface Dimensions {
  readonly attribute double width;
  readonly attribute double height;
};

// WorkerNavigator is only available in workers.  Evaluating WorkerNavigator
// in the global scope of a worker would give you its interface object, while
// doing so on the main thread will give you a ReferenceError.
[Exposed=Worker]
interface WorkerNavigator {
  // ...
};

// Node is only available on the main thread.  Evaluating Node
// in the global scope of a worker would give you a ReferenceError.
interface Node {
  // ...
};

// MathUtils is available for use in workers and on the main thread.
[Exposed=(Window,Worker)]
namespace MathUtils {
  double someComplicatedFunction(double x, double y);
};

// WorkerUtils is only available in workers.  Evaluating WorkerUtils
// in the global scope of a worker would give you its namespace object, while
// doing so on the main thread will give you a ReferenceError.
[Exposed=Worker]
namespace WorkerUtils {
  void setPriority(double x);
};

// NodeUtils is only available in the main thread.  Evaluating NodeUtils
// in the global scope of a worker would give you a ReferenceError.
namespace NodeUtils {
  DOMString getAllText(Node node);
};its length is greater than or equal to 2
its first two code points are a Windows drive letter
its length is 2 or its third code point is U+002F (/), U+005C (\), U+003F (?), or U+0023 (#).
 @@ -52,8 +52,6 @@ Image::Initialize(Nan::ADDON_REGISTER_FUNCTION_ARGS_TYPE target) {
   SetProtoAccessor(proto, Nan::New("height").ToLocalChecked(), GetHeight, NULL, ctor);
   SetProtoAccessor(proto, Nan::New("naturalWidth").ToLocalChecked(), GetNaturalWidth, NULL, ctor);
   SetProtoAccessor(proto, Nan::New("naturalHeight").ToLocalChecked(), GetNaturalHeight, NULL, ctor);
-  SetProtoAccessor(proto, Nan::New("onload").ToLocalChecked(), GetOnload, SetOnload, ctor);
-  SetProtoAccessor(proto, Nan::New("onerror").ToLocalChecked(), GetOnerror, SetOnerror, ctor);
 #if CAIRO_VERSION_MINOR >= 10
   SetProtoAccessor(proto, Nan::New("dataMode").ToLocalChecked(), GetDataMode, SetDataMode, ctor);
   ctor->Set(Nan::New("MODE_IMAGE").ToLocalChecked(), Nan::New<Number>(DATA_IMAGE));
 @@ -74,6 +72,8 @@ NAN_METHOD(Image::New) {
   Image *img = new Image;
   img->data_mode = DATA_IMAGE;
   img->Wrap(info.This());
+  info.This()->Set(Nan::New("onload").ToLocalChecked(), Nan::Null());
+  info.This()->Set(Nan::New("onerror").ToLocalChecked(), Nan::Null());
   info.GetReturnValue().Set(info.This());
 }
 
 @@ -233,9 +233,17 @@ NAN_SETTER(Image::SetSource) {
 
   // check status
   if (status) {
-    img->error(Canvas::Error(status));
+    Local<Value> onerrorFn = info.This()->Get(Nan::New("onerror").ToLocalChecked());
+    if (onerrorFn->IsFunction()) {
+      Local<Value> argv[1] = { Canvas::Error(status) };
+      onerrorFn.As<Function>()->Call(Isolate::GetCurrent()->GetCurrentContext()->Global(), 1, argv);
+    }
   } else {
     img->loaded();
+    Local<Value> onloadFn = info.This()->Get(Nan::New("onload").ToLocalChecked());
+    if (onloadFn->IsFunction()) {
+      onloadFn.As<Function>()->Call(Isolate::GetCurrent()->GetCurrentContext()->Global(), 0, NULL);
+    }
   }
 }
 
 @@ -306,66 +314,6 @@ Image::readPNG(void *c, uint8_t *data, unsigned int len) {
 }
 
 /*
- * Get onload callback.
- */
-
-NAN_GETTER(Image::GetOnload) {
-  Image *img = Nan::ObjectWrap::Unwrap<Image>(info.This());
-  if (img->onload) {
-    info.GetReturnValue().Set(img->onload->GetFunction());
-  } else {
-    info.GetReturnValue().SetNull();
-  }
-}
-
-/*
- * Set onload callback.
- */
-
-NAN_SETTER(Image::SetOnload) {
-  if (value->IsFunction()) {
-    Image *img = Nan::ObjectWrap::Unwrap<Image>(info.This());
-    img->onload = new Nan::Callback(value.As<Function>());
-  } else if (value->IsNull()) {
-    Image *img = Nan::ObjectWrap::Unwrap<Image>(info.This());
-    if (img->onload) {
-      delete img->onload;
-    }
-    img->onload = NULL;
-  }
-}
-
-/*
- * Get onerror callback.
- */
-
-NAN_GETTER(Image::GetOnerror) {
-  Image *img = Nan::ObjectWrap::Unwrap<Image>(info.This());
-  if (img->onerror) {
-    info.GetReturnValue().Set(img->onerror->GetFunction());
-  } else {
-    info.GetReturnValue().SetNull();
-  }
-}
-
-/*
- * Set onerror callback.
- */
-
-NAN_SETTER(Image::SetOnerror) {
-  if (value->IsFunction()) {
-    Image *img = Nan::ObjectWrap::Unwrap<Image>(info.This());
-    img->onerror = new Nan::Callback(value.As<Function>());
-  } else if (value->IsNull()) {
-    Image *img = Nan::ObjectWrap::Unwrap<Image>(info.This());
-    if (img->onerror) {
-        delete img->onerror;
-    }
-    img->onerror = NULL;
-  }
-}
-
-/*
  * Initialize a new Image.
  */
 
 @@ -377,8 +325,6 @@ Image::Image() {
   width = height = 0;
   naturalWidth = naturalHeight = 0;
   state = DEFAULT;
-  onload = NULL;
-  onerror = NULL;
 #ifdef HAVE_RSVG
   _rsvg = NULL;
   _is_svg = false;
 @@ -392,16 +338,6 @@ Image::Image() {
 
 Image::~Image() {
   clearData();
-
-  if (onerror) {
-    delete onerror;
-    onerror = NULL;
-  }
-
-  if (onload) {
-    delete onload;
-    onload = NULL;
-  }
 }
 
 /*
 @@ -418,7 +354,7 @@ Image::load() {
 }
 
 /*
- * Invoke onload (when assigned) and assign dimensions.
+ * Set state, assign dimensions.
  */
 
 void
 @@ -430,23 +366,6 @@ Image::loaded() {
   height = naturalHeight = cairo_image_surface_get_height(_surface);
   _data_len = naturalHeight * cairo_image_surface_get_stride(_surface);
   Nan::AdjustExternalMemory(_data_len);
-
-  if (onload != NULL) {
-    onload->Call(0, NULL);
-  }
-}
-
-/*
- * Invoke onerror (when assigned) with the given err.
- */
-
-void
-Image::error(Local<Value> err) {
-  Nan::HandleScope scope;
-  if (onerror != NULL) {
-    Local<Value> argv[1] = { err };
-    onerror->Call(1, argv);
-  }
 }
 
 /*
View  
6  src/Image.h
 @@ -40,23 +40,17 @@ class Image: public Nan::ObjectWrap {
     char *filename;
     int width, height;
     int naturalWidth, naturalHeight;
-    Nan::Callback *onload;
-    Nan::Callback *onerror;
     static Nan::Persistent<FunctionTemplate> constructor;
     static void Initialize(Nan::ADDON_REGISTER_FUNCTION_ARGS_TYPE target);
     static NAN_METHOD(New);
     static NAN_GETTER(GetSource);
-    static NAN_GETTER(GetOnload);
-    static NAN_GETTER(GetOnerror);
     static NAN_GETTER(GetComplete);
     static NAN_GETTER(GetWidth);
     static NAN_GETTER(GetHeight);
     static NAN_GETTER(GetNaturalWidth);
     static NAN_GETTER(GetNaturalHeight);
     static NAN_GETTER(GetDataMode);
     static NAN_SETTER(SetSource);
-    static NAN_SETTER(SetOnload);
-    static NAN_SETTER(SetOnerror);
     static NAN_SETTER(SetDataMode);
     static NAN_SETTER(SetWidth);
     static NAN_SETTER(SetHeight);
     inline uint8_t *data(){ return cairo_image_surface_get_data(_surface); }
     inline int stride(){ return cairo_image_surface_get_stride(_surface); }
     static int isPNG(uint8_t *data);
     static int isJPEG(uint8_t *data);
     static int isGIF(uint8_t *data);
     static int isSVG(uint8_t *data, unsigned len);
     static cairo_status_t readPNG(void *closure, unsigned char *data, unsigned len);
     inline int isComplete(){ return COMPLETE == state; }
     cairo_surface_t *surface();
     cairo_status_t loadSurface();
     cairo_status_t loadFromBuffer(uint8_t *buf, unsigned len);
     cairo_status_t loadPNGFromBuffer(uint8_t *buf);
     cairo_status_t loadPNG();
     void clearData();
 #ifdef HAVE_RSVG
     cairo_status_t loadSVGFromBuffer(uint8_t *buf, unsigned len);
     cairo_status_t loadSVG(FILE *stream);
     cairo_status_t renderSVGToSurface();
 #endif
 #ifdef HAVE_GIF
     cairo_status_t loadGIFFromBuffer(uint8_t *buf, unsigned len);
     cairo_status_t loadGIF(FILE *stream);
 #endif
 #ifdef HAVE_JPEG
     cairo_status_t loadJPEGFromBuffer(uint8_t *buf, unsigned len);
     cairo_status_t loadJPEG(FILE *stream);
     cairo_status_t decodeJPEGIntoSurface(jpeg_decompress_struct *info);
 #if CAIRO_VERSION_MINOR >= 10
     cairo_status_t decodeJPEGBufferIntoMimeSurface(uint8_t *buf, unsigned len);
     cairo_status_t assignDataAsMime(uint8_t *data, int len, const char *mime_type);
 #endif
 #endif
     void error(Local<Value> error);
     void loaded();
     cairo_status_t load();
     Image();
 
     enum {
         DEFAULT
       , LOADING
       , COMPLETE
     } state;
 
     enum data_mode_t {
         DATA_IMAGE = 1
       , DATA_MIME = 2
     } data_mode;
 
     typedef enum {
         UNKNOWN
       , GIF
       , JPEG
       , PNG
       , SVG
     } type;
 
     static type extension(const char *filename);
 
   private:
     cairo_surface_t *_surface;
     uint8_t *_data;
     int _data_len;
 #ifdef HAVE_RSVG
     RsvgHandle *_rsvg;
     bool _is_svg;
     int _svg_last_width;
     int _svg_last_height;
 #endif
     ~Image();
 };
 
 #endif
