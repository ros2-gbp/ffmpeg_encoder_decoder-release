^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package ffmpeg_encoder_decoder
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

3.0.2 (2026-12-17)
------------------
* encoder: Make exact rounding in the encoder's swscale context optional
  Before this commit, Encoder::doOpenCodec() created the Encoder's
  swscale context with the flag SWS_ACCURATE_RND. SWS_ACCURATE_RND makes
  swscale use more precise rounding and disables some of its faster
  conversion routines. sws_scale() pays for this precision on every
  frame in the image callback of the publisher. The precision brings no
  visible benefit, because the lossy codec that follows discards far
  more detail than the rounding preserves.
  This commit adds Encoder::setAccurateRounding(bool), which defaults to
  false, and creates the Encoder's swscale context with SWS_ACCURATE_RND
  only when it is enabled. By default, the color conversion in the
  Encoder now rounds slightly differently, so encoded pixel values may
  change. This commit does not change the Decoder's swscale context,
  which keeps SWS_ACCURATE_RND.
  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Co-authored-by: Michal Sojka <michal.sojka@cvut.cz>
* encoder: Pass source images to swscale as they are
  Before this commit, Encoder::encodeImage() converted every image to bgr8
  with cv_bridge::toCvCopy(), because the cv_bridge target format of the
  Encoder defaulted to bgr8 and foxglove_compressed_video_transport does
  not change it. Encoder::doEncodeImage() then calls sws_scale() to
  convert the bgr8 image to the pixel format of the codec, e.g. YUV420P.
  For an rgb8 image, cv_bridge::toCvCopy() copied the full frame (6 MB at
  1920x1080) and swapped two channels. For a yuv422_yuy2 (YUYV) image,
  cv_bridge converted YUV to BGR, and sws_scale() immediately converted
  BGR back to YUV. Both conversions run in the image callback of the
  publisher, so they add to the processing time of every frame. On a
  Jetson AGX Orin with 1920x1080 images, sws_scale() alone took about
  17 ms per frame, half of the frame period at 30 Hz.
  This commit changes the Encoder to hand source images to sws_scale()
  unchanged:
  - The cv_bridge target format now defaults to empty. If the user does
  not set one with Encoder::setCVBridgeTargetFormat(),
  Encoder::doOpenCodec() uses the source encoding when sws_scale() reads
  it directly (rgb8, bgr8, rgba8, bgra8, yuv422, yuv422_yuy2; see
  utils::requires_cv_bridge_conversion()), and bgr8 otherwise, as
  before. A target format set by the user stays as it is.
  - If the message encoding equals the cv_bridge target format and the
  image rows have no padding, Encoder::encodeImage() wraps the message
  data in a cv::Mat of the same size and OpenCV type, instead of
  copying it with cv_bridge::toCvCopy(). Encoder::encodeImage() still
  copies images with row padding, because Encoder::doEncodeImage()
  expects rows without padding.
  - New tests encode rgb8, yuv422_yuy2 and yuv422 images without a
  cv_bridge target format and check the decoded images and the packet
  sizes that the Encoder reports during encoding.
  For a YUYV source and a YUV420P codec format, sws_scale() now only
  unpacks the image into planes and subsamples its chroma vertically; no
  RGB conversion takes place.
  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Co-authored-by: Michal Sojka <michal.sojka@cvut.cz>
* utils: Map yuv422 and yuv422_yuy2 to their packed pixel formats
  Before this commit, ros_to_av_pix_format() in src/utils.cpp mapped the
  ROS encoding yuv422 to AV_PIX_FMT_YUV422P and yuv422_yuy2 to
  AV_PIX_FMT_YUV422P16LE. Both AV\_* pixel formats are planar and have 2
  and 4 bytes per pixel, respectively.
  sensor_msgs/image_encodings.hpp lists yuv422 as a deprecated alias of
  uyvy and yuv422_yuy2 as a deprecated alias of yuyv. All four encodings
  are packed (not planar) formats with 2 bytes per pixel. With this wrong
  pixel format mapping, swscale reads or writes a different memory layout
  than the ROS image has:
  - By default, the Decoder converts each decoded frame back to the
  original encoding of the stream. For a stream that an Encoder
  created from yuv422_yuy2 images, e.g. from a RealSense camera that
  publishes YUYV, the Decoder allocates the output image for 2 bytes
  per pixel, but swscale writes planar data with 4 bytes per pixel
  into it.
  - If an application calls Encoder::setCVBridgeTargetFormat() with
  yuv422_yuy2, swscale reads the source image as 16-bit planar data
  and reads beyond the end of the image buffer.
  This commit maps yuv422 to AV_PIX_FMT_UYVY422 and yuv422_yuy2 to
  AV_PIX_FMT_YUYV422, the pixel formats that ros_to_av_pix_format()
  already uses for uyvy and yuyv.
  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Co-authored-by: Michal Sojka <michal.sojka@cvut.cz>
* Use portable bit-rate logging in ffmpeg_encoder_decoder
  This upstreams RoboStack downstream patch `patch/ros-rolling-ffmpeg-encoder-decoder.unix.patch`.
  bitRate\_ is int64_t, so logging it through a long-specific format can warn or fail on platforms where long and int64_t differ. Use the PRId64 format macro from <cinttypes> so the printf-style log format matches the fixed-width integer type portably.
* update README to fix broken CI links
* preserve PKG_CONFIG_PATH instead of overwriting it
* undo deprecation of encodeImage(mat, header)
* fix bug with workflow
* Contributors: Alistair English, Bernd Pfrommer, Daisuke Nishimatsu, Lukáš Pospíchal

3.0.1 (2025-08-22)
------------------
* new CI workflow
* Contributors: Bernd Pfrommer

3.0.0 (2025-08-08)
------------------
* added utility functions for splitting
* better error message when filtering decoder
* use mutex to make thread safe
* improved documentation
* use comma-separated decoder list now, use semi-colon to separate encodings
* new feature: can set AV options for decoder
* fix uninitialized memory bug
* reworked tests to cover bayer
* fix debug printout for AV_PIX_FMT_NONE
* filter misconfigured decoders
* fix bug with non-accel pix fmt
* fix nvenc encoding by looking at transfer TO formats
* decoder flush(), decoder testing, improved api docs
* new interfaces to support decoder fallback, encoder avoids cuda and vaapi hard coding, improved flush
* Contributors: Bernd Pfrommer

2.0.1 (2025-05-26)
------------------
* avoid ament_target_dependencies
* When using CMake >= 3.24 use CMAKE_COMPILE_WARNING_AS_ERROR variable
* only build on most recent distros
* Fix deprecated libavcodec (`#1 <https://github.com/ros-misc-utilities/ffmpeg_encoder_decoder/issues/1>`_)
  * fix deprecated features for libav 7
  * fix formatting errors
* Contributors: Bernd Pfrommer, Silvio Traversaro

2.0.0 (2025-03-15)
------------------
* added CRF and updated docs
* Contributors: Bernd Pfrommer

1.0.1 (2024-08-30)
------------------
* initial commit
* Contributors: Bernd Pfrommer
