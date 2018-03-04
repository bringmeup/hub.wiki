Sort-of boots ok. Nothing OBVIOUSLY wrong in logs (have not been looking, though)

```
--------- beginning of main
01-01 00:00:01.080   194   194 W auditd  : type=2000 audit(0.0:1): initialized
01-01 00:00:01.600   194   194 I auditd  : type=1403 audit(0.0:2): policy loaded auid=4294967295 ses=4294967295
01-01 00:00:03.573   201   201 I         : debuggerd: starting
--------- beginning of system
01-01 00:00:03.722   202   202 I vold    : Vold 3.0 (the awakening) firing up
01-01 00:00:03.722   202   202 V vold    : Detected support for: exfat ext4 f2fs ntfs vfat
01-01 00:00:03.733   202   202 W Vold    : Tearing down stale mount /mnt/shm
01-01 00:00:04.042   202   209 D vold    : e4crypt_init_user0
01-01 00:00:04.042   202   209 D vold    : e4crypt_prepare_user_storage for volume null, user 0, serial 0, flags 1
01-01 00:00:04.042   202   209 D vold    : Preparing: /data/system/users/0
01-01 00:00:04.051   202   209 D vold    : Preparing: /data/misc/profiles/cur/0
01-01 00:00:04.052   202   209 D vold    : Preparing: /data/misc/profiles/cur/0/foreign-dex
01-01 00:00:04.053   202   209 D vold    : Preparing: /data/system_de/0
01-01 00:00:04.054   202   209 D vold    : Preparing: /data/misc_de/0
01-01 00:00:04.054   202   209 D vold    : Preparing: /data/user_de/0
01-01 00:00:04.055   202   209 D vold    : e4crypt_unlock_user_key 0 serial=0 token_present=0
01-01 00:00:04.058     1     1 I vdc     : 200 205 Command succeeded
01-01 00:00:04.099   210   210 I /system/bin/tzdatacheck: tzdata file /data/misc/zoneinfo/current/tzdata does not exist. No action required.
01-01 00:00:04.210   214   214 I init    : type=1400 audit(0.0:3): avc: denied { entrypoint } for path="/system/bin/uim-sysfs" dev="mmcblk1p5" ino=391 scontext=u:r:hci_attach:s0 tcontext=u:object_r:system_file:s0 tclass=file permissive=1
01-01 00:00:05.096   226   226 I mediacodec: @@@ mediacodecservice starting
01-01 00:00:05.099   226   226 W /system/bin/mediacodec: libminijail: allowing syscall: clock_gettime
01-01 00:00:05.099   226   226 W /system/bin/mediacodec: libminijail: allowing syscall: connect
01-01 00:00:05.099   226   226 W /system/bin/mediacodec: libminijail: allowing syscall: fcntl64
01-01 00:00:05.099   226   226 W /system/bin/mediacodec: libminijail: allowing syscall: socket
01-01 00:00:05.100   226   226 W /system/bin/mediacodec: libminijail: allowing syscall: writev
01-01 00:00:05.101   226   226 W /system/bin/mediacodec: libminijail: logging seccomp filter failures
01-01 00:00:05.184   215   215 I lowmemorykiller: Using in-kernel low memory killer interface
01-01 00:00:05.198   214   214 E uim-sysfs: unexpected - found 0 kim devices
01-01 00:00:05.310   224   224 I         : installd firing up
01-01 00:00:05.312   236   236 I perfprofd: starting Android Wide Profiling daemon
01-01 00:00:05.353   236   236 E perfprofd: unable to open configuration file /data/data/com.google.android.gms/files/perfprofd.conf
01-01 00:00:05.353   236   236 I perfprofd: random seed set to 1222825057
01-01 00:00:05.450   228   228 V MediaUtils: physMem: 2110009344
01-01 00:00:05.450   228   228 V MediaUtils: requested limit: 422001860
01-01 00:00:05.450   228   228 V MediaUtils: actual limit: 3221225472
01-01 00:00:05.450   228   228 V MediaUtils: original limits: 4294967295/4294967295
01-01 00:00:05.450   228   228 V MediaUtils: new limits: 3221225472/4294967295
01-01 00:00:05.450   228   228 W /system/bin/mediaextractor: libminijail: allowing syscall: clock_gettime
01-01 00:00:05.450   228   228 W /system/bin/mediaextractor: libminijail: allowing syscall: connect
01-01 00:00:05.450   228   228 W /system/bin/mediaextractor: libminijail: allowing syscall: fcntl64
01-01 00:00:05.451   228   228 W /system/bin/mediaextractor: libminijail: allowing syscall: socket
01-01 00:00:05.451   228   228 W /system/bin/mediaextractor: libminijail: allowing syscall: writev
01-01 00:00:05.452   228   228 W /system/bin/mediaextractor: libminijail: logging seccomp filter failures
01-01 00:00:05.466   217   217 I SurfaceFlinger: SurfaceFlinger is starting
01-01 00:00:05.467   217   217 I SurfaceFlinger: SurfaceFlinger's main thread ready to run. Initializing graphics H/W...
01-01 00:00:05.480   221   221 I audioserver: type=1400 audit(0.0:4): avc: denied { read } for name="psched" dev="proc" ino=4026531997 scontext=u:r:audioserver:s0 tcontext=u:object_r:proc_net:s0 tclass=file permissive=1
01-01 00:00:05.480   221   221 I audioserver: type=1400 audit(0.0:5): avc: denied { open } for path="/proc/221/net/psched" dev="proc" ino=4026531997 scontext=u:r:audioserver:s0 tcontext=u:object_r:proc_net:s0 tclass=file permissive=1
01-01 00:00:05.480   221   221 I audioserver: type=1400 audit(0.0:6): avc: denied { getattr } for path="/proc/221/net/psched" dev="proc" ino=4026531997 scontext=u:r:audioserver:s0 tcontext=u:object_r:proc_net:s0 tclass=file permissive=1
01-01 00:00:05.494   221   221 I         : sMaxFastTracks = 8
01-01 00:00:05.495   221   221 I audioserver: ServiceManager: 0xb1799360
01-01 00:00:05.496   221   221 W BatteryNotifier: batterystats service unavailable!
01-01 00:00:05.496   221   221 I AudioFlinger: Using default 3000 mSec as standby time.
01-01 00:00:05.497   221   221 I AudioPolicyService: AudioPolicyService CSTOR in new mode
01-01 00:00:05.534   227   227 I mediaserver: ServiceManager: 0xac2993c0
01-01 00:00:05.617   230   230 I mediaserver: ServiceManager: 0xb4c193c0
01-01 00:00:05.657   230   230 W BatteryNotifier: batterystats service unavailable!
01-01 00:00:05.708   234   234 I gatekeeperd: Starting gatekeeperd...
01-01 00:00:05.709   231   231 I Netd    : Netd 1.0 starting
01-01 00:00:05.731   231   231 D TetherController: Setting IP forward enable = 0
01-01 00:00:05.732   234   234 W gatekeeperd: falling back to software GateKeeper
01-01 00:00:05.743   221   221 E audio_hw_primary: no supported sound card found, aborting.
01-01 00:00:05.744   221   221 E AudioFlinger: int android::load_audio_interface(const char *, audio_hw_device_t **) couldn't open audio hw device in audio.primary (Invalid argument)
01-01 00:00:05.744   221   221 E AudioFlinger: loadHwModule() error -22 loading module primary
01-01 00:00:05.744   221   221 W APM_AudioPolicyManager: could not open HW module primary
01-01 00:00:05.748   221   221 I bt_a2dp_hw: adev_open:  adev_open in A2dp_hw module
01-01 00:00:05.748   221   221 I AudioFlinger: loadHwModule() Loaded a2dp audio interface from A2DP Audio HW HAL (audio) handle 10
01-01 00:00:05.756   221   221 I AudioFlinger: loadHwModule() Loaded usb audio interface from USB audio HW HAL (audio) handle 18
01-01 00:00:05.767   221   221 I r_submix: adev_open(name=audio_hw_if)
01-01 00:00:05.767   221   221 I r_submix: adev_init_check()
01-01 00:00:05.767   221   221 I AudioFlinger: loadHwModule() Loaded r_submix audio interface from Wifi Display audio HAL (audio) handle 26
01-01 00:00:05.768   221   221 D r_submix: adev_open_input_stream(addr=0)
01-01 00:00:05.768   221   221 D r_submix: submix_audio_device_create_pipe_l(addr=0, idx=9)
01-01 00:00:05.768   221   221 D r_submix:   now using address 0 for route 9
01-01 00:00:05.770   221   248 I AudioFlinger: AudioFlinger's thread 0xb1283ec0 ready to run
01-01 00:00:05.770   221   221 D r_submix: adev_close_input_stream()
01-01 00:00:05.770   221   221 D r_submix: submix_audio_device_release_pipe_l(idx=9) addr=0
01-01 00:00:05.770   221   221 D r_submix: submix_audio_device_destroy_pipe_l(): pipe destroyed
01-01 00:00:05.770   221   221 W APM_AudioPolicyManager: Output device 00000002 unreachable
01-01 00:00:05.770   221   221 W APM_AudioPolicyManager: Input device 80000004 unreachable
01-01 00:00:05.770   221   221 E APM_AudioPolicyManager: Default device 00000002 is unreachable
01-01 00:00:05.770   221   221 E APM_AudioPolicyManager: Failed to open primary output
01-01 00:00:05.773   221   221 I RadioService: RadioService
01-01 00:00:05.774   221   221 I RadioService: onFirstRef
01-01 00:00:05.774   221   221 E RadioService: couldn't load radio module radio.primary (No such file or directory)
01-01 00:00:05.776   221   221 E SoundTriggerHwService: couldn't load sound trigger module sound_trigger.primary (No such file or directory)
01-01 00:00:05.781   225   225 I keystore: Found keymaster0 module Keymaster OpenSSL HAL, version 2
01-01 00:00:05.781   225   225 I SoftKeymaster: system/keymaster/soft_keymaster_device.cpp, Line 131: Creating device
01-01 00:00:05.781   225   225 D SoftKeymaster: system/keymaster/soft_keymaster_device.cpp, Line 132: Device address: 0xa7db2000
01-01 00:00:05.781   225   225 I keystore: Keymaster0 module is software-only.  Using SoftKeymasterDevice instead.
01-01 00:00:05.782   225   225 I SoftKeymaster: system/keymaster/soft_keymaster_device.cpp, Line 131: Creating device
01-01 00:00:05.782   225   225 D SoftKeymaster: system/keymaster/soft_keymaster_device.cpp, Line 132: Device address: 0xa7db2200
01-01 00:00:05.809   217   217 D libEGL  : loaded /system/lib/egl/libEGL_VIVANTE.so
01-01 00:00:06.146   222   222 I cameraserver: ServiceManager: 0xae299360
01-01 00:00:06.146   222   222 I CameraService: CameraService started (pid=222)
01-01 00:00:06.146   222   222 I CameraService: CameraService process starting
01-01 00:00:06.147   222   222 W BatteryNotifier: batterystats service unavailable!
01-01 00:00:06.147   222   222 W BatteryNotifier: batterystats service unavailable!
01-01 00:00:06.198   217   217 D libEGL  : loaded /system/lib/egl/libGLESv1_CM_VIVANTE.so
01-01 00:00:06.260   222   222 I cameraserver: type=1400 audit(0.0:7): avc: denied { read } for name="psched" dev="proc" ino=4026531997 scontext=u:r:cameraserver:s0 tcontext=u:object_r:proc_net:s0 tclass=file permissive=1
01-01 00:00:06.260   222   222 I cameraserver: type=1400 audit(0.0:8): avc: denied { open } for path="/proc/222/net/psched" dev="proc" ino=4026531997 scontext=u:r:cameraserver:s0 tcontext=u:object_r:proc_net:s0 tclass=file permissive=1
01-01 00:00:06.260   222   222 I cameraserver: type=1400 audit(0.0:9): avc: denied { getattr } for path="/proc/222/net/psched" dev="proc" ino=4026531997 scontext=u:r:cameraserver:s0 tcontext=u:object_r:proc_net:s0 tclass=file permissive=1
01-01 00:00:06.270   222   222 I FslCameraHAL: void CameraHAL::enumSensorSet()
01-01 00:00:06.270   222   222 I FslCameraHAL: int32_t CameraHAL::matchDevNodes()
01-01 00:00:06.271   222   222 I FslCameraHAL: getNodeName: dev path:/dev/video0
01-01 00:00:06.275   222   222 W FslCameraHAL: int32_t CameraHAL::getNodeName(const char *, char *, size_t) open dev path:/dev/video0 failed:Try again
01-01 00:00:06.275   222   222 I FslCameraHAL: getNodeName: dev path:/dev/video1
01-01 00:00:06.297   222   222 W FslCameraHAL: int32_t CameraHAL::getNodeName(const char *, char *, size_t) open dev path:/dev/video1 failed:Try again
01-01 00:00:06.297   222   222 I FslCameraHAL: getNodeName: dev path:/dev/video2
01-01 00:00:06.302   222   222 W FslCameraHAL: int32_t CameraHAL::getNodeName(const char *, char *, size_t) open dev path:/dev/video2 failed:Try again
01-01 00:00:06.302   222   222 I FslCameraHAL: getNodeName: dev path:/dev/video3
01-01 00:00:06.306   222   222 W FslCameraHAL: int32_t CameraHAL::getNodeName(const char *, char *, size_t) open dev path:/dev/video3 failed:Try again
01-01 00:00:06.306   222   222 I FslCameraHAL: getNodeName: dev path:/dev/video16
01-01 00:00:06.306   222   222 W FslCameraHAL: int32_t CameraHAL::getNodeName(const char *, char *, size_t) open dev path:/dev/video16 failed:Permission denied
01-01 00:00:06.306   222   222 I FslCameraHAL: getNodeName: dev path:/dev/video17
01-01 00:00:06.306   222   222 W FslCameraHAL: int32_t CameraHAL::getNodeName(const char *, char *, size_t) dev path:/dev/video17 is not capture
01-01 00:00:06.306   222   222 I FslCameraHAL: matchPropertyName: index:0, ov5640_mipi,tc358743_mipi
01-01 00:00:06.306   222   222 I FslCameraHAL: index:0, propName:ov5640_mipi
01-01 00:00:06.306   222   222 I FslCameraHAL: int32_t CameraHAL::matchNodeName(const char *, nodeSet *, int32_t)
01-01 00:00:06.306   222   222 I FslCameraHAL: index:0, propName:tc358743_mipi
01-01 00:00:06.306   222   222 I FslCameraHAL: int32_t CameraHAL::matchNodeName(const char *, nodeSet *, int32_t)
01-01 00:00:06.306   222   222 I FslCameraHAL: matchPropertyName: index:1, ov5642_camera,ov5640_camera
01-01 00:00:06.306   222   222 I FslCameraHAL: index:1, propName:ov5642_camera
01-01 00:00:06.306   222   222 I FslCameraHAL: int32_t CameraHAL::matchNodeName(const char *, nodeSet *, int32_t)
01-01 00:00:06.306   222   222 I FslCameraHAL: index:1, propName:ov5640_camera
01-01 00:00:06.307   222   222 I FslCameraHAL: int32_t CameraHAL::matchNodeName(const char *, nodeSet *, int32_t)
01-01 00:00:06.307   222   222 I FslCameraHAL: camera number is 0
01-01 00:00:06.307   222   222 E cutils-trace: Error opening trace file: Permission denied (13)
01-01 00:00:06.307   222   222 I CameraService: Loaded "Default Camera HAL" camera module
01-01 00:00:06.307   222   222 I ServiceManager: Waiting for service media.camera.proxy...
01-01 00:00:06.401   217   217 D libEGL  : loaded /system/lib/egl/libGLESv2_VIVANTE.so
01-01 00:00:06.665   217   217 I imx6.gralloc: open gpu gralloc module!
01-01 00:00:06.670   217   217 I imx6.gralloc: fb_device_open dispid:0, fb:0
01-01 00:00:06.775   217   217 I imx6.gralloc: 16bpp setting of Framebuffer with RGB565 format!
01-01 00:00:06.775   217   217 W imx6.gralloc: using (fd=12)
01-01 00:00:06.775   217   217 W imx6.gralloc: id           = DISP3 BG - DI1
01-01 00:00:06.775   217   217 W imx6.gralloc: xres         = 1920 px
01-01 00:00:06.775   217   217 W imx6.gralloc: yres         = 1080 px
01-01 00:00:06.775   217   217 W imx6.gralloc: xres_virtual = 1920 px
01-01 00:00:06.775   217   217 W imx6.gralloc: yres_virtual = 3264 px
01-01 00:00:06.775   217   217 W imx6.gralloc: bpp          = 16
01-01 00:00:06.775   217   217 W imx6.gralloc: r            = 11:5
01-01 00:00:06.775   217   217 W imx6.gralloc: g            =  5:6
01-01 00:00:06.775   217   217 W imx6.gralloc: b            =  0:5
01-01 00:00:06.775   217   217 W imx6.gralloc: width        = 305 mm (159.895081 dpi)
01-01 00:00:06.775   217   217 W imx6.gralloc: height       = 171 mm (160.421051 dpi)
01-01 00:00:06.775   217   217 W imx6.gralloc: refresh rate = 60.00 Hz
01-01 00:00:06.815   217   217 I FslHwcomposer: using fsl hwc!!!
01-01 00:00:06.815   217   217 I FslHwcomposer: hwc_device_open,579
01-01 00:00:06.815   217   217 I FslHwcomposer: using fsl hwc!
01-01 00:00:06.816   217   217 I FslHwcomposer: fb0 is ldb
01-01 00:00:06.816   217   217 I FslHwcomposer:  device
01-01 00:00:06.816   217   217 I FslHwcomposer: fb1 is overlay device
01-01 00:00:06.816   217   217 W FslHwcomposer: open /sys/class/graphics/fb2 failed
01-01 00:00:06.816   217   217 W FslHwcomposer: open /sys/class/graphics/fb3 failed
01-01 00:00:06.816   217   217 W FslHwcomposer: open /sys/class/graphics/fb4 failed
01-01 00:00:06.816   217   217 W FslHwcomposer: open /sys/class/graphics/fb5 failed
01-01 00:00:06.817   217   217 I FslHwcomposer: hwcomposer: open framebuffer fb0
01-01 00:00:06.817   217   217 I imx6.gralloc: fb_device_open dispid:0, fb:0
01-01 00:00:06.817   217   217 I imx6.gralloc: display already initialized...
01-01 00:00:06.817   217   217 I FslHwcomposer: hwc_device_open,426
01-01 00:00:06.817   217   217 I SurfaceFlinger: Using composer version 1.3
01-01 00:00:06.817   217   217 E FslHwcomposer: unknown display attribute 6
01-01 00:00:06.817   217   217 W SurfaceFlinger: no suitable EGLConfig found, trying a simpler query
01-01 00:00:06.817   217   217 I SurfaceFlinger: EGL information:
01-01 00:00:06.817   217   217 I SurfaceFlinger: vendor    : Android
01-01 00:00:06.817   217   217 I SurfaceFlinger: version   : 1.4 Android META-EGL
01-01 00:00:06.817   217   217 I SurfaceFlinger: extensions: EGL_KHR_get_all_proc_addresses EGL_ANDROID_presentation_time EGL_KHR_swap_buffers_with_damage EGL_ANDROID_create_native_client_buffer EGL_ANDROID_front_buffer_auto_refresh EGL_KHR_image EGL_KHR_image_base EGL_KHR_image_pixmap EGL_KHR_lock_surface EGL_KHR_gl_texture_2D_image EGL_KHR_gl_texture_cubemap_image EGL_KHR_gl_renderbuffer_image EGL_KHR_reusable_sync EGL_KHR_fence_sync EGL_KHR_create_context EGL_KHR_surfaceless_context EGL_EXT_create_context_robustness EGL_ANDROID_image_native_buffer EGL_KHR_wait_sync EGL_ANDROID_recordable EGL_EXT_buffer_age 
01-01 00:00:06.817   217   217 I SurfaceFlinger: Client API: OpenGL_ES
01-01 00:00:06.817   217   217 I SurfaceFlinger: EGLSurface: 5-6-5-0, config=0x1
01-01 00:00:06.866   217   217 I SurfaceFlinger: OpenGL ES informations:
01-01 00:00:06.866   217   217 I SurfaceFlinger: vendor    : Vivante Corporation
01-01 00:00:06.866   217   217 I SurfaceFlinger: renderer  : Vivante GC2000+
01-01 00:00:06.866   217   217 I SurfaceFlinger: version   : OpenGL ES 3.1 V6.2.0.p2.79565
01-01 00:00:06.866   217   217 I SurfaceFlinger: extensions: GL_EXT_debug_marker GL_OES_vertex_type_10_10_10_2 GL_OES_vertex_half_float GL_OES_element_index_uint GL_OES_mapbuffer GL_OES_vertex_array_object GL_OES_compressed_ETC1_RGB8_texture GL_OES_compressed_paletted_texture GL_OES_texture_npot GL_OES_rgb8_rgba8 GL_OES_depth_texture GL_OES_depth_texture_cube_map GL_OES_depth24 GL_OES_depth32 GL_OES_packed_depth_stencil GL_OES_fbo_render_mipmap GL_OES_get_program_binary GL_OES_fragment_precision_high GL_OES_standard_derivatives GL_OES_EGL_image GL_OES_EGL_image_external GL_OES_EGL_sync GL_OES_texture_stencil8 GL_OES_shader_image_atomic GL_OES_texture_storage_multisample_2d_array GL_OES_required_internalformat GL_OES_surfaceless_context GL_OES_texture_half_float GL_OES_texture_float GL_KHR_texture_compression_astc_ldr GL_KHR_blend_equation_advanced GL_KHR_debug GL_KHR_robustness GL_EXT_texture_type_2_10_10_10_REV GL_EXT_texture_filter_anisotropic GL_EXT_texture_format_BGRA8888 GL_EXT_read_format_bgra GL_EXT_multi_draw_arrays GL_EXT_frag_depth GL_EXT_discard
01-01 00:00:06.866   217   217 I SurfaceFlinger: GL_MAX_TEXTURE_SIZE = 8192
01-01 00:00:06.866   217   217 I SurfaceFlinger: GL_MAX_VIEWPORT_DIMS = 8192
01-01 00:00:06.869   217   217 E cutils-trace: Error opening trace file: Permission denied (13)
01-01 00:00:06.871   217   217 I imx6.gralloc: fb_device_open dispid:0, fb:0
01-01 00:00:06.871   217   217 I imx6.gralloc: display already initialized...
01-01 00:00:06.871   217   217 I v_egl   : FramebufferSurface: bufferCount=3
01-01 00:00:06.871   217   217 E libEGL  : eglSetSwapRectangleANDROID:1984 error 300d (EGL_BAD_SURFACE)
01-01 00:00:07.213   217   217 D SurfaceFlinger: shader cache generated - 24 shaders in 338.550659 ms
01-01 00:00:07.215   217   217 D SurfaceFlinger: Set power mode=2, type=0 flinger=0xa6db2000
01-01 00:00:07.242   217   217 I FslHwcomposer: prepare: targetHandle is null
01-01 00:00:07.308   222   222 I ServiceManager: Waiting for service media.camera.proxy...
01-01 00:00:08.244   220   220 D AndroidRuntime: >>>>>> START com.android.internal.os.ZygoteInit uid 0 <<<<<<
01-01 00:00:08.308   222   222 I ServiceManager: Waiting for service media.camera.proxy...
01-01 00:00:08.420   326   326 I bootanimation: type=1400 audit(0.0:10): avc: denied { read } for name="psched" dev="proc" ino=4026531997 scontext=u:r:bootanim:s0 tcontext=u:object_r:proc_net:s0 tclass=file permissive=1
01-01 00:00:08.420   326   326 I bootanimation: type=1400 audit(0.0:11): avc: denied { open } for path="/proc/326/net/psched" dev="proc" ino=4026531997 scontext=u:r:bootanim:s0 tcontext=u:object_r:proc_net:s0 tclass=file permissive=1
01-01 00:00:08.420   326   326 I bootanimation: type=1400 audit(0.0:12): avc: denied { getattr } for path="/proc/326/net/psched" dev="proc" ino=4026531997 scontext=u:r:bootanim:s0 tcontext=u:object_r:proc_net:s0 tclass=file permissive=1
01-01 00:00:08.499   326   392 D libEGL  : loaded /system/lib/egl/libEGL_VIVANTE.so
01-01 00:00:08.517   220   220 D AndroidRuntime: CheckJNI is ON
01-01 00:00:08.534   326   392 D libEGL  : loaded /system/lib/egl/libGLESv1_CM_VIVANTE.so
01-01 00:00:08.572   220   220 I art     : option[0]=-Xzygote
01-01 00:00:08.572   220   220 I art     : option[1]=-Xcheck:jni
01-01 00:00:08.572   220   220 I art     : option[2]=-Xstacktracefile:/data/anr/traces.txt
01-01 00:00:08.572   220   220 I art     : option[3]=exit
01-01 00:00:08.572   220   220 I art     : option[4]=vfprintf
01-01 00:00:08.572   220   220 I art     : option[5]=sensitiveThread
01-01 00:00:08.572   220   220 I art     : option[6]=-verbose:gc
01-01 00:00:08.572   220   220 I art     : option[7]=-Xms8m
01-01 00:00:08.572   220   220 I art     : option[8]=-Xmx384m
01-01 00:00:08.572   220   220 I art     : option[9]=-XX:HeapGrowthLimit=128m
01-01 00:00:08.572   220   220 I art     : option[10]=-XX:HeapMinFree=512k
01-01 00:00:08.572   220   220 I art     : option[11]=-XX:HeapMaxFree=8m
01-01 00:00:08.573   220   220 I art     : option[12]=-XX:HeapTargetUtilization=0.75
01-01 00:00:08.573   220   220 I art     : option[13]=-Xusejit:true
01-01 00:00:08.573   220   220 I art     : option[14]=-Xjitsaveprofilinginfo
01-01 00:00:08.573   220   220 I art     : option[15]=-agentlib:jdwp=transport=dt_android_adb,suspend=n,server=y
01-01 00:00:08.573   220   220 I art     : option[16]=-Xlockprofthreshold:500
01-01 00:00:08.573   220   220 I art     : option[17]=-Ximage-compiler-option
01-01 00:00:08.573   220   220 I art     : option[18]=--runtime-arg
01-01 00:00:08.573   220   220 I art     : option[19]=-Ximage-compiler-option
01-01 00:00:08.573   220   220 I art     : option[20]=-Xms64m
01-01 00:00:08.573   220   220 I art     : option[21]=-Ximage-compiler-option
01-01 00:00:08.573   220   220 I art     : option[22]=--runtime-arg
01-01 00:00:08.573   220   220 I art     : option[23]=-Ximage-compiler-option
01-01 00:00:08.573   220   220 I art     : option[24]=-Xmx64m
01-01 00:00:08.573   220   220 I art     : option[25]=-Ximage-compiler-option
01-01 00:00:08.573   220   220 I art     : option[26]=--compiler-filter=verify-at-runtime
01-01 00:00:08.573   220   220 I art     : option[27]=-Ximage-compiler-option
01-01 00:00:08.573   220   220 I art     : option[28]=--image-classes=/system/etc/preloaded-classes
01-01 00:00:08.573   220   220 I art     : option[29]=-Ximage-compiler-option
01-01 00:00:08.573   220   220 I art     : option[30]=--compiled-classes=/system/etc/compiled-classes
01-01 00:00:08.573   220   220 I art     : option[31]=-Xcompiler-option
01-01 00:00:08.573   220   220 I art     : option[32]=--runtime-arg
01-01 00:00:08.573   220   220 I art     : option[33]=-Xcompiler-option
01-01 00:00:08.573   220   220 I art     : option[34]=-Xms64m
01-01 00:00:08.573   220   220 I art     : option[35]=-Xcompiler-option
01-01 00:00:08.573   220   220 I art     : option[36]=--runtime-arg
01-01 00:00:08.573   220   220 I art     : option[37]=-Xcompiler-option
01-01 00:00:08.573   220   220 I art     : option[38]=-Xmx512m
01-01 00:00:08.573   220   220 I art     : option[39]=-Ximage-compiler-option
01-01 00:00:08.573   220   220 I art     : option[40]=--instruction-set-variant=cortex-a9
01-01 00:00:08.573   220   220 I art     : option[41]=-Xcompiler-option
01-01 00:00:08.573   220   220 I art     : option[42]=--instruction-set-variant=cortex-a9
01-01 00:00:08.573   220   220 I art     : option[43]=-Ximage-compiler-option
01-01 00:00:08.574   220   220 I art     : option[44]=--instruction-set-features=default
01-01 00:00:08.574   220   220 I art     : option[45]=-Xcompiler-option
01-01 00:00:08.574   220   220 I art     : option[46]=--instruction-set-features=default
01-01 00:00:08.574   220   220 I art     : option[47]=-Duser.locale=en-US
01-01 00:00:08.574   220   220 I art     : option[48]=--cpu-abilist=armeabi-v7a,armeabi
01-01 00:00:08.574   220   220 I art     : option[49]=-Xfingerprint:nexwell/nexo/nexo:7.1.1/1.0.0-ga/20160530:eng/release-keys
01-01 00:00:08.785   326   392 D libEGL  : loaded /system/lib/egl/libGLESv2_VIVANTE.so
01-01 00:00:08.989   326   392 E cutils-trace: Error opening trace file: Permission denied (13)
01-01 00:00:09.001   326   392 I imx6.gralloc: open gpu gralloc module!
01-01 00:00:09.309   222   222 I ServiceManager: Waiting for service media.camera.proxy...
01-01 00:00:09.510   231   231 V NatController: runCmd(/system/bin/iptables -w -F natctrl_FORWARD) res=0
01-01 00:00:09.528   231   231 V NatController: runCmd(/system/bin/ip6tables -w -F natctrl_FORWARD) res=0
01-01 00:00:09.545   231   231 V NatController: runCmd(/system/bin/iptables -w -A natctrl_FORWARD -j DROP) res=0
01-01 00:00:09.565   231   231 V NatController: runCmd(/system/bin/iptables -w -t nat -F natctrl_nat_POSTROUTING) res=0
01-01 00:00:09.582   231   231 V NatController: runCmd(/system/bin/ip6tables -w -t raw -F natctrl_raw_PREROUTING) res=0
01-01 00:00:09.599   231   231 V NatController: runCmd(/system/bin/iptables -w -F natctrl_tether_counters) res=1
01-01 00:00:09.616   231   231 V NatController: runCmd(/system/bin/ip6tables -w -F natctrl_tether_counters) res=1
01-01 00:00:09.633   231   231 V NatController: runCmd(/system/bin/iptables -w -X natctrl_tether_counters) res=1
01-01 00:00:09.656   231   231 V NatController: runCmd(/system/bin/ip6tables -w -X natctrl_tether_counters) res=1
01-01 00:00:09.674   231   231 V NatController: runCmd(/system/bin/iptables -w -N natctrl_tether_counters) res=0
01-01 00:00:09.691   231   231 V NatController: runCmd(/system/bin/ip6tables -w -N natctrl_tether_counters) res=0
01-01 00:00:09.708   231   231 V NatController: runCmd(/system/bin/iptables -w -t mangle -A natctrl_mangle_FORWARD -p tcp --tcp-flags SYN SYN -j TCPMSS --clamp-mss-to-pmtu) res=0
01-01 00:00:10.077   231   231 E Netd    : cannot find interface dummy0
01-01 00:00:10.091   231   231 E Netd    : Unable to create netlink socket: Protocol not supported
01-01 00:00:10.091   231   231 W Netd    : Unable to open qlog quota socket, check if xt_quota2 can send via UeventHandler
01-01 00:00:10.092   231   231 D MDnsDS  : MDnsSdListener::Hander starting up
01-01 00:00:10.092   231   480 D MDnsDS  : MDnsSdListener starting to monitor
01-01 00:00:10.092   231   480 D MDnsDS  : Going to poll with pollCount 1
01-01 00:00:10.309   222   222 I ServiceManager: Waiting for service media.camera.proxy...
01-01 00:00:11.974   220   220 D ICU     : No timezone override file found: /data/misc/zoneinfo/current/icu/icu_tzdata.dat
01-01 00:00:12.994   220   220 E memtrack: Couldn't load memtrack module (No such file or directory)
01-01 00:00:12.994   220   220 E android.os.Debug: failed to load memtrack module: -2
01-01 00:00:12.997   220   220 I Radio-JNI: register_android_hardware_Radio DONE
01-01 00:00:13.119   220   220 I SamplingProfilerIntegration: Profiling disabled.
01-01 00:00:13.120   220   220 D Zygote  : begin preload
01-01 00:00:13.120   220   220 I Zygote  : Installing ICU cache reference pinning...
01-01 00:00:13.146   220   220 I Zygote  : Preloading ICU data...
01-01 00:00:13.665   220   220 I Zygote  : Preloading classes...
01-01 00:00:13.690   220   220 W Zygote  : Class not found for preloading: [Landroid.view.Display$ColorTransform;
01-01 00:00:15.420   220   220 E Typeface: Error mapping font file /system/fonts/DroidSansFallback.ttf
01-01 00:00:16.027   220   220 I art     : Thread[1,tid=220,Native,Thread*=0xab805400,peer=0x12c060d0,"main"] recursive attempt to load library "/system/lib/libmedia_jni.so"
01-01 00:00:16.028   220   220 D MtpDeviceJNI: register_android_mtp_MtpDevice
01-01 00:00:16.028   220   220 I art     : Thread[1,tid=220,Native,Thread*=0xab805400,peer=0x12c060d0,"main"] recursive attempt to load library "/system/lib/libmedia_jni.so"
01-01 00:00:16.029   220   220 I art     : Thread[1,tid=220,Native,Thread*=0xab805400,peer=0x12c060d0,"main"] recursive attempt to load library "/system/lib/libmedia_jni.so"
01-01 00:00:16.822   220   220 W Zygote  : Class not found for preloading: android.view.Display$ColorTransform
01-01 00:00:16.823   220   220 W Zygote  : Class not found for preloading: android.view.Display$ColorTransform$1
01-01 00:00:17.153   220   220 I System  : Loaded time zone names for "" in 94ms (90ms in ICU)
01-01 00:00:17.211   220   220 I System  : Loaded time zone names for "en_US" in 58ms (53ms in ICU)
01-01 00:00:17.285   220   220 I Zygote  : ...preloaded 4158 classes in 3620ms.
01-01 00:00:17.285   220   220 I art     : VMRuntime.preloadDexCaches starting
01-01 00:00:17.537   220   220 I art     : VMRuntime.preloadDexCaches strings total=283758 before=39655 after=39655
01-01 00:00:17.537   220   220 I art     : VMRuntime.preloadDexCaches types total=23583 before=7877 after=7904
01-01 00:00:17.537   220   220 I art     : VMRuntime.preloadDexCaches fields total=112010 before=40900 after=41114
01-01 00:00:17.538   220   220 I art     : VMRuntime.preloadDexCaches methods total=197529 before=82452 after=83012
01-01 00:00:17.538   220   220 I art     : VMRuntime.preloadDexCaches finished
01-01 00:00:17.539   220   220 I Zygote  : Preloading resources...
01-01 00:00:17.549   220   490 I art     : Background concurrent mark sweep GC freed 13360(806KB) AllocSpace objects, 0(0B) LOS objects, 40% free, 1561KB/2MB, paused 3.145ms total 264.899ms
01-01 00:00:17.881   220   220 W Resources: Preloaded drawable resource #0x108025c (android:drawable/dialog_background_material) that varies with configuration!!
01-01 00:00:17.882   220   220 W Resources: Preloaded drawable resource #0x1080298 (android:drawable/editbox_dropdown_background_dark) that varies with configuration!!
01-01 00:00:17.893   220   220 W Resources: Preloaded color resource #0x10600e2 (android:color/material_grey_800) that varies with configuration!!
01-01 00:00:17.894   220   220 W Resources: Preloaded drawable resource #0x10802c9 (android:drawable/floating_popup_background_dark) that varies with configuration!!
01-01 00:00:18.006   220   220 W Resources: Preloaded drawable resource #0x108030b (android:drawable/ic_clear_disabled) that varies with configuration!!
01-01 00:00:18.008   220   220 W Resources: Preloaded drawable resource #0x1080310 (android:drawable/ic_clear_normal) that varies with configuration!!
01-01 00:00:18.013   220   220 W Resources: Preloaded drawable resource #0x1080359 (android:drawable/ic_go) that varies with configuration!!
01-01 00:00:18.022   220   220 W Resources: Preloaded drawable resource #0x1080038 (android:drawable/ic_menu_close_clear_cancel) that varies with configuration!!
01-01 00:00:18.027   220   220 W Resources: Preloaded drawable resource #0x1080045 (android:drawable/ic_menu_more) that varies with configuration!!
01-01 00:00:18.046   220   220 W Resources: Preloaded drawable resource #0x10804e8 (android:drawable/menu_background_fill_parent_width) that varies with configuration!!
01-01 00:00:18.135   220   220 W Resources: Preloaded drawable resource #0x108077e (android:drawable/text_edit_paste_window) that varies with configuration!!
01-01 00:00:18.142   220   220 W Resources: Preloaded drawable resource #0x1080096 (android:drawable/toast_frame) that varies with configuration!!
01-01 00:00:18.143   220   220 I Zygote  : ...preloaded 114 resources in 603ms.
01-01 00:00:18.157   220   220 W Resources: Preloaded color resource #0x106010b (android:color/background_cache_hint_selector_material_dark) that varies with configuration!!
01-01 00:00:18.158   220   220 W Resources: Preloaded color resource #0x1060110 (android:color/btn_default_material_dark) that varies with configuration!!
01-01 00:00:18.162   220   220 I Zygote  : ...preloaded 41 resources in 19ms.
01-01 00:00:18.173   220   220 D libEGL  : loaded /system/lib/egl/libEGL_VIVANTE.so
01-01 00:00:18.200   220   220 D libEGL  : loaded /system/lib/egl/libGLESv1_CM_VIVANTE.so
01-01 00:00:18.442   220   220 D libEGL  : loaded /system/lib/egl/libGLESv2_VIVANTE.so
01-01 00:00:18.633   220   220 I Zygote  : Preloading shared libraries...
01-01 00:00:18.679   220   220 I Zygote  : Uninstalled ICU cache reference pinning...
01-01 00:00:18.683   220   220 I Zygote  : Installed AndroidKeyStoreProvider in 4ms.
01-01 00:00:18.750   220   220 I Zygote  : Warmed up JCA providers in 67ms.
01-01 00:00:18.750   220   220 D Zygote  : end preload
01-01 00:00:18.750   220   220 I art     : Starting a blocking GC Explicit
01-01 00:00:18.771   220   220 I art     : Explicit concurrent mark sweep GC freed 3122(159KB) AllocSpace objects, 0(0B) LOS objects, 39% free, 2MB/3MB, paused 344us total 20.280ms
01-01 00:00:18.772   220   220 I art     : Starting a blocking GC Explicit
01-01 00:00:18.791   220   220 I art     : Explicit concurrent mark sweep GC freed 5(128B) AllocSpace objects, 0(0B) LOS objects, 39% free, 2MB/3MB, paused 346us total 19.142ms
01-01 00:00:18.816   220   490 I art     : Starting a blocking GC HeapTrim
01-01 00:00:18.819   220   220 I art     : Starting a blocking GC Background
01-01 00:00:18.890   220   220 I Zygote  : System server process 492 has been created
01-01 00:00:18.893   220   220 I Zygote  : Accepting command socket connections
01-01 00:00:18.905   492   492 I InstallerConnection: connecting...
01-01 00:00:18.907   224   224 I         : new connection
01-01 00:00:19.238   492   492 I InstallerConnection: disconnecting...
01-01 00:00:19.238   224   224 E         : eof
01-01 00:00:19.238   224   224 E         : failed to read size
01-01 00:00:19.238   224   224 I         : closing connection
01-01 00:00:19.611   492   492 W SystemServer: System clock is before 1970; setting to 1970.
01-01 00:00:19.614   492   492 I SystemServer: Entered the Android system server!
01-01 00:00:20.043   492   492 I SystemServiceManager: Starting com.android.server.pm.Installer
01-01 00:00:20.180   492   492 I Installer: Waiting for installd to be ready.
01-01 00:00:20.180   492   492 I InstallerConnection: connecting...
01-01 00:00:20.181   224   224 I         : new connection
01-01 00:00:20.182   492   492 I SystemServiceManager: Starting com.android.server.am.ActivityManagerService$Lifecycle
01-01 00:00:20.241   492   492 I ActivityManager: Memory class: 128
01-01 00:00:20.245   492   507 I ServiceThread: Enabled StrictMode logging for ActivityManager looper.
01-01 00:00:20.249   492   508 I ServiceThread: Enabled StrictMode logging for android.ui looper.
01-01 00:00:20.305   492   492 D BatteryStatsImpl: Reading daily items from /data/system/batterystats-daily.xml
01-01 00:00:20.553   492   492 I IntentFirewall: Read new rules (A:0 B:0 S:0)
01-01 00:00:20.562   492   514 I ServiceThread: Enabled StrictMode logging for android.display looper.
01-01 00:00:20.569   492   492 D AppOps  : AppOpsService published
01-01 00:00:20.569   492   492 I SystemServiceManager: Starting com.android.server.power.PowerManagerService
01-01 00:00:20.572   492   516 I ServiceThread: Enabled StrictMode logging for PowerManagerService looper.
01-01 00:00:20.580   492   492 E SWITCHPROFILE: setprop: sys.interactive = active 
01-01 00:00:20.580   492   492 W libsuspend: Error writing 'on' to /sys/power/state: Invalid argument
01-01 00:00:20.580   492   492 I libsuspend: Selected wakeup count
01-01 00:00:20.580   492   517 I SWITCHPROFILE: Switchprofile thread received GOV_INTERACTIVE from Power HAL
01-01 00:00:20.581   492   517 E SWITCHPROFILE: setprop: sys.interactive = active 
01-01 00:00:20.581   492   517 E SWITCHPROFILE: Could not open cpu gov:/sys/devices/system/cpu/cpufreq/interactive/input_boost
01-01 00:00:20.588   492   492 I SystemServiceManager: Starting com.android.server.lights.LightsService
01-01 00:00:20.593   492   492 I lights  : found backlight under /sys/class/backlight/backlight_lvds
01-01 00:00:20.593   492   492 I lights  : max backlight file is /sys/class/backlight/backlight_lvds/max_brightness
01-01 00:00:20.593   492   492 I lights  : backlight brightness file is /sys/class/backlight/backlight_lvds/brightness
01-01 00:00:20.594   492   492 I SystemServiceManager: Starting com.android.server.display.DisplayManagerService
01-01 00:00:20.601   492   492 I SystemServiceManager: Starting phase 100
01-01 00:00:20.605   492   514 I DisplayManagerService: Display device added: DisplayDeviceInfo{"Built-in Screen": uniqueId="local:0", 1920 x 1080, modeId 1, defaultModeId 1, supportedModes [{id=1, width=1920, height=1080, fps=60.000004}], colorMode 0, supportedColorModes [0], HdrCapabilities android.view.Display$HdrCapabilities@a69d6308, density 160, 159.895 x 160.421 dpi, appVsyncOff 1000000, presDeadline 16666666, touch INTERNAL, rotation 0, type BUILT_IN, state UNKNOWN, FLAG_DEFAULT_DISPLAY, FLAG_ROTATES_WITH_CONTENT, FLAG_SECURE, FLAG_SUPPORTS_PROTECTED_BUFFERS}
01-01 00:00:20.606   217   217 D SurfaceFlinger: Set power mode=2, type=0 flinger=0xa6db2000
01-01 00:00:20.606   217   217 D SurfaceFlinger: Screen type=0 is already mode=2
01-01 00:00:20.607   492   492 I SystemServer: StartPackageManagerService
01-01 00:00:20.607   492   514 I DisplayManagerService: Display device changed state: "Built-in Screen", ON
01-01 00:00:20.631   492   492 W SystemConfig: No directory /system/etc/sysconfig, skipping
01-01 00:00:21.065   492   492 D SELinuxMMAC: Using policy file /system/etc/security/mac_permissions.xml
01-01 00:00:21.387   492   492 E art     : DexFile_getDexOptNeeded file '/system/framework/org.apache.http.legacy.jar' does not exist
01-01 00:00:21.388   492   492 W PackageManager: Library not found: /system/framework/org.apache.http.legacy.jar
01-01 00:00:21.400   492   492 D PackageManager: No files in app dir /vendor/overlay
01-01 00:00:21.412   492   492 W PackageManager: Failed to parse /system/framework/arm: Missing base APK in /system/framework/arm
01-01 00:00:21.925   492   492 W PackageParser: No actions in intent filter at /system/priv-app/Contacts/Contacts.apk Binary XML file line #409
01-01 00:00:22.147   492   492 W PackageManager: Permission android.permission.DOWNLOAD_WITHOUT_NOTIFICATION from package com.android.providers.downloads in an unknown group android.permission-group.NETWORK
01-01 00:00:22.487   492   492 W PackageManager: Permission com.android.launcher.permission.PRELOAD_WORKSPACE from package com.android.launcher in an unknown group android.permission-group.SYSTEM_TOOLS
01-01 00:00:22.488   492   492 W PackageManager: Permission com.android.launcher.permission.INSTALL_SHORTCUT from package com.android.launcher in an unknown group android.permission-group.SYSTEM_TOOLS
01-01 00:00:22.488   492   492 W PackageManager: Permission com.android.launcher.permission.UNINSTALL_SHORTCUT from package com.android.launcher in an unknown group android.permission-group.SYSTEM_TOOLS
01-01 00:00:22.488   492   492 W PackageManager: Permission com.android.launcher.permission.READ_SETTINGS from package com.android.launcher in an unknown group android.permission-group.SYSTEM_TOOLS
01-01 00:00:22.488   492   492 W PackageManager: Permission com.android.launcher.permission.WRITE_SETTINGS from package com.android.launcher in an unknown group android.permission-group.SYSTEM_TOOLS
01-01 00:00:23.526   492   492 W PackageParser: Ignoring duplicate uses-permissions/uses-permissions-sdk-m: android.permission.USE_CREDENTIALS in package: com.android.settings at: Binary XML file line #53
01-01 00:00:23.526   492   492 W PackageParser: Ignoring duplicate uses-permissions/uses-permissions-sdk-m: android.permission.READ_SYNC_SETTINGS in package: com.android.settings at: Binary XML file line #58
01-01 00:00:23.526   492   492 W PackageParser: Ignoring duplicate uses-permissions/uses-permissions-sdk-m: android.permission.WRITE_SYNC_SETTINGS in package: com.android.settings at: Binary XML file line #59
01-01 00:00:23.881   492   492 W PackageParser: Ignoring duplicate uses-permissions/uses-permissions-sdk-m: android.permission.INSTALL_GRANT_RUNTIME_PERMISSIONS in package: com.android.shell at: Binary XML file line #103
01-01 00:00:24.390   492   492 W PackageParser: Ignoring duplicate uses-permissions/uses-permissions-sdk-m: android.permission.CONFIGURE_WIFI_DISPLAY in package: com.android.systemui at: Binary XML file line #123
01-01 00:00:25.134   492   492 W PackageParser: Ignoring duplicate uses-permissions/uses-permissions-sdk-m: android.permission.READ_CONTACTS in package: com.android.bluetooth at: Binary XML file line #61
01-01 00:00:25.144   492   492 W PackageParser: No actions in intent filter at /system/app/Bluetooth/Bluetooth.apk Binary XML file line #223
01-01 00:00:25.334   492   492 W PackageParser: No actions in intent filter at /system/app/CMFileManager/CMFileManager.apk Binary XML file line #166
01-01 00:00:25.488   492   492 W PackageManager: Non-privileged app; cap priority to 0; package: com.android.calendar activity: com.android.calendar.GoogleCalendarUriIntentFilter origPrio: 50
01-01 00:00:25.651   492   502 I art     : Background sticky concurrent mark sweep GC freed 10618(662KB) AllocSpace objects, 0(0B) LOS objects, 18% free, 3MB/4MB, paused 1.955ms total 163.518ms
01-01 00:00:25.744   492   492 W PackageManager: Non-privileged app; cap priority to 0; package: com.android.cts.ctsshim activity: com.android.cts.ctsshim.InstallPriority origPrio: 100
01-01 00:00:25.744   492   492 W PackageManager: Non-privileged app; cap priority to 0; package: com.android.cts.ctsshim activity: com.android.cts.ctsshim.InstallPriority origPrio: 100
01-01 00:00:25.744   492   492 W PackageManager: Non-privileged app; cap priority to 0; package: com.android.cts.ctsshim activity: com.android.cts.ctsshim.InstallPriority origPrio: 100
01-01 00:00:25.745   492   492 W PackageManager: Non-privileged app; cap priority to 0; package: com.android.cts.ctsshim activity: com.android.cts.ctsshim.InstallPriority origPrio: 100
01-01 00:00:25.745   492   492 W PackageManager: Non-privileged app; cap priority to 0; package: com.android.cts.ctsshim activity: com.android.cts.ctsshim.InstallPriority origPrio: 100
01-01 00:00:26.273   492   492 W PackageParser: Ignoring duplicate uses-permissions/uses-permissions-sdk-m: android.permission.WRITE_CONTACTS in package: com.android.email at: Binary XML file line #40
01-01 00:00:26.606   492   492 W PackageParser: Unknown element under <application>: permission at /system/app/Gallery2/Gallery2.apk Binary XML file line #253
01-01 00:00:26.606   492   492 W PackageParser: Unknown element under <application>: permission at /system/app/Gallery2/Gallery2.apk Binary XML file line #256
01-01 00:00:27.460   492   492 D PackageManager: No files in app dir /vendor/app
01-01 00:00:27.460   492   492 D PackageManager: No files in app dir /oem/app
01-01 00:00:27.465   492   492 D PackageManager: No files in app dir /data/app
01-01 00:00:27.466   492   492 D PackageManager: No files in app dir /data/app-private
01-01 00:00:27.467   492   492 D PackageManager: No files in app dir /data/app-ephemeral
01-01 00:00:27.472   492   492 W PackageManager: Protected action; cap priority to 0; package: com.android.cts.priv.ctsshim activity: com.android.cts.priv.ctsshim.InstallPriority origPrio: 100
01-01 00:00:27.472   492   492 W PackageManager: Protected action; cap priority to 0; package: com.android.cts.priv.ctsshim activity: com.android.cts.priv.ctsshim.InstallPriority origPrio: 100
01-01 00:00:27.472   492   492 W PackageManager: Protected action; cap priority to 0; package: com.android.cts.priv.ctsshim activity: com.android.cts.priv.ctsshim.InstallPriority origPrio: 100
01-01 00:00:27.472   492   492 W PackageManager: Protected action; cap priority to 0; package: com.android.cts.priv.ctsshim activity: com.android.cts.priv.ctsshim.InstallPriority origPrio: 100
01-01 00:00:27.473   492   492 W PackageManager: Package com.android.gallery3d desires unavailable shared library com.google.android.media.effects; ignoring!
01-01 00:00:27.473   492   492 W PackageManager: Package com.android.gallery3d desires unavailable shared library com.google.android.media.effects; ignoring!
01-01 00:00:27.474   492   492 I PackageManager: Adjusting ABI for com.android.providers.media to armeabi-v7a (requirer=com.android.mtp, scannedPackage=null)
01-01 00:00:27.476   492   492 I PackageManager: Adjusting ABI for com.android.providers.downloads.ui to armeabi-v7a (requirer=com.android.mtp, scannedPackage=null)
01-01 00:00:27.477   492   492 I PackageManager: Adjusting ABI for com.android.providers.downloads to armeabi-v7a (requirer=com.android.mtp, scannedPackage=null)
01-01 00:00:27.479   492   492 I PackageManager: Adjusting ABI for com.android.settings to armeabi-v7a (requirer=android, scannedPackage=null)
01-01 00:00:27.480   492   492 I PackageManager: Adjusting ABI for com.android.wallpaperbackup to armeabi-v7a (requirer=android, scannedPackage=null)
01-01 00:00:27.481   492   492 I PackageManager: Adjusting ABI for com.android.keychain to armeabi-v7a (requirer=android, scannedPackage=null)
01-01 00:00:27.482   492   492 I PackageManager: Adjusting ABI for com.android.server.telecom to armeabi-v7a (requirer=android, scannedPackage=null)
01-01 00:00:27.483   492   492 I PackageManager: Adjusting ABI for com.freescale.wfdsink to armeabi-v7a (requirer=android, scannedPackage=null)
01-01 00:00:27.484   492   492 I PackageManager: Adjusting ABI for com.fsl.ethernet to armeabi-v7a (requirer=android, scannedPackage=null)
01-01 00:00:27.485   492   492 I PackageManager: Adjusting ABI for com.android.location.fused to armeabi-v7a (requirer=android, scannedPackage=null)
01-01 00:00:27.486   492   492 I PackageManager: Adjusting ABI for com.fsl.android.ota to armeabi-v7a (requirer=android, scannedPackage=null)
01-01 00:00:27.487   492   492 I PackageManager: Adjusting ABI for com.android.providers.settings to armeabi-v7a (requirer=android, scannedPackage=null)
01-01 00:00:27.488   492   492 I PackageManager: Adjusting ABI for com.android.inputdevices to armeabi-v7a (requirer=android, scannedPackage=null)
01-01 00:00:27.491   492   492 I PackageManager: Time to scan packages: 6.163 seconds
01-01 00:00:27.492   492   492 W PackageManager: Unknown permission com.google.android.googleapps.permission.GOOGLE_AUTH in package com.android.providers.calendar
01-01 00:00:27.492   492   492 W PackageManager: Unknown permission com.google.android.googleapps.permission.GOOGLE_AUTH.cl in package com.android.providers.calendar
01-01 00:00:27.493   492   492 W PackageManager: Not granting permission android.permission.GLOBAL_SEARCH to package com.android.quicksearchbox (protectionLevel=18 flags=0x3808be45)
01-01 00:00:27.493   492   492 W PackageManager: Not granting permission android.permission.BIND_WALLPAPER to package com.android.camera2 (protectionLevel=18 flags=0x3058bc45)
01-01 00:00:27.494   492   492 W PackageManager: Unknown permission com.google.android.googleapps.permission.GOOGLE_AUTH.mail in package com.android.calendar
01-01 00:00:27.494   492   492 W PackageManager: Not granting permission android.permission.WRITE_MEDIA_STORAGE to package com.android.gallery3d (protectionLevel=18 flags=0x3858bc45)
01-01 00:00:27.494   492   492 W PackageManager: Unknown permission com.google.android.permission.INSTALL_WEARABLE_PACKAGES in package com.android.packageinstaller
01-01 00:00:27.494   492   492 W PackageManager: Not granting permission android.permission.DELETE_PACKAGES to package com.svox.pico (protectionLevel=18 flags=0x3808be45)
01-01 00:00:27.495   492   492 W PackageManager: Unknown permission android.permission.ACCESS_SUPERUSER in package com.cyanogenmod.filemanager
01-01 00:00:27.495   492   492 W PackageManager: Unknown permission com.cyanogenmod.filemanager.permissions.READ_THEME in package com.cyanogenmod.filemanager
01-01 00:00:27.495   492   492 W PackageManager: Unknown permission android.permission.RUN_INSTRUMENTATION in package org.chromium.webview_shell
01-01 00:00:27.495   492   492 W PackageManager: Unknown permission com.google.android.googleapps.permission.GOOGLE_AUTH in package com.android.settings
01-01 00:00:27.496   492   492 W PackageManager: Unknown permission com.android.smspush.WAPPUSH_MANAGER_BIND in package com.android.phone
01-01 00:00:27.498   492   492 W PackageManager: Unknown permission android.permission.ACCESS_ALL_EXTERNAL_STORAGE in package com.freescale.wfdsink
01-01 00:00:27.498   492   492 W PackageManager: Unknown permission com.google.android.gallery3d.permission.GALLERY_PROVIDER in package com.android.bluetooth
01-01 00:00:27.498   492   492 V PackageManager: reconcileAppsData for null u0 0x3
01-01 00:00:27.510   224   224 I SELinux : SELinux: Loaded file_contexts contexts from /file_contexts.bin.
01-01 00:00:28.124   492   492 V PackageManager: reconcileAppsData finished 74 packages
01-01 00:00:29.361   492   492 E PackageManager: There should probably be a verifier, but, none were found
01-01 00:00:29.374   492   492 D PackageManager: Ephemeral resolver NOT found; no matching intent filters
01-01 00:00:29.376   492   492 I PackageManager: Ephemeral deactivated; missing resolver and installer
01-01 00:00:29.377   492   492 I art     : Starting a blocking GC Explicit
01-01 00:00:29.377   492   506 W art     : Long monitor contention with owner main (492) at int android.net.LocalSocketImpl.readba_native(byte[], int, int, java.io.FileDescriptor)(LocalSocketImpl.java:-2) waiters=0 in void com.android.server.pm.Settings$RuntimePermissionPersistence.writePermissionsSync(int) for 1.654s
01-01 00:00:29.440   492   492 I art     : Explicit concurrent mark sweep GC freed 20623(1200KB) AllocSpace objects, 3(60KB) LOS objects, 33% free, 3MB/4MB, paused 803us total 63.183ms
01-01 00:00:29.443   492   492 I SystemServer: StartOtaDexOptService
01-01 00:00:29.445   492   492 I SystemServer: StartUserManagerService
01-01 00:00:29.445   492   492 I SystemServiceManager: Starting com.android.server.pm.UserManagerService$LifeCycle
01-01 00:00:29.456   215   215 I lowmemorykiller: ActivityManager connected
01-01 00:00:29.458   492   492 D SensorService: nuSensorService starting...
01-01 00:00:29.458   492   492 E SensorService: couldn't load sensors module (No such file or directory)
01-01 00:00:30.077   492   492 I SystemServiceManager: Starting com.android.server.BatteryService
01-01 00:00:30.090   492   492 I SystemServiceManager: Starting com.android.server.usage.UsageStatsService
01-01 00:00:31.293   492   492 I SystemServiceManager: Starting com.android.server.webkit.WebViewUpdateService
01-01 00:00:31.313   492   492 I SystemServer: Reading configuration...
01-01 00:00:31.313   492   492 I SystemServer: StartSchedulingPolicyService
01-01 00:00:31.319   492   492 I SystemServiceManager: Starting com.android.server.telecom.TelecomLoaderService
01-01 00:00:31.322   492   492 I SystemServer: StartTelephonyRegistry
01-01 00:00:31.339   492   492 I SystemServer: StartEntropyMixer
01-01 00:00:31.354   492   492 I EntropyMixer: Added HW RNG output to entropy pool
01-01 00:00:31.354   492   492 I EntropyMixer: Writing entropy...
01-01 00:00:31.769   492   492 I SystemServer: Camera Service
01-01 00:00:31.770   492   492 I SystemServiceManager: Starting com.android.server.camera.CameraService
01-01 00:00:31.784   492   524 I ServiceThread: Enabled StrictMode logging for CameraService_proxy looper.
01-01 00:00:31.789   492   492 I SystemServer: StartAccountManagerService
01-01 00:00:31.790   492   492 I SystemServiceManager: Starting com.android.server.accounts.AccountManagerService$Lifecycle
01-01 00:00:31.817   492   492 I SystemServer: StartContentService
01-01 00:00:31.818   492   492 I SystemServiceManager: Starting com.android.server.content.ContentService$Lifecycle
01-01 00:00:31.822   492   492 I SystemServer: InstallSystemProviders
01-01 00:00:31.835   492   492 W System  : ClassLoader referenced unknown path: /system/priv-app/SettingsProvider/lib/arm
01-01 00:00:31.906   492   492 I SystemServer: StartVibratorService
01-01 00:00:31.910   492   492 E         : Vibrator device does not exist. Cannot start vibrator
01-01 00:00:31.910   492   492 W VibratorService: Tried to stop vibrating but there is no vibrator device.
01-01 00:00:31.913   492   492 I SystemServer: StartConsumerIrService
01-01 00:00:31.913   492   492 E ConsumerIrService: Can't open consumer IR HW Module, error: -2
01-01 00:00:31.914   492   492 I SystemServer: StartAlarmManagerService
01-01 00:00:31.914   492   492 I SystemServiceManager: Starting com.android.server.AlarmManagerService
01-01 00:00:31.925   492   492 I SystemServer: InitWatchdog
01-01 00:00:31.926   492   492 I SystemServer: StartInputManagerService
01-01 00:00:31.927   492   492 I InputManager: Initializing input manager, mUseDevInputEventForAudioJack=false
01-01 00:00:31.928   492   492 I SystemServer: StartWindowManagerService
01-01 00:00:31.953   492   514 I WindowManager: No existing display settings /data/system/display_settings.xml; starting empty
01-01 00:00:32.010   492   492 I SystemServer: StartVrManagerService
01-01 00:00:32.010   492   492 I SystemServiceManager: Starting com.android.server.vr.VrManagerService
01-01 00:00:32.012   492   492 W VrManagerService: init_native: Could not open VR hardware module, error No such file or directory (-2).
01-01 00:00:32.016   492   492 I InputManager: Starting input manager
01-01 00:00:32.017   492   528 E EventHub: could not get driver version for /dev/input/mice, Not a typewriter
01-01 00:00:32.020   492   492 I SystemServiceManager: Starting com.android.server.BluetoothService
01-01 00:00:32.026   492   492 D BluetoothManagerService: Loading stored name and address
01-01 00:00:32.027   492   492 D BluetoothManagerService: Stored bluetooth Name=Nexo,Address=22:22:F1:3D:C7:50
01-01 00:00:32.027   492   492 D BluetoothManagerService: Bluetooth persisted state: 0
01-01 00:00:32.027   492   492 I SystemServer: ConnectivityMetricsLoggerService
01-01 00:00:32.028   492   492 I SystemServiceManager: Starting com.android.server.connectivity.MetricsLoggerService
01-01 00:00:32.029   492   492 I SystemServer: IpConnectivityMetrics
01-01 00:00:32.029   492   492 I SystemServiceManager: Starting com.android.server.connectivity.IpConnectivityMetrics
01-01 00:00:32.030   492   492 I SystemServer: PinnerService
01-01 00:00:32.031   492   492 I SystemServiceManager: Starting com.android.server.PinnerService
01-01 00:00:32.033   492   492 I SystemServiceManager: Starting com.android.server.InputMethodManagerService$Lifecycle
01-01 00:00:32.067   492   528 I InputReader: Device added: id=-1, name='Virtual', sources=0x00000301
01-01 00:00:32.224   492   492 I SystemServer: StartAccessibilityManagerService
01-01 00:00:32.226   492   514 I imx6.gralloc: open gpu gralloc module!
01-01 00:00:32.245   492   492 I ActivityManager: Config changes=1df8 {1.0 ?mcc?mnc [en_US] ldltr sw1080dp w1920dp h1080dp 160dpi xlrg long land ?uimode ?night -touch -keyb/v/h -nav/h s.2}
01-01 00:00:32.255   492   514 I ActivityManager: Config changes=400 {1.0 ?mcc?mnc [en_US] ldltr sw1080dp w1920dp h1008dp 160dpi xlrg long land ?uimode ?night -touch -keyb/v/h -nav/h s.3}
01-01 00:00:32.270   492   506 I UsageStatsService: User[0] Rollover scheduled @ 1970-01-02 00:00:32(86432247)
01-01 00:00:32.279   492   528 I InputReader: Reconfiguring input devices.  changes=0x00000004
01-01 00:00:32.281   492   492 I SystemServiceManager: Starting com.android.server.MountService$Lifecycle
01-01 00:00:32.292   492   492 I SystemServiceManager: Starting com.android.server.UiModeManagerService
01-01 00:00:32.292   492   529 D MountService: Thinking about init, mSystemReady=false, mDaemonConnected=true
01-01 00:00:32.292   492   529 D MountService: Thinking about reset, mSystemReady=false, mDaemonConnected=true
01-01 00:00:32.294   492   529 D MountService: Thinking about init, mSystemReady=false, mDaemonConnected=true
01-01 00:00:32.294   492   529 D MountService: Thinking about reset, mSystemReady=false, mDaemonConnected=true
01-01 00:00:32.295   492   529 D CryptdConnector: SND -> {1 cryptfs getfield SystemLocale}
01-01 00:00:32.295   492   492 I ActivityManager: Config changes=200 {1.0 ?mcc?mnc [en_US] ldltr sw1080dp w1920dp h1008dp 160dpi xlrg long land -touch -keyb/v/h -nav/h s.4}
01-01 00:00:32.297   492   531 D CryptdConnector: RCV <- {200 1 -1}
01-01 00:00:32.299   492   529 W MountService: No primary storage mounted!
01-01 00:00:32.299   492   529 D VoldConnector: SND -> {1 asec list}
01-01 00:00:32.302   492   530 D VoldConnector: RCV <- {200 1 asec operation succeeded}
01-01 00:00:32.303   492   529 I PackageManager: No secure containers found
01-01 00:00:32.303   492   529 W PackageManager: Unknown permission com.google.android.googleapps.permission.GOOGLE_AUTH in package com.android.providers.calendar
01-01 00:00:32.303   492   529 W PackageManager: Unknown permission com.google.android.googleapps.permission.GOOGLE_AUTH.cl in package com.android.providers.calendar
01-01 00:00:32.304   492   529 W PackageManager: Not granting permission android.permission.GLOBAL_SEARCH to package com.android.quicksearchbox (protectionLevel=18 flags=0x3808be45)
01-01 00:00:32.305   492   529 W PackageManager: Not granting permission android.permission.BIND_WALLPAPER to package com.android.camera2 (protectionLevel=18 flags=0x3058bc45)
01-01 00:00:32.305   492   529 W PackageManager: Unknown permission com.google.android.googleapps.permission.GOOGLE_AUTH.mail in package com.android.calendar
01-01 00:00:32.306   492   529 W PackageManager: Not granting permission android.permission.WRITE_MEDIA_STORAGE to package com.android.gallery3d (protectionLevel=18 flags=0x3858bc45)
01-01 00:00:32.306   492   529 W PackageManager: Unknown permission com.google.android.permission.INSTALL_WEARABLE_PACKAGES in package com.android.packageinstaller
01-01 00:00:32.306   492   529 W PackageManager: Not granting permission android.permission.DELETE_PACKAGES to package com.svox.pico (protectionLevel=18 flags=0x3808be45)
01-01 00:00:32.306   492   529 W PackageManager: Unknown permission android.permission.ACCESS_SUPERUSER in package com.cyanogenmod.filemanager
01-01 00:00:32.306   492   529 W PackageManager: Unknown permission com.cyanogenmod.filemanager.permissions.READ_THEME in package com.cyanogenmod.filemanager
01-01 00:00:32.306   492   529 W PackageManager: Unknown permission android.permission.RUN_INSTRUMENTATION in package org.chromium.webview_shell
01-01 00:00:32.307   492   529 W PackageManager: Unknown permission com.google.android.googleapps.permission.GOOGLE_AUTH in package com.android.settings
01-01 00:00:32.307   492   529 W PackageManager: Unknown permission com.android.smspush.WAPPUSH_MANAGER_BIND in package com.android.phone
01-01 00:00:32.308   492   529 W PackageManager: Unknown permission android.permission.ACCESS_ALL_EXTERNAL_STORAGE in package com.freescale.wfdsink
01-01 00:00:32.309   492   529 W PackageManager: Unknown permission com.google.android.gallery3d.permission.GALLERY_PROVIDER in package com.android.bluetooth
01-01 00:00:33.882   492   492 W art     : Long monitor contention with owner MountService (529) at void com.android.server.pm.PackageManagerService.loadMediaPackages(android.util.ArrayMap, int[], boolean)(PackageManagerService.java:19303) waiters=0 in boolean com.android.server.pm.PackageManagerService.isProtectedBroadcast(java.lang.String) for 1.577s
01-01 00:00:33.883   492   529 W MountService: No primary storage defined yet; hacking together a stub
01-01 00:00:33.884   492   506 W art     : Long monitor contention with owner MountService (529) at void com.android.server.pm.PackageManagerService.loadMediaPackages(android.util.ArrayMap, int[], boolean)(PackageManagerService.java:19303) waiters=1 in void com.android.server.pm.Settings$RuntimePermissionPersistence.writePermissionsSync(int) for 1.334s
01-01 00:00:33.890   492   529 W MountService: No primary storage defined yet; hacking together a stub
01-01 00:00:33.892   492   529 W MountService: No primary storage mounted!
01-01 00:00:33.893   492   529 D VoldConnector: SND -> {2 asec list}
01-01 00:00:33.896   492   530 D VoldConnector: RCV <- {200 2 asec operation succeeded}
01-01 00:00:33.901   492   492 I SystemServer: StartLockSettingsService
01-01 00:00:33.902   492   492 I SystemServiceManager: Starting com.android.server.LockSettingsService$Lifecycle
01-01 00:00:33.923   492   492 I SystemServiceManager: Starting com.android.server.DeviceIdleController
01-01 00:00:33.934   492   492 I SystemServiceManager: Starting com.android.server.devicepolicy.DevicePolicyManagerService$Lifecycle
01-01 00:00:33.955   492   492 I SystemServer: StartStatusBarManagerService
01-01 00:00:33.957   492   502 I art     : Background sticky concurrent mark sweep GC freed 13643(787KB) AllocSpace objects, 5(100KB) LOS objects, 21% free, 3MB/4MB, paused 6.157ms total 33.374ms
01-01 00:00:33.958   492   492 I SystemServer: StartClipboardService
01-01 00:00:33.962   492   492 I SystemServer: StartNetworkManagementService
01-01 00:00:33.967   492   532 I NetworkManagement: onDaemonConnected()
01-01 00:00:33.970   492   492 I SystemServiceManager: Starting com.android.server.TextServicesManagerService$Lifecycle
01-01 00:00:33.981   492   492 I SystemServer: StartNetworkScoreService
01-01 00:00:33.984   492   492 I SystemServer: StartNetworkStatsService
01-01 00:00:33.992   492   492 I SystemServer: StartNetworkPolicyManagerService
01-01 00:00:33.999   492   492 I SystemServer: No Wi-Fi NAN Service (NAN support Not Present)
01-01 00:00:34.000   492   492 I SystemServiceManager: Starting com.android.server.wifi.p2p.WifiP2pService
01-01 00:00:34.035   492   492 I WifiP2pService: Registering wifip2p
01-01 00:00:34.037   492   492 I SystemServiceManager: Starting com.android.server.wifi.WifiService
01-01 00:00:34.068   492   492 D HS20    : Passpoint is disabled
01-01 00:00:34.090   492   538 E IpManager.wlan0: Failed to disable IPv6java.lang.IllegalStateException: command '1 interface ipv6 wlan0 disable' failed with '400 1 Failed to change IPv6 state (No such file or directory)'
01-01 00:00:34.091   231   484 D CommandListener: Clearing all IP addresses on wlan0
01-01 00:00:34.280   537   537 I WifiStateMachin: type=1400 audit(0.0:13): avc: denied { sys_module } for capability=16 scontext=u:r:system_server:s0 tcontext=u:r:system_server:s0 tclass=capability permissive=1
01-01 00:00:34.291   492   537 D WifiHW  : Unable to unload driver module "wl12xx": No such file or directory
01-01 00:00:34.292   492   492 E WifiLogger: no ring buffers found
01-01 00:00:34.292   492   492 E WifiLogger: Failed to start packet fate monitoring
01-01 00:00:34.293   492   537 D WifiApConfigStore: 2G band allowed channels are:1,6,11
01-01 00:00:34.311   492   492 D WifiController: isAirplaneModeOn = false, isWifiEnabled = false, isScanningAvailable = false
01-01 00:00:34.319   492   492 I WifiService: Registering wifi
01-01 00:00:34.321   492   492 I SystemServiceManager: Starting com.android.server.wifi.scanner.WifiScanningService
01-01 00:00:34.321   492   492 I WifiScanningService: Creating wifiscanner
01-01 00:00:34.324   492   492 I WifiScanningService: Publishing wifiscanner
01-01 00:00:34.325   492   492 I SystemServiceManager: Starting com.android.server.wifi.RttService
01-01 00:00:34.325   492   492 I RttService: Creating rttmanager
01-01 00:00:34.326   492   492 I RttService: Starting rttmanager
01-01 00:00:34.327   492   492 I SystemServiceManager: Starting com.android.server.ethernet.EthernetService
01-01 00:00:34.329   492   492 I EthernetServiceImpl: Creating EthernetConfigStore
01-01 00:00:34.331   492   492 E IpConfigStore: Error parsing configuration: java.io.FileNotFoundException: /data/misc/ethernet/ipconfig.txt (No such file or directory)
01-01 00:00:34.331   492   492 W EthernetConfigStore: No Ethernet configuration found. Using default.
01-01 00:00:34.331   492   492 I EthernetServiceImpl: Read stored IP configuration: IP assignment: DHCP
01-01 00:00:34.331   492   492 I EthernetServiceImpl: Proxy settings: NONE
01-01 00:00:34.331   492   492 I EthernetService: Registering service ethernet
01-01 00:00:34.332   492   492 I SystemServer: StartConnectivityService
01-01 00:00:34.344   492   492 D ConnectivityService: ConnectivityService starting up
01-01 00:00:34.349   492   492 D ConnectivityService: wifiOnly=false
01-01 00:00:34.349   492   492 E ConnectivityService: Ignoring protectedNetwork 10
01-01 00:00:34.349   492   492 E ConnectivityService: Ignoring protectedNetwork 11
01-01 00:00:34.349   492   492 E ConnectivityService: Ignoring protectedNetwork 12
01-01 00:00:34.349   492   492 E ConnectivityService: Ignoring protectedNetwork 14
01-01 00:00:34.349   492   492 E ConnectivityService: Ignoring protectedNetwork 15
01-01 00:00:34.369   492   492 I SystemServer: StartNsdService
01-01 00:00:34.374   492   492 I SystemServer: StartUpdateLockService
01-01 00:00:34.377   492   492 I SystemServiceManager: Starting com.android.server.RecoverySystemService
01-01 00:00:34.380   492   492 I SystemServiceManager: Starting com.android.server.notification.NotificationManagerService
01-01 00:00:34.411   492   492 D ConditionProviders.SCP: new ScheduleConditionProvider()
01-01 00:00:34.429   492   492 D ZenLog  : config: readXml,ZenModeConfig[user=0,allowCalls=true,allowRepeatCallers=false,allowMessages=false,allowCallsFrom=contacts,allowMessagesFrom=contacts,allowReminders=true,allowEvents=true,allowWhenScreenOff=true,allowWhenScreenOn=true,automaticRules={de0f043588834633abd67e26608574de=ZenRule[enabled=false,snoozing=false,name=Weekend,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false,condition=Condition[id=condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.ScheduleConditionProvider},id=de0f043588834633abd67e26608574de,creationTime=758114,enabler=null], ac3d3a14f4ca4fe7b5ac110c6ad82181=ZenRule[enabled=false,snoozing=false,name=Weeknight,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,condition=Condition[id=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.ScheduleConditionProvider},id=ac3d3a14f4ca4fe7b5ac110c6ad82181,creationTime=758114,enabler=null], c4694ac7e3274d32a5cec9c269cb73f9=ZenRule[enabled=false,snoozing=false,name=Event,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/event?userId=-10000&calendar=&reply=1,condition=Condition[id=condition://android/event?userId=-10000&calendar=&reply=1,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.EventConditionProvider},id=c4694ac7e3274d32a5cec9c269cb73f9,creationTime=758120,enabler=null]},manualRule=null],Diff[automaticRule[de0f043588834633abd67e26608574de]:insert,automaticRule[ac3d3a14f4ca4fe7b5ac110c6ad82181]:insert,automaticRule[c4f1f72d40e341be8f25e67f99df1288]:delete,automaticRule[da7d2801ce5349b9867a327b9c5d9d3b]:delete,automaticRule[c4694ac7e3274d32a5cec9c269cb73f9]:insert,automaticRule[b8eb1a960733426ab30c8f3dda1dc96c]:delete]
01-01 00:00:34.444   492   492 D ZenLog  : set_zen_mode: off,init
01-01 00:00:34.452   492   492 I SystemServiceManager: Starting com.android.server.storage.DeviceStorageMonitorService
01-01 00:00:34.457   492   492 I SystemServer: StartLocationManagerService
01-01 00:00:34.462   492   492 I SystemServer: StartCountryDetectorService
01-01 00:00:34.464   492   492 I SystemServer: StartSearchManagerService
01-01 00:00:34.464   492   492 I SystemServiceManager: Starting com.android.server.search.SearchManagerService$Lifecycle
01-01 00:00:34.468   492   492 I SystemServiceManager: Starting com.android.server.DropBoxManagerService
01-01 00:00:34.471   492   492 I SystemServer: StartWallpaperManagerService
01-01 00:00:34.472   492   492 I SystemServiceManager: Starting com.android.server.wallpaper.WallpaperManagerService$Lifecycle
01-01 00:00:34.476   492   492 E BitmapFactory: Unable to decode stream: java.io.FileNotFoundException: /data/system/users/0/wallpaper_orig (No such file or directory)
01-01 00:00:34.477   492   492 E WallpaperManagerService: Invalid wallpaper data
01-01 00:00:34.477   492   492 E WallpaperManagerService: Unable to apply new wallpaper
01-01 00:00:34.488   492   492 I SystemServer: StartAudioService
01-01 00:00:34.488   492   492 I SystemServiceManager: Starting com.android.server.audio.AudioService$Lifecycle
01-01 00:00:34.499   221   249 D PermissionCache: checking android.permission.MODIFY_AUDIO_SETTINGS for uid=1000 => granted (1056 us)
01-01 00:00:34.501   492   492 W TelecomManager: Telecom Service not found.
01-01 00:00:34.554   492   492 I SystemServiceManager: Starting com.android.server.DockObserver
01-01 00:00:34.556   492   492 W DockObserver: This kernel does not have dock station support
01-01 00:00:34.560   492   492 I SystemServer: StartWiredAccessoryManager
01-01 00:00:34.562   492   492 W WiredAccessoryManager: This kernel does not have wired headset support
01-01 00:00:34.562   492   492 W WiredAccessoryManager: This kernel does not have usb audio support
01-01 00:00:34.562   492   492 W WiredAccessoryManager: This kernel does not have HDMI audio support
01-01 00:00:34.563   492   492 I SystemServiceManager: Starting com.android.server.usb.UsbService$Lifecycle
01-01 00:00:34.567   492   492 E AlsaCardRecord: Failed to parse line 0 of /proc/asound/cards: ---
01-01 00:00:34.569   492   492 E UsbDeviceManager: failed to write to /sys/class/android_usb/android0/f_rndis/ethaddr
01-01 00:00:34.940   492   492 I SystemServer: StartSerialService
01-01 00:00:34.944   492   492 E HardwarePropertiesManagerService-JNI: Couldn't load thermal module (No such file or directory)
01-01 00:00:34.947   492   492 I SystemServiceManager: Starting com.android.server.twilight.TwilightService
01-01 00:00:34.951   492   492 I SystemServiceManager: Starting com.android.server.job.JobSchedulerService
01-01 00:00:34.974   492   492 I SystemServiceManager: Starting com.android.server.soundtrigger.SoundTriggerService
01-01 00:00:34.982   492   492 I SystemServiceManager: Starting com.android.server.backup.BackupManagerService$Lifecycle
01-01 00:00:34.987   492   492 I SystemServiceManager: Starting com.android.server.appwidget.AppWidgetService
01-01 00:00:35.001   492   492 I SystemServiceManager: Starting com.android.server.voiceinteraction.VoiceInteractionManagerService
01-01 00:00:35.005   492   492 I SystemServer: Gesture Launcher Service
01-01 00:00:35.005   492   492 I SystemServiceManager: Starting com.android.server.GestureLauncherService
01-01 00:00:35.006   492   492 I SystemServiceManager: Starting com.android.server.SensorNotificationService
01-01 00:00:35.006   492   492 I SystemServiceManager: Starting com.android.server.ContextHubSystemService
01-01 00:00:35.008   492   492 E ContextHubService: ** Could not load context_hub module : err No such file or directory
01-01 00:00:35.008   492   492 W ContextHubService: No Context Hub Module present
01-01 00:00:35.008   492   492 I SystemServer: StartDiskStatsService
01-01 00:00:35.010   492   492 I SystemServer: StartSamplingProfilerService
01-01 00:00:35.041   492   492 I SystemServer: StartNetworkTimeUpdateService
01-01 00:00:35.044   492   492 I SystemServer: StartCommonTimeManagementService
01-01 00:00:35.048   492   492 I SystemServer: CertBlacklister
01-01 00:00:35.053   492   492 I SystemServiceManager: Starting com.android.server.emergency.EmergencyAffordanceService
01-01 00:00:35.055   492   492 I SystemServiceManager: Starting com.android.server.dreams.DreamManagerService
01-01 00:00:35.058   492   492 I SystemServer: StartAssetAtlasService
01-01 00:00:35.065   492   492 I SystemServiceManager: Starting com.android.server.print.PrintManagerService
01-01 00:00:35.067   492   555 D AssetAtlas: Loaded configuration: SliceMinArea (576x576) flags=0x2 count=91
01-01 00:00:35.072   492   492 I SystemServiceManager: Starting com.android.server.restrictions.RestrictionsManagerService
01-01 00:00:35.076   492   492 I SystemServiceManager: Starting com.android.server.media.MediaSessionService
01-01 00:00:35.081   492   492 I SystemServer: StartMediaRouterService
01-01 00:00:35.084   492   492 I SystemServiceManager: Starting com.android.server.trust.TrustManagerService
01-01 00:00:35.087   492   492 I SystemServer: StartBackgroundDexOptService
01-01 00:00:35.090   492   492 I SystemServiceManager: Starting com.android.server.pm.ShortcutService$Lifecycle
01-01 00:00:35.099   492   492 I SystemServiceManager: Starting com.android.server.pm.LauncherAppsService
01-01 00:00:35.102   492   492 I SystemServiceManager: Starting com.android.server.media.projection.MediaProjectionManagerService
01-01 00:00:35.106   492   492 V MediaRouter: Adding route: RouteInfo{ name=Tablet, description=null, status=null, category=RouteCategory{ name=null types=ROUTE_TYPE_LIVE_AUDIO ROUTE_TYPE_LIVE_VIDEO  groupable=false }, supportedTypes=ROUTE_TYPE_LIVE_AUDIO ROUTE_TYPE_LIVE_VIDEO , presentationDisplay=null }
01-01 00:00:35.110   492   492 V MediaRouter: Updating audio routes: AudioRoutesInfo{ type=SPEAKER }
01-01 00:00:35.112   492   492 V MediaRouter: Selecting route: RouteInfo{ name=Tablet, description=null, status=null, category=RouteCategory{ name=null types=ROUTE_TYPE_LIVE_AUDIO ROUTE_TYPE_LIVE_VIDEO  groupable=false }, supportedTypes=ROUTE_TYPE_LIVE_AUDIO ROUTE_TYPE_LIVE_VIDEO , presentationDisplay=null }
01-01 00:00:35.117   492   492 I WindowManager: SAFE MODE not enabled
01-01 00:00:35.117   492   492 I SystemServiceManager: Starting com.android.server.MmsServiceBroker
01-01 00:00:35.123   492   492 W VibratorService: Tried to stop vibrating but there is no vibrator device.
01-01 00:00:35.128   492   555 D AssetAtlas: Rendered atlas in 54.47ms (11.54+42.93ms)
01-01 00:00:35.170   492   492 E LockSettingsStorage: Cannot read file java.io.FileNotFoundException: /data/system/gatekeeper.password.key: open failed: ENOENT (No such file or directory)
01-01 00:00:35.171   492   492 E LockSettingsStorage: Cannot read file java.io.FileNotFoundException: /data/system/password.key: open failed: ENOENT (No such file or directory)
01-01 00:00:35.172   492   492 E LockSettingsStorage: Cannot read file java.io.FileNotFoundException: /data/system/gatekeeper.pattern.key: open failed: ENOENT (No such file or directory)
01-01 00:00:35.173   492   492 E LockSettingsStorage: Cannot read file java.io.FileNotFoundException: /data/system/gatekeeper.gesture.key: open failed: ENOENT (No such file or directory)
01-01 00:00:35.174   492   492 E LockSettingsStorage: Cannot read file java.io.FileNotFoundException: /data/system/gesture.key: open failed: ENOENT (No such file or directory)
01-01 00:00:35.174   492   492 I SystemServiceManager: Starting phase 480
01-01 00:00:35.182   492   492 I DevicePolicyManagerService: Set ro.device_owner property to false
01-01 00:00:35.186   492   492 I SystemServiceManager: Starting phase 500
01-01 00:00:35.193   492   492 D ConnectivityMetricsLoggerService: onBootPhase: PHASE_SYSTEM_SERVICES_READY
01-01 00:00:35.207   492   492 I WifiService: WifiService starting up with Wi-Fi disabled
01-01 00:00:35.211   492   492 I WifiScanningService: Starting wifiscanner
01-01 00:00:35.218   492   492 I RttService: Registering rttmanager
01-01 00:00:35.220   492   492 I EthernetServiceImpl: Starting Ethernet service
01-01 00:00:35.223   492   492 D Ethernet: Registering NetworkFactory
01-01 00:00:35.224   492   545 D ConnectivityService: Got NetworkFactory Messenger for Ethernet
01-01 00:00:35.224   492   557 D Ethernet: got request NetworkRequest [ REQUEST id=1, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VPN] ] with score 0
01-01 00:00:35.228   492   492 D EthernetNetworkFactory: Started tracking interface eth0
01-01 00:00:35.232   231   484 D CommandListener: Setting iface cfg
01-01 00:00:35.233   231   484 D CommandListener: Trying to bring up eth0
01-01 00:00:35.342   492   492 D ZenLog  : config: cleanUpZenRules,ZenModeConfig[user=0,allowCalls=true,allowRepeatCallers=false,allowMessages=false,allowCallsFrom=contacts,allowMessagesFrom=contacts,allowReminders=true,allowEvents=true,allowWhenScreenOff=true,allowWhenScreenOn=true,automaticRules={de0f043588834633abd67e26608574de=ZenRule[enabled=false,snoozing=false,name=Weekend,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false,condition=Condition[id=condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.ScheduleConditionProvider},id=de0f043588834633abd67e26608574de,creationTime=758114,enabler=null], ac3d3a14f4ca4fe7b5ac110c6ad82181=ZenRule[enabled=false,snoozing=false,name=Weeknight,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,condition=Condition[id=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.ScheduleConditionProvider},id=ac3d3a14f4ca4fe7b5ac110c6ad82181,creationTime=758114,enabler=null], c4694ac7e3274d32a5cec9c269cb73f9=ZenRule[enabled=false,snoozing=false,name=Event,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/event?userId=-10000&calendar=&reply=1,condition=Condition[id=condition://android/event?userId=-10000&calendar=&reply=1,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.EventConditionProvider},id=c4694ac7e3274d32a5cec9c269cb73f9,creationTime=758120,enabler=null]},manualRule=null],Diff[]
01-01 00:00:35.342   492   492 D ZenLog  : set_zen_mode: off,onSystemReady
01-01 00:00:35.346   221   249 D PermissionCache: checking android.permission.CAPTURE_AUDIO_HOTWORD for uid=1000 => granted (333 us)
01-01 00:00:35.347   492   492 W SoundTriggerHelper: listModules status=0, # of modules=0
01-01 00:00:35.347   492   492 D ContextHubSystemService: onBootPhase: PHASE_SYSTEM_SERVICES_READY
01-01 00:00:35.384   492   516 W KeyguardServiceDelegate: onScreenTurningOn(): no keyguard service!
01-01 00:00:35.387   492   492 V UserManagerService: Found /data/user_de/0 with serial number 0
01-01 00:00:35.387   492   492 V UserManagerService: Found /data/user/0 with serial number 0
01-01 00:00:35.387   492   492 V UserManagerService: Found /data/system_de/0 with serial number 0
01-01 00:00:35.388   492   492 V UserManagerService: Found /data/system_ce/0 with serial number 0
01-01 00:00:35.390   492   492 I ActivityManager: System now ready
01-01 00:00:35.403   492   492 I SystemServer: Making services ready
01-01 00:00:35.403   492   492 I SystemServiceManager: Starting phase 550
01-01 00:00:35.491   492   492 D BluetoothManagerService: Bluetooth boot completed
01-01 00:00:35.492   492   492 E InputMethodManagerService: Ignoring updateSystemUiLocked due to an invalid token. uid:1000 token:null
01-01 00:00:35.603   492   492 I Zygote  : Process: zygote socket opened, supported ABIS: armeabi-v7a,armeabi
01-01 00:00:35.620   492   492 I ActivityManager: Start proc 560:com.android.inputmethod.latin/u0a43 for service com.android.inputmethod.latin/.LatinIME
01-01 00:00:35.621   492   492 V InputMethodManagerService: Adding window token: android.os.Binder@67bcd37
01-01 00:00:35.621   492   529 D MountService: Thinking about init, mSystemReady=true, mDaemonConnected=true
01-01 00:00:35.621   492   529 D MountService: Setting up emulation state, initlocked=false
01-01 00:00:35.621   492   529 D CryptdConnector: SND -> {2 cryptfs unlock_user_key 0 0 ! !}
01-01 00:00:35.623   202   209 D vold    : e4crypt_unlock_user_key 0 serial=0 token_present=0
01-01 00:00:35.625   492   531 D CryptdConnector: RCV <- {200 2 Command succeeded}
01-01 00:00:35.627   492   492 E BitmapFactory: Unable to decode stream: java.io.FileNotFoundException: /data/system/users/0/wallpaper_orig (No such file or directory)
01-01 00:00:35.627   492   492 E WallpaperManagerService: Invalid wallpaper data
01-01 00:00:35.627   492   492 E WallpaperManagerService: Unable to apply new wallpaper
01-01 00:00:35.627   492   529 D MountService: Thinking about reset, mSystemReady=true, mDaemonConnected=true
01-01 00:00:35.629   492   507 I ActivityManager: Force stopping com.android.providers.media appid=10007 user=-1: vold reset
01-01 00:00:35.630   492   529 D VoldConnector: SND -> {3 volume reset}
01-01 00:00:35.632   492   530 D VoldConnector: RCV <- {651 emulated 7}
01-01 00:00:35.633   492   530 D VoldConnector: RCV <- {659 emulated}
01-01 00:00:35.633   492   530 D VoldConnector: RCV <- {650 emulated 2 "" ""}
01-01 00:00:35.634   492   530 D VoldConnector: RCV <- {654 emulated emulated}
01-01 00:00:35.635   492   530 D VoldConnector: RCV <- {651 emulated 0}
01-01 00:00:35.639   492   512 V MountService: Found primary storage at VolumeInfo{emulated}:
01-01 00:00:35.639   492   512 V MountService:     type=EMULATED diskId=null partGuid=null mountFlags=0 mountUserId=-1 
01-01 00:00:35.639   492   512 V MountService:     state=UNMOUNTED 
01-01 00:00:35.639   492   512 V MountService:     fsType=null fsUuid=null fsLabel=null 
01-01 00:00:35.639   492   512 V MountService:     path=null internalPath=null 
01-01 00:00:35.641   492   530 D VoldConnector: RCV <- {200 3 Command succeeded}
01-01 00:00:35.644   492   529 D VoldConnector: SND -> {4 volume user_added 0 0}
01-01 00:00:35.646   492   530 D VoldConnector: RCV <- {200 4 Command succeeded}
01-01 00:00:35.658   492   492 I ActivityManager: Start proc 574:com.android.systemui/u0a21 for service com.android.systemui/.ImageWallpaper
01-01 00:00:35.660   492   529 D VoldConnector: SND -> {5 volume mount emulated 3 -1}
01-01 00:00:35.664   202   208 V vold    : Waiting for FUSE to spin up...
01-01 00:00:35.664   492   530 D VoldConnector: RCV <- {651 emulated 1}
01-01 00:00:35.666   492   530 D VoldConnector: RCV <- {656 emulated /data/media}
01-01 00:00:35.666   492   530 D VoldConnector: RCV <- {655 emulated /storage/emulated}
01-01 00:00:35.686   492   513 D BluetoothManagerService: Message: 20
01-01 00:00:35.686   492   513 D BluetoothManagerService: Added callback: android.bluetooth.BluetoothAdapter$1@7f6acd4:true
01-01 00:00:35.687   492   552 D BluetoothManagerService: Trying to bind to profile: 1, while Bluetooth was disabled
01-01 00:00:35.688   492   513 D BluetoothManagerService: Message: 30
01-01 00:00:35.690   492   513 D BluetoothManagerService: Message: 30
01-01 00:00:35.695   221   249 I AudioFlinger: systemReady
01-01 00:00:35.696   492   492 I SystemServer: WebViewFactory preparation
01-01 00:00:35.713   492   492 D WebViewFactory: Setting new address space to 104857600
01-01 00:00:35.715   202   208 V vold    : Waiting for FUSE to spin up...
01-01 00:00:35.721   580   580 W sdcard  : Device explicitly disabled sdcardfs
01-01 00:00:35.765   492   530 D VoldConnector: RCV <- {651 emulated 2}
01-01 00:00:35.766   492   530 D VoldConnector: RCV <- {200 5 Command succeeded}
01-01 00:00:35.805   492   492 I ActivityManager: Start proc 598:WebViewLoader-armeabi-v7a/1037 [android.webkit.WebViewFactory$RelroFileCreator] for 
01-01 00:00:35.810   492   492 D NetworkManagement: enabling bandwidth control
01-01 00:00:35.817   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:35.834   598   598 V WebViewFactory: RelroFileCreator (64bit = false),  32-bit lib: /system/app/webview/webview.apk!/lib/armeabi-v7a/libwebviewchromium.so, 64-bit lib: 
01-01 00:00:35.873   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.873   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.streaming.sw-based' already exists, ignoring this one.
01-01 00:00:35.874   230   230 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.888   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.888   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.888   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.888   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.888   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.888   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.888   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.888   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.889   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.889   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.889   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.889   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.889   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.streaming.sw-based' already exists, ignoring this one.
01-01 00:00:35.889   226   226 E OMXMaster: A component of name 'OMX.Freescale.std.parser.fsl.sw-based' already exists, ignoring this one.
01-01 00:00:35.889   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:35.893   574   574 W System  : ClassLoader referenced unknown path: /system/priv-app/SystemUI/lib/arm
01-01 00:00:35.929   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:35.930   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:35.930   226   226 I OMXMaster: makeComponentInstance(OMX.google.gsm.decoder) in mediacodec process
01-01 00:00:36.087   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:36.088   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:36.088   226   226 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_encoder.mpeg4.hw-based) in mediacodec process
01-01 00:00:36.097   574   574 V SystemUIService: Starting SystemUI services for user 0.
01-01 00:00:36.126   492   492 W NetworkManagement: setDataSaverMode(): already false
01-01 00:00:36.189   574   574 V MediaRouter: Adding route: RouteInfo{ name=Tablet, description=null, status=null, category=RouteCategory{ name=null types=ROUTE_TYPE_LIVE_AUDIO ROUTE_TYPE_LIVE_VIDEO  groupable=false }, supportedTypes=ROUTE_TYPE_LIVE_AUDIO ROUTE_TYPE_LIVE_VIDEO , presentationDisplay=null }
01-01 00:00:36.195   574   574 V MediaRouter: Updating audio routes: AudioRoutesInfo{ type=SPEAKER }
01-01 00:00:36.214   574   574 V MediaRouter: Selecting route: RouteInfo{ name=Tablet, description=null, status=null, category=RouteCategory{ name=null types=ROUTE_TYPE_LIVE_AUDIO ROUTE_TYPE_LIVE_VIDEO  groupable=false }, supportedTypes=ROUTE_TYPE_LIVE_AUDIO ROUTE_TYPE_LIVE_VIDEO , presentationDisplay=null }
01-01 00:00:36.269   574   574 V FingerprintManager: FingerprintManagerService was null
01-01 00:00:36.273   574   574 W FingerprintManager: isFingerprintHardwareDetected(): Service not connected!
01-01 00:00:36.273   574   574 W FingerprintManager: addLockoutResetCallback(): Service not connected!
01-01 00:00:36.343   560   560 I LatinIME: Hardware accelerated drawing: true
01-01 00:00:36.389   492   508 W WindowManager: Keyguard drawn timeout. Setting mKeyguardDrawComplete
01-01 00:00:36.402   226   226 I vpu-lib : Product Info: i.MX6Q/D/S
01-01 00:00:36.402   492   502 I art     : Background partial concurrent mark sweep GC freed 20319(972KB) AllocSpace objects, 3(60KB) LOS objects, 33% free, 4MB/6MB, paused 4.491ms total 112.994ms
01-01 00:00:36.418   230   230 W ACodec  : do not know color format 0x7f000789 = 2130708361
01-01 00:00:36.419   226   263 I OMXPlayer: LEVEL: 1 FUNCTION: GetConfig LINE: 1828
01-01 00:00:36.419   226   263 I OMXPlayer: GetConfig: failure: unsupported index: 0x6F60000A 
01-01 00:00:36.419   226   263 E OMXNodeInstance: getConfig(e20002:Freescale.std._encoder.mpeg4.hw-based, ConfigAndroidIntraRefresh(0x6f60000a)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:36.419   226   263 I OMXPlayer: LEVEL: 1 FUNCTION: DeInitFilterComponent LINE: 2003
01-01 00:00:36.419   226   263 I OMXPlayer: DeInitFilterComponent: vpu close failure: ret=0x3 
01-01 00:00:36.424   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:36.424   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:36.425   226   640 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_encoder.h263.hw-based) in mediacodec process
01-01 00:00:36.574   226   640 I vpu-lib : Product Info: i.MX6Q/D/S
01-01 00:00:36.587   230   230 W ACodec  : do not know color format 0x7f000789 = 2130708361
01-01 00:00:36.588   226   226 I OMXPlayer: LEVEL: 1 FUNCTION: GetConfig LINE: 1828
01-01 00:00:36.588   226   226 I OMXPlayer: GetConfig: failure: unsupported index: 0x6F60000A 
01-01 00:00:36.588   226   226 E OMXNodeInstance: getConfig(e20003:Freescale.std._encoder.h263.hw-based, ConfigAndroidIntraRefresh(0x6f60000a)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:36.589   226   641 I OMXPlayer: LEVEL: 1 FUNCTION: DeInitFilterComponent LINE: 2003
01-01 00:00:36.589   226   641 I OMXPlayer: DeInitFilterComponent: vpu close failure: ret=0x3 
01-01 00:00:36.593   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:36.593   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:36.593   226   226 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_encoder.avc.hw-based) in mediacodec process
01-01 00:00:36.711   574   574 I vol.Events: writeEvent collection_started
01-01 00:00:36.727   574   648 I vol.Events: writeEvent external_ringer_mode_changed normal
01-01 00:00:36.729   574   648 I vol.Events: writeEvent internal_ringer_mode_changed normal
01-01 00:00:36.743   226   226 I vpu-lib : Product Info: i.MX6Q/D/S
01-01 00:00:36.748   230   230 W ACodec  : do not know color format 0x7f000789 = 2130708361
01-01 00:00:36.748   226   640 I OMXPlayer: LEVEL: 1 FUNCTION: GetConfig LINE: 1828
01-01 00:00:36.748   226   640 I OMXPlayer: GetConfig: failure: unsupported index: 0x6F60000A 
01-01 00:00:36.748   226   640 E OMXNodeInstance: getConfig(e20004:Freescale.std._encoder.avc.hw-based, ConfigAndroidIntraRefresh(0x6f60000a)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:36.749   226   641 I OMXPlayer: LEVEL: 1 FUNCTION: DeInitFilterComponent LINE: 2003
01-01 00:00:36.749   226   641 I OMXPlayer: DeInitFilterComponent: vpu close failure: ret=0x3 
01-01 00:00:36.752   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:36.753   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:36.753   226   226 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.avc.v3.hw-based) in mediacodec process
01-01 00:00:37.056   230   230 W ACodec  : [OMX.Freescale.std.video_decoder.avc.v3.hw-based] stopping checking profiles after 32: 8/1
01-01 00:00:37.057   226   641 E OMXNodeInstance: getExtensionIndex(e20005:Freescale.std._decoder.avc.v3.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:37.057   226   263 W OMXNodeInstance: [e20005:Freescale.std._decoder.avc.v3.hw-based] component does not support metadata mode; using fallback
01-01 00:00:37.062   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:37.063   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:37.063   226   263 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.mpeg4.hw-based) in mediacodec process
01-01 00:00:37.099   598   598 I art     : System.exit called, status: 0
01-01 00:00:37.099   598   598 I AndroidRuntime: VM exiting with result code 0, cleanup skipped.
01-01 00:00:37.104   492   492 D NetworkPolicy: setRestrictBackgroundUL(): false
01-01 00:00:37.105   492   492 W NetworkManagement: setDataSaverMode(): already false
01-01 00:00:37.240   226   641 E OMXNodeInstance: getExtensionIndex(e20006:Freescale.std._decoder.mpeg4.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:37.240   226   263 W OMXNodeInstance: [e20006:Freescale.std._decoder.mpeg4.hw-based] component does not support metadata mode; using fallback
01-01 00:00:37.245   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:37.245   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:37.246   226   263 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.h263.hw-based) in mediacodec process
01-01 00:00:37.307   560   560 W InputAttributes: No editor info for this field. Bug?
01-01 00:00:37.317   492   492 I SystemServiceManager: Starting phase 600
01-01 00:00:37.348   574   648 I vol.Events: writeEvent level_changed STREAM_ALARM 6
01-01 00:00:37.352   574   648 I vol.Events: writeEvent level_changed STREAM_BLUETOOTH_SCO 7
01-01 00:00:37.358   574   648 I vol.Events: writeEvent level_changed STREAM_MUSIC 11
01-01 00:00:37.359   492   492 D SensorNotificationService: Cannot obtain dynamic meta sensor, not supported.
01-01 00:00:37.375   574   648 I vol.Events: writeEvent level_changed STREAM_RING 5
01-01 00:00:37.378   574   648 I vol.Events: writeEvent level_changed STREAM_SYSTEM 5
01-01 00:00:37.390   492   492 W LocationManagerService: no network location provider found
01-01 00:00:37.391   574   648 I vol.Events: writeEvent level_changed STREAM_VOICE_CALL 4
01-01 00:00:37.398   492   492 E LocationManagerService: no geocoder provider found
01-01 00:00:37.399   492   492 E FlpHardwareProvider: Error hw_get_module 'flp': -2
01-01 00:00:37.399   492   492 D LocationManagerService: FLP HAL not supported
01-01 00:00:37.403   492   492 D LocationManagerService: Unable to bind FLP Geofence proxy.
01-01 00:00:37.404   492   492 E ActivityRecognitionHardware: Error hw_get_module: -2
01-01 00:00:37.404   492   492 D LocationManagerService: Hardware Activity-Recognition not supported.
01-01 00:00:37.406   492   492 E ActivityRecognitionProxy: ServiceWatcher could not start.
01-01 00:00:37.406   492   492 D LocationManagerService: Unable to bind ActivityRecognitionProxy.
01-01 00:00:37.428   492   492 I CommonTimeManagementService: No common time service detected on this platform.  Common time services will be unavailable.
01-01 00:00:37.433   492   528 I InputReader: Reconfiguring input devices.  changes=0x00000020
01-01 00:00:37.435   560   668 I LatinIME:LogUtils: Dictionary info: dictionary = userunigram.en_US ; version = 37 ; date = ?
01-01 00:00:37.436   492   492 I MmsServiceBroker: Delay connecting to MmsService until an API is called
01-01 00:00:37.438   560   668 E ActivityThread: Failed to find provider info for user_dictionary
01-01 00:00:37.444   560   668 I LatinIME:LogUtils: Dictionary info: dictionary = UserHistoryDictionary.en_US ; version = 765 ; date = 1519695392
01-01 00:00:37.445   492   492 W VoiceInteractionManagerService: no available voice interaction services found for user 0
01-01 00:00:37.446   492   492 W VoiceInteractionManagerService: no available voice recognition services found for user 0
01-01 00:00:37.448   492   528 I InputReader: Reconfiguring input devices.  changes=0x00000010
01-01 00:00:37.450   226   263 E OMXNodeInstance: getExtensionIndex(e20007:Freescale.std._decoder.h263.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:37.450   226   226 W OMXNodeInstance: [e20007:Freescale.std._decoder.h263.hw-based] component does not support metadata mode; using fallback
01-01 00:00:37.457   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:37.458   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:37.458   226   226 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.mpeg2.hw-based) in mediacodec process
01-01 00:00:37.470   492   492 I ActivityManager: Start proc 672:com.android.phone/1001 for added application com.android.phone
01-01 00:00:37.472   492   492 I ActivityManager: START u0 {act=android.intent.action.MAIN cat=[android.intent.category.HOME] flg=0x10000100 cmp=com.android.settings/.FallbackHome} from uid 0 on display 0
01-01 00:00:37.475   492   492 W System  : ClassLoader referenced unknown path: 
01-01 00:00:37.476   492   492 W System  : ClassLoader referenced unknown path: /system/priv-app/Settings/lib/arm
01-01 00:00:37.479   492   492 D ApplicationLoaders: ignored Vulkan layer search path /system/priv-app/Settings/lib/arm:/system/priv-app/Settings/Settings.apk!/lib/armeabi-v7a:/system/lib:/vendor/lib for namespace 0xae2890d0
01-01 00:00:37.501   492   492 I ActivityManager: Loaded persisted task ids for user 0
01-01 00:00:37.548   492   492 I ActivityManager: Start proc 686:com.android.settings/1000 for activity com.android.settings/.FallbackHome
01-01 00:00:37.553   492   508 W art     : Long monitor contention with owner main (492) at void com.android.server.am.ActivityManagerService.systemReady(java.lang.Runnable)(ActivityManagerService.java:13321) waiters=1 in void com.android.server.am.ActivityManagerService.dispatchUidsChanged() for 106ms
01-01 00:00:37.554   492   492 I SystemServer: Enabled StrictMode for system server main thread.
01-01 00:00:37.575   574   574 I imx6.gralloc: open gpu gralloc module!
01-01 00:00:37.585   492   492 D ConditionProviders.SCP: onConnected
01-01 00:00:37.586   492   492 D ZenLog  : set_zen_mode: off,readXml
01-01 00:00:37.610   492   492 D ConditionProviders: Subscribing to condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false with ComponentInfo{android/com.android.server.notification.ScheduleConditionProvider}
01-01 00:00:37.610   492   492 D ZenLog  : subscribe: condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false,ok
01-01 00:00:37.611   492   492 D ConditionProviders: Subscribing to condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false with ComponentInfo{android/com.android.server.notification.ScheduleConditionProvider}
01-01 00:00:37.612   492   492 D ZenLog  : subscribe: condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,ok
01-01 00:00:37.612   492   492 D ConditionProviders: Subscribing to condition://android/event?userId=-10000&calendar=&reply=1 with ComponentInfo{android/com.android.server.notification.EventConditionProvider}
01-01 00:00:37.613   492   492 D ZenLog  : subscribe: condition://android/event?userId=-10000&calendar=&reply=1,ok
01-01 00:00:37.658   217   240 D PermissionCache: checking android.permission.READ_FRAME_BUFFER for uid=1000 => granted (1583 us)
01-01 00:00:37.709   226   641 E OMXNodeInstance: getExtensionIndex(e20008:Freescale.std._decoder.mpeg2.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:37.709   226   263 W OMXNodeInstance: [e20008:Freescale.std._decoder.mpeg2.hw-based] component does not support metadata mode; using fallback
01-01 00:00:37.714   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:37.715   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:37.715   226   263 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.vpx.hw-based) in mediacodec process
01-01 00:00:37.782   492   667 W art     : Long monitor contention with owner Binder:492_4 (621) at void com.android.server.am.ActivityManagerService.attachApplication(android.app.IApplicationThread)(ActivityManagerService.java:6668) waiters=1 in int com.android.server.am.ActivityManagerService.checkUriPermission(android.net.Uri, int, int, int, int, android.os.IBinder) for 134ms
01-01 00:00:37.813   574   574 D StorageNotification: Notifying about private volume: VolumeInfo{private}:
01-01 00:00:37.813   574   574 D StorageNotification:     type=PRIVATE diskId=null partGuid=null mountFlags=0 mountUserId=-1 
01-01 00:00:37.813   574   574 D StorageNotification:     state=MOUNTED 
01-01 00:00:37.813   574   574 D StorageNotification:     fsType=null fsUuid=null fsLabel=null 
01-01 00:00:37.813   574   574 D StorageNotification:     path=/data internalPath=null 
01-01 00:00:37.868   226   226 E OMXNodeInstance: getParameter(e20009:Freescale.std._decoder.vpx.hw-based, ParamVideoProfileLevelQuerySupported(0x600000f)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:37.871   226   641 E OMXNodeInstance: getExtensionIndex(e20009:Freescale.std._decoder.vpx.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:37.872   226   640 W OMXNodeInstance: [e20009:Freescale.std._decoder.vpx.hw-based] component does not support metadata mode; using fallback
01-01 00:00:37.877   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:37.877   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:37.877   226   641 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.soft_hevc.sw-based) in mediacodec process
01-01 00:00:37.998   560   668 I LatinIME:LogUtils: Dictionary info: dictionary = main:en ; version = 54 ; date = 1414726273
01-01 00:00:38.082   492   579 I StatusBarManagerService: registerStatusBar bar=com.android.internal.statusbar.IStatusBar$Stub$Proxy@1a3f540
01-01 00:00:38.113   226   226 E OMXNodeInstance: getParameter(e2000a:Freescale.std._decoder.soft_hevc.sw-based, ParamVideoProfileLevelQuerySupported(0x600000f)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:38.114   226   640 E OMXNodeInstance: getExtensionIndex(e2000a:Freescale.std._decoder.soft_hevc.sw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:38.115   226   263 W OMXNodeInstance: [e2000a:Freescale.std._decoder.soft_hevc.sw-based] component does not support metadata mode; using fallback
01-01 00:00:38.119   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.121   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.121   226   640 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.wmv.sw-based) in mediacodec process
01-01 00:00:38.554   226   640 I OMXPlayer: Can't open library: lib_WMV789_dec_v2_arm11_elinux.so
01-01 00:00:38.554   226   640 I OMXPlayer: dlopen failed: library "lib_WMV789_dec_v2_arm11_elinux.so" not found
01-01 00:00:38.554   226   640 I OMXPlayer: LEVEL: 1 FUNCTION: ConstructComponent LINE: 574
01-01 00:00:38.554   226   640 I OMXPlayer: Can't initialize component.
01-01 00:00:38.554   226   640 I OMXPlayer: LEVEL: 1 FUNCTION: OMX_GetHandle LINE: 498
01-01 00:00:38.554   226   640 I OMXPlayer: Load and call entry function fail.
01-01 00:00:38.554   226   640 E OMX     : FAILED to allocate omx component 'OMX.Freescale.std.video_decoder.wmv.sw-based' err=ComponentNotFound(0x80001003)
01-01 00:00:38.556   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.556   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.557   226   226 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.wmv9.hw-based) in mediacodec process
01-01 00:00:38.557   226   226 E OMX     : FAILED to allocate omx component 'OMX.Freescale.std.video_decoder.wmv9.hw-based' err=InvalidComponentName(0x80001002)
01-01 00:00:38.558   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.558   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.558   226   640 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.rv.hw-based) in mediacodec process
01-01 00:00:38.568   226   226 E OMXNodeInstance: getParameter(e2000b:Freescale.std._decoder.rv.hw-based, ParamVideoProfileLevelQuerySupported(0x600000f)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:38.570   226   226 E OMXNodeInstance: getExtensionIndex(e2000b:Freescale.std._decoder.rv.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:38.570   226   263 W OMXNodeInstance: [e2000b:Freescale.std._decoder.rv.hw-based] component does not support metadata mode; using fallback
01-01 00:00:38.572   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.573   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.573   226   263 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.divx.hw-based) in mediacodec process
01-01 00:00:38.582   226   226 E OMXNodeInstance: getParameter(e2000c:Freescale.std._decoder.divx.hw-based, ParamVideoProfileLevelQuerySupported(0x600000f)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:38.584   226   641 E OMXNodeInstance: getExtensionIndex(e2000c:Freescale.std._decoder.divx.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:38.584   226   263 W OMXNodeInstance: [e2000c:Freescale.std._decoder.divx.hw-based] component does not support metadata mode; using fallback
01-01 00:00:38.586   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.587   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.587   226   640 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.div4.hw-based) in mediacodec process
01-01 00:00:38.596   226   641 E OMXNodeInstance: getParameter(e2000d:Freescale.std._decoder.div4.hw-based, ParamVideoProfileLevelQuerySupported(0x600000f)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:38.597   226   263 E OMXNodeInstance: getExtensionIndex(e2000d:Freescale.std._decoder.div4.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:38.597   226   226 W OMXNodeInstance: [e2000d:Freescale.std._decoder.div4.hw-based] component does not support metadata mode; using fallback
01-01 00:00:38.600   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.600   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.600   226   640 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.div3.hw-based) in mediacodec process
01-01 00:00:38.609   226   263 E OMXNodeInstance: getParameter(e2000e:Freescale.std._decoder.div3.hw-based, ParamVideoProfileLevelQuerySupported(0x600000f)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:38.610   226   226 E OMXNodeInstance: getExtensionIndex(e2000e:Freescale.std._decoder.div3.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:38.610   226   640 W OMXNodeInstance: [e2000e:Freescale.std._decoder.div3.hw-based] component does not support metadata mode; using fallback
01-01 00:00:38.613   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.613   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.613   226   640 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.xvid.hw-based) in mediacodec process
01-01 00:00:38.625   226   263 E OMXNodeInstance: getParameter(e2000f:Freescale.std._decoder.xvid.hw-based, ParamVideoProfileLevelQuerySupported(0x600000f)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:38.627   226   226 E OMXNodeInstance: getExtensionIndex(e2000f:Freescale.std._decoder.xvid.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:38.627   226   641 W OMXNodeInstance: [e2000f:Freescale.std._decoder.xvid.hw-based] component does not support metadata mode; using fallback
01-01 00:00:38.630   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.631   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.631   226   263 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.mjpeg.hw-based) in mediacodec process
01-01 00:00:38.639   226   226 E OMXNodeInstance: getParameter(e20010:Freescale.std._decoder.mjpeg.hw-based, ParamVideoProfileLevelQuerySupported(0x600000f)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:38.641   226   641 E OMXNodeInstance: getExtensionIndex(e20010:Freescale.std._decoder.mjpeg.hw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:38.641   226   263 W OMXNodeInstance: [e20010:Freescale.std._decoder.mjpeg.hw-based] component does not support metadata mode; using fallback
01-01 00:00:38.644   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.644   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.644   226   640 I OMXMaster: makeComponentInstance(OMX.Freescale.std.video_decoder.sorenson.sw-based) in mediacodec process
01-01 00:00:38.889   574   574 W System  : ClassLoader referenced unknown path: 
01-01 00:00:38.891   574   574 D ApplicationLoaders: ignored Vulkan layer search path /system/app/Camera2/lib/arm:/system/app/Camera2/Camera2.apk!/lib/armeabi-v7a:/system/lib:/vendor/lib for namespace 0xaa611090
01-01 00:00:38.911   226   641 E OMXNodeInstance: getParameter(e20011:Freescale.std._decoder.sorenson.sw-based, ParamVideoProfileLevelQuerySupported(0x600000f)) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:38.912   226   263 E OMXNodeInstance: getExtensionIndex(e20011:Freescale.std._decoder.sorenson.sw-based, OMX.google.android.index.configureVideoTunnelMode) ERROR: NotImplemented(0x80001006)
01-01 00:00:38.912   226   226 W OMXNodeInstance: [e20011:Freescale.std._decoder.sorenson.sw-based] component does not support metadata mode; using fallback
01-01 00:00:38.912   226   640 E OMXNodeInstance: setParameter(e20011:Freescale.std._decoder.sorenson.sw-based, OMX.google.android.index.prepareForAdaptivePlayback(0x7f00003d): Output:1 en=1 max=1280x720) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:38.914   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.915   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.915   226   226 I OMXMaster: makeComponentInstance(OMX.Freescale.std.audio_decoder.ac3.sw-based) in mediacodec process
01-01 00:00:38.945   226   226 I OMXPlayer: Can't open library: lib_ac3d_wrap_arm11_elinux_android.so
01-01 00:00:38.945   226   226 I OMXPlayer: dlopen failed: library "lib_ac3d_wrap_arm11_elinux_android.so" not found
01-01 00:00:38.945   226   226 I OMXPlayer: LEVEL: 1 FUNCTION: CreateDecoderInterface LINE: 293
01-01 00:00:38.945   226   226 I OMXPlayer: Fail to open Decoder library for )\AF
01-01 00:00:38.945   226   226 I OMXPlayer: LEVEL: 1 FUNCTION: CreateDecoderInterface LINE: 332
01-01 00:00:38.945   226   226 I OMXPlayer: UniaDecoder::CreateDecoderInterface ret=-2147479549
01-01 00:00:38.946   226   226 I OMXPlayer: LEVEL: 1 FUNCTION: ConstructComponent LINE: 574
01-01 00:00:38.946   226   226 I OMXPlayer: Can't initialize component.
01-01 00:00:38.946   226   226 I OMXPlayer: LEVEL: 1 FUNCTION: OMX_GetHandle LINE: 498
01-01 00:00:38.946   226   226 I OMXPlayer: Load and call entry function fail.
01-01 00:00:38.946   226   226 E OMX     : FAILED to allocate omx component 'OMX.Freescale.std.audio_decoder.ac3.sw-based' err=ComponentNotFound(0x80001003)
01-01 00:00:38.947   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.947   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.948   226   641 I OMXMaster: makeComponentInstance(OMX.Freescale.std.audio_decoder.ec3.sw-based) in mediacodec process
01-01 00:00:38.977   226   641 I OMXPlayer: Unia -> EC3
01-01 00:00:38.978   226   641 I OMXPlayer: Can't open library: lib_ddpd_wrap_arm12_elinux_android.so
01-01 00:00:38.978   226   641 I OMXPlayer: dlopen failed: library "lib_ddpd_wrap_arm12_elinux_android.so" not found
01-01 00:00:38.978   226   641 I OMXPlayer: LEVEL: 1 FUNCTION: CreateDecoderInterface LINE: 293
01-01 00:00:38.978   226   641 I OMXPlayer: Fail to open Decoder library for ]\B3\AF
01-01 00:00:38.978   226   641 I OMXPlayer: LEVEL: 1 FUNCTION: CreateDecoderInterface LINE: 332
01-01 00:00:38.978   226   641 I OMXPlayer: UniaDecoder::CreateDecoderInterface ret=-2147479549
01-01 00:00:38.978   226   641 I OMXPlayer: LEVEL: 1 FUNCTION: ConstructComponent LINE: 574
01-01 00:00:38.978   226   641 I OMXPlayer: Can't initialize component.
01-01 00:00:38.978   226   641 I OMXPlayer: LEVEL: 1 FUNCTION: OMX_GetHandle LINE: 498
01-01 00:00:38.978   226   641 I OMXPlayer: Load and call entry function fail.
01-01 00:00:38.978   226   641 E OMX     : FAILED to allocate omx component 'OMX.Freescale.std.audio_decoder.ec3.sw-based' err=ComponentNotFound(0x80001003)
01-01 00:00:38.979   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.980   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.980   226   226 I OMXMaster: makeComponentInstance(OMX.Freescale.std.audio_decoder.wma.sw-based) in mediacodec process
01-01 00:00:38.985   226   226 I OMXPlayer: Can't open library: lib_wma10d_wrap_arm12_elinux_android.so
01-01 00:00:38.985   226   226 I OMXPlayer: dlopen failed: library "lib_wma10d_wrap_arm12_elinux_android.so" not found
01-01 00:00:38.985   226   226 I OMXPlayer: LEVEL: 1 FUNCTION: CreateDecoderInterface LINE: 293
01-01 00:00:38.985   226   226 I OMXPlayer: Fail to open Decoder library for !\E5\AF
01-01 00:00:38.985   226   226 I OMXPlayer: LEVEL: 1 FUNCTION: CreateDecoderInterface LINE: 332
01-01 00:00:38.985   226   226 I OMXPlayer: UniaDecoder::CreateDecoderInterface ret=-2147479549
01-01 00:00:38.985   226   226 I OMXPlayer: LEVEL: 1 FUNCTION: ConstructComponent LINE: 574
01-01 00:00:38.985   226   226 I OMXPlayer: Can't initialize component.
01-01 00:00:38.985   226   226 I OMXPlayer: LEVEL: 1 FUNCTION: OMX_GetHandle LINE: 498
01-01 00:00:38.985   226   226 I OMXPlayer: Load and call entry function fail.
01-01 00:00:38.985   226   226 E OMX     : FAILED to allocate omx component 'OMX.Freescale.std.audio_decoder.wma.sw-based' err=ComponentNotFound(0x80001003)
01-01 00:00:38.988   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:38.989   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:38.989   226   641 I OMXMaster: makeComponentInstance(OMX.Freescale.std.audio_decoder.flac.sw-based) in mediacodec process
01-01 00:00:39.016   686   686 W System  : ClassLoader referenced unknown path: /system/priv-app/Settings/lib/arm
01-01 00:00:39.029   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.034   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.035   226   641 I OMXMaster: makeComponentInstance(OMX.Freescale.std.audio_decoder.mp3.sw-based) in mediacodec process
01-01 00:00:39.045   492   492 D RttService: SCAN_AVAILABLE : 1
01-01 00:00:39.045   492   543 I WifiScanningService: wifi driver unloaded
01-01 00:00:39.046   492   492 D ZenLog  : set_zen_mode: off,cleanUpZenRules
01-01 00:00:39.046   492   544 D RttService: DefaultState got{ when=0 what=160513 target=com.android.internal.util.StateMachine$SmHandler }
01-01 00:00:39.065   492   512 D EthernetNetworkFactory: updateInterface: eth0 link up
01-01 00:00:39.068   492   734 D EthernetNetworkFactory: starting ipProvisioningThread(eth0): mNetworkInfo=[type: Ethernet[], state: UNKNOWN/IDLE, reason: (unspecified), extra: 00:19:b8:00:00:03, failover: false, available: true, roaming: false, metered: false]
01-01 00:00:39.076   231   484 D CommandListener: Clearing all IP addresses on eth0
01-01 00:00:39.157   492   738 D DhcpClient: Receive thread started
01-01 00:00:39.161   492   736 D DhcpClient: Broadcasting DHCPDISCOVER
01-01 00:00:39.166   492   738 D DhcpClient: Received packet: 00:19:b8:00:00:03 OFFER, ip /192.168.1.148, mask /255.255.255.0, DNS servers: /192.168.1.1 , gateways [/192.168.1.1] lease time 86400, domain vivaldiego.wroclaw.pl
01-01 00:00:39.167   492   736 D DhcpClient: Got pending lease: IP address 192.168.1.148/24 Gateway 192.168.1.1  DNS servers: [ 192.168.1.1 ] Domains vivaldiego.wroclaw.pl DHCP server /192.168.1.1 Vendor info null lease 86400 seconds
01-01 00:00:39.168   492   736 D DhcpClient: Broadcasting DHCPREQUEST ciaddr=0.0.0.0 request=192.168.1.148 serverid=192.168.1.1
01-01 00:00:39.170   492   738 D DhcpClient: Received packet: 00:19:b8:00:00:03 ACK: your new IP /192.168.1.148, netmask /255.255.255.0, gateways [/192.168.1.1] DNS servers: /192.168.1.1 , lease time 86400
01-01 00:00:39.170   492   736 D DhcpClient: Confirmed lease: IP address 192.168.1.148/24 Gateway 192.168.1.1  DNS servers: [ 192.168.1.1 ] Domains vivaldiego.wroclaw.pl DHCP server /192.168.1.1 Vendor info null lease 86400 seconds
01-01 00:00:39.174   231   484 D CommandListener: Setting iface cfg
01-01 00:00:39.180   492   736 D DhcpClient: Scheduling renewal in 43199s
01-01 00:00:39.180   492   736 D DhcpClient: Scheduling rebind in 75599s
01-01 00:00:39.180   492   736 D DhcpClient: Scheduling expiry in 86399s
01-01 00:00:39.190   492   734 D ConnectivityService: registerNetworkAgent NetworkAgentInfo{ ni{[type: Ethernet[], state: CONNECTED/CONNECTED, reason: (unspecified), extra: 00:19:b8:00:00:03, failover: false, available: true, roaming: false, metered: false]}  network{100}  nethandle{429513165534}  lp{{InterfaceName: eth0 LinkAddresses: [fe80::219:b8ff:fe00:3/64,192.168.1.148/24,]  Routes: [fe80::/64 -> :: eth0,192.168.1.0/24 -> 0.0.0.0 eth0,0.0.0.0/0 -> 192.168.1.1 eth0,] DnsAddresses: [192.168.1.1,] Domains: vivaldiego.wroclaw.pl MTU: 0 TcpBufferSizes: 524288,1048576,3145728,524288,1048576,2097152}}  nc{[ Transports: ETHERNET Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VPN LinkUpBandwidth>=100000Kbps LinkDnBandwidth>=100000Kbps]}  Score{110}  everValidated{false}  lastValidated{false}  created{false} lingering{false} explicitlySelected{false} acceptUnvalidated{false} everCaptivePortalDetected{false} lastCaptivePortalDetected{false} }
01-01 00:00:39.190   492   734 D EthernetNetworkFactory: exiting ipProvisioningThread(eth0): mNetworkInfo=[type: Ethernet[], state: CONNECTED/CONNECTED, reason: (unspecified), extra: 00:19:b8:00:00:03, failover: false, available: true, roaming: false, metered: false]
01-01 00:00:39.190   492   545 D ConnectivityService: NetworkAgentInfo [Ethernet () - 100] EVENT_NETWORK_INFO_CHANGED, going from null to CONNECTED
01-01 00:00:39.193   492   545 D ConnectivityService: Adding iface eth0 to network 100
01-01 00:00:39.248   492   545 D ConnectivityService: Setting DNS servers for network 100 to [/192.168.1.1]
01-01 00:00:39.262   492   513 D BluetoothManagerService: Message: 20
01-01 00:00:39.262   492   513 D BluetoothManagerService: Added callback: android.bluetooth.IBluetoothManagerCallback$Stub$Proxy@8cbf1df:true
01-01 00:00:39.275   492   545 D ConnectivityService: Switching to new default network: NetworkAgentInfo{ ni{[type: Ethernet[], state: CONNECTED/CONNECTED, reason: (unspecified), extra: 00:19:b8:00:00:03, failover: false, available: true, roaming: false, metered: false]}  network{100}  nethandle{429513165534}  lp{{InterfaceName: eth0 LinkAddresses: [fe80::219:b8ff:fe00:3/64,192.168.1.148/24,]  Routes: [fe80::/64 -> :: eth0,192.168.1.0/24 -> 0.0.0.0 eth0,0.0.0.0/0 -> 192.168.1.1 eth0,] DnsAddresses: [192.168.1.1,] Domains: vivaldiego.wroclaw.pl MTU: 0 TcpBufferSizes: 524288,1048576,3145728,524288,1048576,2097152}}  nc{[ Transports: ETHERNET Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VPN&FOREGROUND LinkUpBandwidth>=100000Kbps LinkDnBandwidth>=100000Kbps]}  Score{110}  everValidated{false}  lastValidated{false}  created{true} lingering{false} explicitlySelected{false} acceptUnvalidated{false} everCaptivePortalDetected{false} lastCaptivePortalDetected{false} }
01-01 00:00:39.301   492   513 D BluetoothManagerService: Message: 30
01-01 00:00:39.304   492   545 D ConnectivityService: Sending CONNECTED broadcast for type 9 NetworkAgentInfo [Ethernet () - 100] isDefaultNetwork=true
01-01 00:00:39.310   672   672 W System  : ClassLoader referenced unknown path: /system/priv-app/TeleService/lib/arm
01-01 00:00:39.320   492   513 D BluetoothManagerService: Message: 30
01-01 00:00:39.322   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.323   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.323   226   641 I OMXMaster: makeComponentInstance(OMX.Freescale.std.audio_decoder.amr.sw-based) in mediacodec process
01-01 00:00:39.325   574   574 D LocalBluetoothProfileManager: Adding local MAP profile
01-01 00:00:39.331   574   574 D BluetoothMap: Create BluetoothMap proxy object
01-01 00:00:39.334   492   513 D BluetoothManagerService: Message: 30
01-01 00:00:39.345   492   492 W System  : ClassLoader referenced unknown path: /system/priv-app/Telecom/lib/arm
01-01 00:00:39.347   492   492 D ApplicationLoaders: ignored Vulkan layer search path /system/priv-app/Telecom/lib/arm:/system/priv-app/Telecom/Telecom.apk!/lib/armeabi-v7a:/system/lib:/vendor/lib for namespace 0xae289110
01-01 00:00:39.349   492   513 D BluetoothManagerService: Message: 30
01-01 00:00:39.353   574   574 D LocalBluetoothProfileManager: LocalBluetoothProfileManager construction complete
01-01 00:00:39.379   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.389   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.390   226   640 I OMXMaster: makeComponentInstance(OMX.Freescale.std.audio_decoder.amrwb.sw-based) in mediacodec process
01-01 00:00:39.399   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.400   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.400   226   641 I OMXMaster: makeComponentInstance(OMX.Freescale.std.audio_decoder.aac.sw-based) in mediacodec process
01-01 00:00:39.432   574   574 I CameraManagerGlobal: Connecting to camera service
01-01 00:00:39.432   492   534 D SntpClient: round trip: 29ms, clock offset: 1520186452883ms
01-01 00:00:39.466   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.467   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.468   226   641 I OMXMaster: makeComponentInstance(OMX.Freescale.std.audio_decoder.ra.sw-based) in mediacodec process
01-01 00:00:39.468   686   686 I imx6.gralloc: open gpu gralloc module!
01-01 00:00:39.473   226   641 I OMXPlayer: Unia -> REAL
01-01 00:00:39.474   226   641 I OMXPlayer: Can't open library: lib_realad_wrap_arm11_elinux_android.so
01-01 00:00:39.474   226   641 I OMXPlayer: dlopen failed: library "lib_realad_wrap_arm11_elinux_android.so" not found
01-01 00:00:39.474   226   641 I OMXPlayer: LEVEL: 1 FUNCTION: CreateDecoderInterface LINE: 293
01-01 00:00:39.474   226   641 I OMXPlayer: Fail to open Decoder library for D\83\AF
01-01 00:00:39.474   226   641 I OMXPlayer: LEVEL: 1 FUNCTION: CreateDecoderInterface LINE: 332
01-01 00:00:39.474   226   641 I OMXPlayer: UniaDecoder::CreateDecoderInterface ret=-2147479549
01-01 00:00:39.481   226   641 I OMXPlayer: LEVEL: 1 FUNCTION: ConstructComponent LINE: 574
01-01 00:00:39.481   226   641 I OMXPlayer: Can't initialize component.
01-01 00:00:39.481   226   641 I OMXPlayer: LEVEL: 1 FUNCTION: OMX_GetHandle LINE: 498
01-01 00:00:39.482   226   641 I OMXPlayer: Load and call entry function fail.
01-01 00:00:39.482   226   641 E OMX     : FAILED to allocate omx component 'OMX.Freescale.std.audio_decoder.ra.sw-based' err=ComponentNotFound(0x80001003)
01-01 00:00:39.483   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.485   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.486   226   226 I OMXMaster: makeComponentInstance(OMX.Freescale.std.audio_decoder.ape.sw-based) in mediacodec process
01-01 00:00:39.563   686   757 I OpenGLRenderer: Initialized EGL, version 1.4
01-01 00:00:39.563   686   757 D OpenGLRenderer: Swap behavior 2
01-01 00:00:39.616   672   672 W System  : ClassLoader referenced unknown path: /system/priv-app/TelephonyProvider/lib/arm
01-01 00:00:39.618   672   672 D ApplicationLoaders: ignored Vulkan layer search path /system/priv-app/TelephonyProvider/lib/arm:/system/lib:/vendor/lib for namespace 0xaa611090
01-01 00:00:39.636   492   507 V KeyguardServiceDelegate: *** Keyguard started
01-01 00:00:39.637   492   507 W KeyguardServiceDelegate: onScreenTurningOn(): no keyguard service!
01-01 00:00:39.637   492   514 I ActivityManager: Displayed com.android.settings/.FallbackHome: +2s126ms
01-01 00:00:39.646   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.647   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.660   226   226 I OMXMaster: makeComponentInstance(OMX.google.mpeg4.decoder) in mediacodec process
01-01 00:00:39.660   492   514 I WindowManager: Screen frozen for +2s16ms due to AppWindowToken{159285e token=Token{4eb86e0 ActivityRecord{a137ce3 u0 com.android.settings/.FallbackHome t1}}}
01-01 00:00:39.663   492   492 D BluetoothManagerService: Trying to bind to profile: 1, while Bluetooth was disabled
01-01 00:00:39.664   492   513 D BluetoothManagerService: Message: 30
01-01 00:00:39.676   492   492 I Telecom : SystemStateProvider: Registering car mode receiver: android.content.IntentFilter@2d00f7c: TS.init@AAA
01-01 00:00:39.721   226   226 E OMXNodeInstance: getExtensionIndex(e20018:google.mpeg4.decoder, OMX.google.android.index.configureVideoTunnelMode) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:39.722   226   263 W OMXNodeInstance: [e20018:google.mpeg4.decoder] component does not support metadata mode; using fallback
01-01 00:00:39.722   492   545 D ConnectivityService: NetworkAgentInfo [Ethernet () - 100] validation failed
01-01 00:00:39.725   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.730   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.730   226   263 I OMXMaster: makeComponentInstance(OMX.google.h263.decoder) in mediacodec process
01-01 00:00:39.738   226   226 E OMXNodeInstance: getExtensionIndex(e20019:google.h263.decoder, OMX.google.android.index.configureVideoTunnelMode) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:39.738   226   263 W OMXNodeInstance: [e20019:google.h263.decoder] component does not support metadata mode; using fallback
01-01 00:00:39.744   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.745   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.746   226   263 I OMXMaster: makeComponentInstance(OMX.google.h264.decoder) in mediacodec process
01-01 00:00:39.780   492   774 I Telecom : Telecom: Non-call EVENT: AUDIO_ROUTE, Entering state QuiescentEarpieceRoute
01-01 00:00:39.796   230   230 W ACodec  : [OMX.google.h264.decoder] stopping checking profiles after 32: 2/8000
01-01 00:00:39.800   226   226 E OMXNodeInstance: getExtensionIndex(e2001a:google.h264.decoder, OMX.google.android.index.configureVideoTunnelMode) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:39.801   226   641 W OMXNodeInstance: [e2001a:google.h264.decoder] component does not support metadata mode; using fallback
01-01 00:00:39.808   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.809   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.810   226   641 I OMXMaster: makeComponentInstance(OMX.google.hevc.decoder) in mediacodec process
01-01 00:00:39.837   492   777 I Telecom : CallAudioModeStateMachine: Message received: null.: TS.init->CAMSM.pM_1@AAA_0
01-01 00:00:39.856   226   263 E OMXNodeInstance: getExtensionIndex(e2001b:google.hevc.decoder, OMX.google.android.index.configureVideoTunnelMode) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:39.856   226   226 W OMXNodeInstance: [e2001b:google.hevc.decoder] component does not support metadata mode; using fallback
01-01 00:00:39.864   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.865   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.866   226   226 I OMXMaster: makeComponentInstance(OMX.google.vp8.decoder) in mediacodec process
01-01 00:00:39.868   574   780 E ActivityThread: Failed to find provider info for com.android.contacts
01-01 00:00:39.879   574   679 D OpenGLRenderer: profile bars disabled
01-01 00:00:39.880   574   679 D OpenGLRenderer: ambientRatio = 1.50
01-01 00:00:39.883   492   781 E ActivityThread: Failed to find provider info for call_log
01-01 00:00:39.902   492   492 D BluetoothManagerService: Trying to bind to profile: 1, while Bluetooth was disabled
01-01 00:00:39.902   492   513 D BluetoothManagerService: Message: 30
01-01 00:00:39.903   226   640 E OMXNodeInstance: getExtensionIndex(e2001c:google.vp8.decoder, OMX.google.android.index.configureVideoTunnelMode) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:39.904   226   226 W OMXNodeInstance: [e2001c:google.vp8.decoder] component does not support metadata mode; using fallback
01-01 00:00:39.908   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.909   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.909   226   641 I OMXMaster: makeComponentInstance(OMX.google.vp9.decoder) in mediacodec process
01-01 00:00:39.910   574   574 D PhoneStatusBar: disable: < EXPAND* icons alerts system_info BACK* HOME* RECENT* clock SEARCH* quick_settings >
01-01 00:00:39.915   226   641 E OMXNodeInstance: getExtensionIndex(e2001d:google.vp9.decoder, OMX.google.android.index.configureVideoTunnelMode) ERROR: UnsupportedIndex(0x8000101a)
01-01 00:00:39.915   226   263 W OMXNodeInstance: [e2001d:google.vp9.decoder] component does not support metadata mode; using fallback
01-01 00:00:39.918   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.918   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.919   226   263 I OMXMaster: makeComponentInstance(OMX.google.h263.encoder) in mediacodec process
01-01 00:00:39.933   226   263 I SoftMPEG4Encoder: Construct SoftMPEG4Encoder
01-01 00:00:39.945   230   230 W ACodec  : do not know color format 0x7f000789 = 2130708361
01-01 00:00:39.946   226   226 E OMXNodeInstance: getConfig(e2001e:google.h263.encoder, ConfigAndroidIntraRefresh(0x6f60000a)) ERROR: Undefined(0x80001001)
01-01 00:00:39.948   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.949   672   672 D TelephonyProvider: dbh.onOpen: ok, queried table=siminfo
01-01 00:00:39.949   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.949   226   640 I OMXMaster: makeComponentInstance(OMX.google.h264.encoder) in mediacodec process
01-01 00:00:39.951   672   672 D TelephonyProvider: dbh.onOpen: ok, queried table=carriers
01-01 00:00:39.960   492   492 I Telecom : Class: TelecomSystem.INSTANCE being set
01-01 00:00:39.960   492   492 W ContextImpl: Calling a method in the system process without a qualified user: android.app.ContextImpl.startService:1357 android.content.ContextWrapper.startService:613 com.android.server.telecom.components.TelecomService.initializeTelecomSystem:176 com.android.server.telecom.components.TelecomService.onBind:61 android.app.ActivityThread.handleBindService:3218 
01-01 00:00:39.963   492   492 W ContextImpl: Calling a method in the system process without a qualified user: android.app.ContextImpl.startService:1357 com.android.server.content.SyncManager$13.run:658 android.os.Handler.handleCallback:751 android.os.Handler.dispatchMessage:95 android.os.Looper.loop:154 
01-01 00:00:39.990   230   230 W ACodec  : do not know color format 0x7f000789 = 2130708361
01-01 00:00:39.994   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:39.995   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:39.995   226   263 I OMXMaster: makeComponentInstance(OMX.google.mpeg4.encoder) in mediacodec process
01-01 00:00:40.000   226   263 I SoftMPEG4Encoder: Construct SoftMPEG4Encoder
01-01 00:00:40.009   230   230 W ACodec  : do not know color format 0x7f000789 = 2130708361
01-01 00:00:40.012   226   640 E OMXNodeInstance: getConfig(e20020:google.mpeg4.encoder, ConfigAndroidIntraRefresh(0x6f60000a)) ERROR: Undefined(0x80001001)
01-01 00:00:40.017   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.017   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.018   226   263 I OMXMaster: makeComponentInstance(OMX.google.vp8.encoder) in mediacodec process
01-01 00:00:40.027   492   492 W System  : ClassLoader referenced unknown path: /system/priv-app/FusedLocation/lib/arm
01-01 00:00:40.037   492   492 D ApplicationLoaders: ignored Vulkan layer search path /system/priv-app/FusedLocation/lib/arm:/system/priv-app/FusedLocation/FusedLocation.apk!/lib/armeabi-v7a:/system/lib:/vendor/lib for namespace 0xae289150
01-01 00:00:40.062   230   230 W ACodec  : do not know color format 0x7f000789 = 2130708361
01-01 00:00:40.063   226   641 E OMXNodeInstance: getConfig(e20021:google.vp8.encoder, ConfigAndroidIntraRefresh(0x6f60000a)) ERROR: Undefined(0x80001001)
01-01 00:00:40.078   492   492 V WiredAccessoryManager: init()
01-01 00:00:40.092   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.093   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.093   226   226 I OMXMaster: makeComponentInstance(OMX.google.mp3.decoder) in mediacodec process
01-01 00:00:40.108   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.109   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.109   226   641 I OMXMaster: makeComponentInstance(OMX.google.amrnb.decoder) in mediacodec process
01-01 00:00:40.165   574   574 D PhoneStatusBar: heads up is enabled
01-01 00:00:40.206   492   492 W VibratorService: Tried to stop vibrating but there is no vibrator device.
01-01 00:00:40.224   492   492 D ConditionProviders.SCP: onSubscribe condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false
01-01 00:00:40.225   492   492 D ConditionProviders.SCP: setRegistered true
01-01 00:00:40.227   492   492 D ConditionProviders.SCP: notifyCondition condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false STATE_FALSE reason=!meetsSchedule
01-01 00:00:40.230   492   492 D ConditionProviders.SCP: Scheduling evaluate for Thu Jan 01 10:00:00 GMT+00:00 1970 (36000000), in +9h59m19s774ms, now=Thu Jan 01 00:00:40 GMT+00:00 1970 (40226)
01-01 00:00:40.230   492   492 D ConditionProviders.SCP: onSubscribe condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false
01-01 00:00:40.232   492   492 D ConditionProviders.SCP: notifyCondition condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false STATE_FALSE reason=!meetsSchedule
01-01 00:00:40.233   492   492 D ConditionProviders.SCP: notifyCondition condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false STATE_TRUE reason=meetsSchedule
01-01 00:00:40.235   574   574 I Choreographer: Skipped 64 frames!  The application may be doing too much work on its main thread.
01-01 00:00:40.235   492   492 D ConditionProviders.SCP: Scheduling evaluate for Thu Jan 01 07:00:00 GMT+00:00 1970 (25200000), in +6h59m19s769ms, now=Thu Jan 01 00:00:40 GMT+00:00 1970 (40231)
01-01 00:00:40.242   492   492 I Telecom : WiredHeadsetManager: ACTION_HEADSET_PLUG event, plugged in: false, : WHC.oADA@AAE
01-01 00:00:40.242   492   551 E ActivityThread: Failed to find provider info for com.android.calendar
01-01 00:00:40.243   492   551 E ActivityThread: Failed to find provider info for com.android.calendar
01-01 00:00:40.258   492   492 I ActivityManager: user 0 is still locked. Cannot load recents
01-01 00:00:40.276   492   506 I SyncManager: Got SyncJobService instance.
01-01 00:00:40.289   574   574 D ViewRootImpl[StatusBar]: changeCanvasOpacity: opaque=true
01-01 00:00:40.290   492   492 D ZenLog  : config: conditionChanged,ZenModeConfig[user=0,allowCalls=true,allowRepeatCallers=false,allowMessages=false,allowCallsFrom=contacts,allowMessagesFrom=contacts,allowReminders=true,allowEvents=true,allowWhenScreenOff=true,allowWhenScreenOn=true,automaticRules={de0f043588834633abd67e26608574de=ZenRule[enabled=false,snoozing=false,name=Weekend,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false,condition=Condition[id=condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.ScheduleConditionProvider},id=de0f043588834633abd67e26608574de,creationTime=758114,enabler=null], ac3d3a14f4ca4fe7b5ac110c6ad82181=ZenRule[enabled=false,snoozing=false,name=Weeknight,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,condition=Condition[id=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_TRUE,flags=2],component=ComponentInfo{android/com.android.server.notification.ScheduleConditionProvider},id=ac3d3a14f4ca4fe7b5ac110c6ad82181,creationTime=758114,enabler=null], c4694ac7e3274d32a5cec9c269cb73f9=ZenRule[enabled=false,snoozing=false,name=Event,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/event?userId=-10000&calendar=&reply=1,condition=Condition[id=condition://android/event?userId=-10000&calendar=&reply=1,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.EventConditionProvider},id=c4694ac7e3274d32a5cec9c269cb73f9,creationTime=758120,enabler=null]},manualRule=null],Diff[automaticRule[ac3d3a14f4ca4fe7b5ac110c6ad82181].condition:Condition[id=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2]->Condition[id=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_TRUE,flags=2]]
01-01 00:00:40.294   492   492 I FusedLocation: engine started (com.android.location.fused)
01-01 00:00:40.414   492   502 I art     : Background partial concurrent mark sweep GC freed 12127(1083KB) AllocSpace objects, 7(336KB) LOS objects, 33% free, 5MB/7MB, paused 6.221ms total 123.342ms
01-01 00:00:40.497   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.497   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.498   226   641 I OMXMaster: makeComponentInstance(OMX.google.amrwb.decoder) in mediacodec process
01-01 00:00:40.507   492   492 D ZenLog  : set_zen_mode: off,conditionChanged
01-01 00:00:40.525   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.526   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.526   226   640 I OMXMaster: makeComponentInstance(OMX.google.aac.decoder) in mediacodec process
01-01 00:00:40.559   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.560   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.561   226   640 I OMXMaster: makeComponentInstance(OMX.google.g711.alaw.decoder) in mediacodec process
01-01 00:00:40.574   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.575   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.576   226   640 I OMXMaster: makeComponentInstance(OMX.google.g711.mlaw.decoder) in mediacodec process
01-01 00:00:40.581   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.583   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.583   226   640 I OMXMaster: makeComponentInstance(OMX.google.vorbis.decoder) in mediacodec process
01-01 00:00:40.596   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.597   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.597   226   640 I OMXMaster: makeComponentInstance(OMX.google.opus.decoder) in mediacodec process
01-01 00:00:40.601   574   587 I art     : Background partial concurrent mark sweep GC freed 11253(634KB) AllocSpace objects, 0(0B) LOS objects, 39% free, 4MB/6MB, paused 1.625ms total 127.878ms
01-01 00:00:40.608   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.610   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.610   226   640 I OMXMaster: makeComponentInstance(OMX.google.raw.decoder) in mediacodec process
01-01 00:00:40.621   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.622   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.622   226   640 I OMXMaster: makeComponentInstance(OMX.google.aac.encoder) in mediacodec process
01-01 00:00:40.637   492   508 W WindowManager: Keyguard drawn timeout. Setting mKeyguardDrawComplete
01-01 00:00:40.656   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.656   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.657   226   226 I OMXMaster: makeComponentInstance(OMX.google.amrnb.encoder) in mediacodec process
01-01 00:00:40.683   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.684   574   679 I OpenGLRenderer: Initialized EGL, version 1.4
01-01 00:00:40.684   574   679 D OpenGLRenderer: Swap behavior 2
01-01 00:00:40.689   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.697   226   226 I OMXMaster: makeComponentInstance(OMX.google.amrwb.encoder) in mediacodec process
01-01 00:00:40.742   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.747   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.748   226   226 I OMXMaster: makeComponentInstance(OMX.google.flac.encoder) in mediacodec process
01-01 00:00:40.779   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.781   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.796   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.796   230   230 I OMXClient: MuxOMX ctor
01-01 00:00:40.799   230   230 W MediaCodecList: unable to open media codecs configuration xml file: /data/misc/media/media_codecs_profiling_results.xml
01-01 00:00:40.804   230   769 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.805   230   246 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.805   574   642 I OMXClient: MuxOMX ctor
01-01 00:00:40.806   492   606 I OMXClient: MuxOMX ctor
01-01 00:00:40.812   226   641 I OMXMaster: makeComponentInstance(OMX.google.vorbis.decoder) in mediacodec process
01-01 00:00:40.818   226   226 I OMXMaster: makeComponentInstance(OMX.google.vorbis.decoder) in mediacodec process
01-01 00:00:40.852   492   536 D WifiService: New client listening to asynchronous messages
01-01 00:00:40.854   492   545 D ConnectivityService: NetworkAgentInfo [Ethernet () - 100] validation failed
01-01 00:00:40.871   492   508 V KeyguardServiceDelegate: *** Keyguard connected (yay!)
01-01 00:00:40.925   672   672 W SystemConfig: No directory /system/etc/sysconfig, skipping
01-01 00:00:40.949   230   629 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.952   492   841 I OMXClient: MuxOMX ctor
01-01 00:00:40.954   226   640 I OMXMaster: makeComponentInstance(OMX.google.vorbis.decoder) in mediacodec process
01-01 00:00:40.972   230   230 I MediaPlayerService: MediaPlayerService::getOMX
01-01 00:00:40.974   574   844 I OMXClient: MuxOMX ctor
01-01 00:00:40.980   226   226 I OMXMaster: makeComponentInstance(OMX.google.vorbis.decoder) in mediacodec process
01-01 00:00:41.017   672   672 D PhoneSwitcherNetworkRequstListener: Registering NetworkFactory
01-01 00:00:41.019   492   545 D ConnectivityService: Got NetworkFactory Messenger for PhoneSwitcherNetworkRequstListener
01-01 00:00:41.033   492   545 D ConnectivityService: Got NetworkFactory Messenger for TelephonyNetworkFactory[0]
01-01 00:00:41.113   672   848 E ActivityThread: Failed to find provider info for com.android.contacts
01-01 00:00:41.116   672   848 W CallerInfoCache: cursor is null
01-01 00:00:41.122   574   574 I Choreographer: Skipped 52 frames!  The application may be doing too much work on its main thread.
01-01 00:00:41.172   574   581 I art     : Do partial code cache collection, code=20KB, data=30KB
01-01 00:00:41.173   574   581 I art     : After code cache collection, code=20KB, data=30KB
01-01 00:00:41.173   574   581 I art     : Increasing code cache capacity to 128KB
01-01 00:00:41.192   672   672 D CarrierConfigLoader: CarrierConfigLoader has started
01-01 00:00:41.200   492   513 D BluetoothManagerService: Message: 20
01-01 00:00:41.200   492   513 D BluetoothManagerService: Added callback: android.bluetooth.IBluetoothManagerCallback$Stub$Proxy@598ecb4:true
01-01 00:00:41.203   492   513 D BluetoothManagerService: Message: 30
01-01 00:00:41.204   492   505 D BluetoothManagerService: Trying to bind to profile: 1, while Bluetooth was disabled
01-01 00:00:41.243   492   669 D AlarmManagerService: Setting time of day to sec=1520186494
03-04 18:01:34.130   492   492 D ConditionProviders.SCP: onReceive android.intent.action.TIME_SET
03-04 18:01:34.134   492   492 D ConditionProviders.SCP: notifyCondition condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false STATE_FALSE reason=!meetsSchedule
03-04 18:01:34.135   492   492 D ConditionProviders.SCP: notifyCondition condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false STATE_FALSE reason=!meetsSchedule
03-04 18:01:34.140   492   492 D ConditionProviders.SCP: Scheduling evaluate for Sun Mar 04 22:00:00 GMT+00:00 2018 (1520200800000), in +3h58m25s870ms, now=Sun Mar 04 18:01:34 GMT+00:00 2018 (1520186494130)
03-04 18:01:34.145   492   492 D ZenLog  : config: conditionChanged,ZenModeConfig[user=0,allowCalls=true,allowRepeatCallers=false,allowMessages=false,allowCallsFrom=contacts,allowMessagesFrom=contacts,allowReminders=true,allowEvents=true,allowWhenScreenOff=true,allowWhenScreenOn=true,automaticRules={de0f043588834633abd67e26608574de=ZenRule[enabled=false,snoozing=false,name=Weekend,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false,condition=Condition[id=condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.ScheduleConditionProvider},id=de0f043588834633abd67e26608574de,creationTime=758114,enabler=null], ac3d3a14f4ca4fe7b5ac110c6ad82181=ZenRule[enabled=false,snoozing=false,name=Weeknight,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,condition=Condition[id=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.ScheduleConditionProvider},id=ac3d3a14f4ca4fe7b5ac110c6ad82181,creationTime=758114,enabler=null], c4694ac7e3274d32a5cec9c269cb73f9=ZenRule[enabled=false,snoozing=false,name=Event,zenMode=ZEN_MODE_ALARMS,conditionId=condition://android/event?userId=-10000&calendar=&reply=1,condition=Condition[id=condition://android/event?userId=-10000&calendar=&reply=1,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2],component=ComponentInfo{android/com.android.server.notification.EventConditionProvider},id=c4694ac7e3274d32a5cec9c269cb73f9,creationTime=758120,enabler=null]},manualRule=null],Diff[automaticRule[ac3d3a14f4ca4fe7b5ac110c6ad82181].condition:Condition[id=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_TRUE,flags=2]->Condition[id=condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false,summary=...,line1=...,line2=...,icon=0,state=STATE_FALSE,flags=2]]
03-04 18:01:34.146   492   551 E ActivityThread: Failed to find provider info for com.android.calendar
03-04 18:01:34.146   492   492 D ConditionProviders.SCP: onReceive ScheduleConditionProvider.EVALUATE
03-04 18:01:34.146   492   551 E ActivityThread: Failed to find provider info for com.android.calendar
03-04 18:01:34.147   492   492 D ConditionProviders.SCP: notifyCondition condition://android/schedule?days=6.7&start=23.30&end=10.0&exitAtAlarm=false STATE_FALSE reason=!meetsSchedule
03-04 18:01:34.149   492   492 D ConditionProviders.SCP: notifyCondition condition://android/schedule?days=1.2.3.4.5&start=22.0&end=7.0&exitAtAlarm=false STATE_FALSE reason=!meetsSchedule
03-04 18:01:34.155   217   447 I SurfaceFlinger: Boot is finished (35809 ms)
03-04 18:01:34.156   492   492 D ConditionProviders.SCP: Scheduling evaluate for Sun Mar 04 22:00:00 GMT+00:00 2018 (1520200800000), in +3h58m25s854ms, now=Sun Mar 04 18:01:34 GMT+00:00 2018 (1520186494146)
03-04 18:01:34.216   492   621 V KeyguardServiceDelegate: **** SHOWN CALLED ****
03-04 18:01:34.218   492   579 I ActivityManager: user 0 is still locked. Cannot load recents
03-04 18:01:34.221   574   574 W FingerprintManager: isFingerprintHardwareDetected(): Service not connected!
03-04 18:01:34.300   230   643 I MediaPlayerService: MediaPlayerService::getOMX
03-04 18:01:34.304   492   854 I OMXClient: MuxOMX ctor
03-04 18:01:34.305   226   641 I OMXMaster: makeComponentInstance(OMX.google.vorbis.decoder) in mediacodec process
03-04 18:01:34.319   230   769 I MediaPlayerService: MediaPlayerService::getOMX
03-04 18:01:34.323   574   855 I OMXClient: MuxOMX ctor
03-04 18:01:34.332   226   263 I OMXMaster: makeComponentInstance(OMX.google.vorbis.decoder) in mediacodec process
03-04 18:01:34.381   492   514 I SystemServiceManager: Starting phase 1000
03-04 18:01:34.460   492   514 W ActivityManager: Slow operation: 67ms so far, now at startProcess: returned from zygote!
03-04 18:01:34.460   492   514 W ActivityManager: Slow operation: 68ms so far, now at startProcess: done updating battery stats
03-04 18:01:34.461   492   514 W ActivityManager: Slow operation: 68ms so far, now at startProcess: building log message
03-04 18:01:34.461   492   514 I ActivityManager: Start proc 862:android.ext.services/u0a9 for on-hold
03-04 18:01:34.461   492   514 W ActivityManager: Slow operation: 68ms so far, now at startProcess: starting to update pids map
03-04 18:01:34.461   492   514 W ActivityManager: Slow operation: 69ms so far, now at startProcess: done updating pids map
03-04 18:01:34.464   492   514 D ActivityManager: Finishing user boot 0
03-04 18:01:34.467   492   514 D CryptdConnector: SND -> {3 cryptfs prepare_user_storage ! 0 0 2}
03-04 18:01:34.469   202   209 D vold    : e4crypt_prepare_user_storage for volume null, user 0, serial 0, flags 2
03-04 18:01:34.469   202   209 D vold    : Preparing: /data/system_ce/0
03-04 18:01:34.469   202   209 D vold    : Preparing: /data/misc_ce/0
03-04 18:01:34.469   202   209 D vold    : Preparing: /data/media/0
03-04 18:01:34.469   202   209 D vold    : Preparing: /data/data
03-04 18:01:34.470   492   531 D CryptdConnector: RCV <- {200 3 Command succeeded}
03-04 18:01:34.472   492   514 V UserManagerService: Found /data/user/0 with serial number 0
03-04 18:01:34.472   492   514 V UserManagerService: Found /data/system_ce/0 with serial number 0
03-04 18:01:34.474   492   514 V PackageManager: reconcileAppsData for null u0 0x2
03-04 18:01:34.773   492   492 D ZenLog  : set_zen_mode: off,conditionChanged
03-04 18:01:34.778   230   246 I MediaPlayerService: MediaPlayerService::getOMX
03-04 18:01:34.780   492   879 I OMXClient: MuxOMX ctor
03-04 18:01:34.782   226   263 I OMXMaster: makeComponentInstance(OMX.google.vorbis.decoder) in mediacodec process
03-04 18:01:34.913   230   769 I MediaPlayerService: MediaPlayerService::getOMX
03-04 18:01:34.914   492   882 I OMXClient: MuxOMX ctor
03-04 18:01:34.916   226   263 I OMXMaster: makeComponentInstance(OMX.google.vorbis.decoder) in mediacodec process
03-04 18:01:35.155   492   514 V PackageManager: reconcileAppsData finished 74 packages
03-04 18:01:35.156   492   667 W art     : Long monitor contention with owner android.display (514) at void com.android.server.am.ActivityManagerService.finishBooting()(ActivityManagerService.java:6822) waiters=0 in android.content.pm.UserInfo com.android.server.am.UserController.getCurrentUser() for 757ms
03-04 18:01:35.157   492   621 W art     : Long monitor contention with owner android.display (514) at void com.android.server.am.ActivityManagerService.finishBooting()(ActivityManagerService.java:6822) waiters=1 in android.content.Intent com.android.server.am.ActivityManagerService.registerReceiver(android.app.IApplicationThread, java.lang.String, android.content.IIntentReceiver, android.content.IntentFilter, java.lang.String, int) for 748ms
03-04 18:01:35.159   492   507 W art     : Long monitor contention with owner android.display (514) at void com.android.server.am.ActivityManagerService.finishBooting()(ActivityManagerService.java:6822) waiters=2 in void com.android.server.am.BroadcastQueue.processNextBroadcast(boolean) for 693ms
03-04 18:01:35.159   492   505 W art     : Long monitor contention with owner android.display (514) at void com.android.server.am.ActivityManagerService.finishBooting()(ActivityManagerService.java:6822) waiters=3 in void com.android.server.am.ActivityManagerService.attachApplication(android.app.IApplicationThread) for 651ms
03-04 18:01:35.160   492   507 D BluetoothManagerService: User 0 unlocked
03-04 18:01:35.160   492   507 D MountService: onUnlockUser 0
03-04 18:01:35.160   492   513 D BluetoothManagerService: Message: 301
03-04 18:01:35.160   492   513 D BluetoothManagerService: MESSAGE_USER_UNLOCKED
03-04 18:01:35.160   574   574 W KeyguardUpdateMonitor: invalid subId in handleSimStateChange()
03-04 18:01:35.161   492   507 D VoldConnector: SND -> {6 volume user_started 0}
03-04 18:01:35.161   574   574 D PhoneStatusBar: disable: < expand* icons alerts system_info back* home* recent* clock search* quick_settings >
03-04 18:01:35.163   492   506 I UsageStatsService: Time changed in UsageStats by 1520186452 seconds
03-04 18:01:35.164   492   506 I UsageStatsService: User[0] Flushing usage stats to disk
03-04 18:01:35.165   202   208 D vold    : Linking /storage/emulated/0 to /mnt/user/0/primary
03-04 18:01:35.166   492   530 D VoldConnector: RCV <- {200 6 Command succeeded}
03-04 18:01:35.176   492   529 D MountService: Volume emulated broadcasting mounted to UserHandle{0}
03-04 18:01:35.180   574   574 I Choreographer: Skipped 55 frames!  The application may be doing too much work on its main thread.
03-04 18:01:35.186   492   514 I Choreographer: Skipped 56 frames!  The application may be doing too much work on its main thread.
03-04 18:01:35.192   492   514 I art     : Starting a blocking GC Explicit
03-04 18:01:35.296   492   514 I art     : Explicit concurrent mark sweep GC freed 22445(1621KB) AllocSpace objects, 7(296KB) LOS objects, 33% free, 5MB/7MB, paused 2.605ms total 103.610ms
03-04 18:01:35.360   862   862 W System  : ClassLoader referenced unknown path: /system/priv-app/ExtServices/lib/arm
03-04 18:01:35.386   230   629 I MediaPlayerService: MediaPlayerService::getOMX
03-04 18:01:35.388   492   886 I OMXClient: MuxOMX ctor
03-04 18:01:35.389   226   641 I OMXMaster: makeComponentInstance(OMX.google.vorbis.decoder) in mediacodec process
03-04 18:01:35.487   492   507 W art     : Long monitor contention with owner main (492) at void com.android.server.pm.UserManagerService$MainHandler.handleMessage(android.os.Message)(UserManagerService.java:3290) waiters=1 in java.util.List com.android.server.pm.PackageManagerService.queryIntentServicesInternal(android.content.Intent, java.lang.String, int, int) for 305ms
03-04 18:01:35.487   492   667 W art     : Long monitor contention with owner main (492) at void com.android.server.pm.UserManagerService$MainHandler.handleMessage(android.os.Message)(UserManagerService.java:3290) waiters=2 in java.util.List com.android.server.pm.PackageManagerService.queryIntentActivitiesInternal(android.content.Intent, java.lang.String, int, int) for 293ms
03-04 18:01:35.488   492   505 W art     : Long monitor contention with owner main (492) at void com.android.server.pm.UserManagerService$MainHandler.handleMessage(android.os.Message)(UserManagerService.java:3290) waiters=3 in int com.android.server.pm.PackageManagerService.checkUidPermission(java.lang.String, int) for 246ms
03-04 18:01:35.493   492   551 W art     : Long monitor contention with owner MountService (529) at int com.android.server.am.ActivityManagerService.broadcastIntent(android.app.IApplicationThread, android.content.Intent, java.lang.String, android.content.IIntentReceiver, int, java.lang.String, android.os.Bundle, java.lang.String[], int, android.os.Bundle, boolean, boolean, int)(ActivityManagerService.java:18504) waiters=0 in android.app.IActivityManager$ContentProviderHolder com.android.server.am.ActivityManagerService.getContentProviderImpl(android.app.IApplicationThread, java.lang.String, android.os.IBinder, boolean, int) for 291ms
03-04 18:01:35.520   672   672 I Telephony: TtyManager: updateUiTtyMode -1 -> 0
03-04 18:01:35.523   492   507 I SELinux : SELinux: Loaded file_contexts contexts from /file_contexts.bin.
03-04 18:01:35.538   492   551 I ActivityManager: Start proc 890:com.android.providers.calendar/u0a2 for content provider com.android.providers.calendar/.CalendarProvider2
03-04 18:01:35.558   492   507 V BackupManagerService: No ancestral data
03-04 18:01:35.636   492   667 I ActivityManager: Start proc 903:com.android.deskclock/u0a36 for broadcast com.android.deskclock/.AlarmInitReceiver
03-04 18:01:35.664   492   507 V BackupManagerService: Starting with transport android/com.android.internal.backup.LocalTransport
03-04 18:01:35.664   492   507 V BackupManagerService: Found transports: 1
03-04 18:01:35.677   492   507 I BackupManagerService: Backup enabled => false
03-04 18:01:35.702   492   492 V BackupManagerService: Connected to transport ComponentInfo{android/com.android.internal.backup.LocalTransportService}
03-04 18:01:35.703   492   492 V BackupManagerService: Registering transport android/com.android.internal.backup.LocalTransportService::android/com.android.internal.backup.LocalTransport = android.app.backup.BackupTransport$TransportImpl@e0bf70c
03-04 18:01:35.710   492   506 I UsageStatsDatabase: Time changed by +17594d18h0m52s880ms. files deleted: 0 files moved: 4
03-04 18:01:35.719   672   672 D PhoneSwitcherNetworkRequstListener: got request NetworkRequest [ REQUEST id=1, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VPN] ] with score 110
03-04 18:01:35.722   672   672 D TelephonyDebugService: TelephonyDebugService()
03-04 18:01:35.732   672   672 D CarrierConfigLoader: mHandler: 12 phoneId: 0
03-04 18:01:35.735   560   560 I InputAttributes: InputType.TYPE_NULL is specified
03-04 18:01:35.736   890   890 W System  : ClassLoader referenced unknown path: /system/priv-app/CalendarProvider/lib/arm
03-04 18:01:35.787   672   672 E PhoneInterfaceManager: [PhoneIntfMgr] getIccId: No UICC
03-04 18:01:35.812   492   889 V KeyValueBackupJob: Scheduling k/v pass in 246 minutes
03-04 18:01:35.817   492   506 I UsageStatsService: User[0] Rollover scheduled @ 2018-03-05 18:01:25(1520272885127)
03-04 18:01:35.879   903   903 W System  : ClassLoader referenced unknown path: /system/app/DeskClock/lib/arm
03-04 18:01:35.932   492   579 W Telecom : : registerPhoneAccount not allowed on non-voice capable device.: TSI.rPA@AAM
03-04 18:01:35.933   492   507 W VoiceInteractionManagerService: no available voice interaction services found for user 0
03-04 18:01:35.933   492   507 W VoiceInteractionManagerService: no available voice recognition services found for user 0
03-04 18:01:35.935   492   507 I ActivityManager: Loading recents for user 0 into memory.
03-04 18:01:35.935   672   672 I Telephony: AccountEntry: Registered phoneAccount: [[ ] PhoneAccount: ComponentInfo{com.android.phone/com.android.services.telephony.TelephonyConnectionService}, [e0184adedf913b076626646d3f52c3b49c39ad6d], UserHandle{0} Capabilities: CallProvider MultiUser PlaceEmerg SimSub  Schemes: tel voicemail  Extras: null GroupId: [da39a3ee5e6b4b0d3255bfef95601890afd80709]] with handle: ComponentInfo{com.android.phone/com.android.services.telephony.TelephonyConnectionService}, [e0184adedf913b076626646d3f52c3b49c39ad6d], UserHandle{0}
03-04 18:01:35.944   672   672 I Telephony: PstnIncomingCallNotifier: Registering: Handler (com.android.internal.telephony.GsmCdmaPhone) {424cf35}
03-04 18:01:35.977   672   672 E PhoneInterfaceManager: [PhoneIntfMgr] getIccId: No UICC
03-04 18:01:35.984   492   507 D ActivityManager: Sending BOOT_COMPLETE user #0
03-04 18:01:36.010   492   505 W Telecom : : registerPhoneAccount not allowed on non-voice capable device.: TSI.rPA@AAY
03-04 18:01:36.022   686   686 D FallbackHome: User unlocked and real home found; let's go!
03-04 18:01:36.051   672   672 D CarrierSvcBindHelper: Received android.intent.action.USER_UNLOCKED
03-04 18:01:36.053   672   672 E PhoneInterfaceManager: [PhoneIntfMgr] getCarrierPackageNamesForIntent: No UICC
03-04 18:01:36.053   672   672 D CarrierSvcBindHelper: No carrier app for: 0
03-04 18:01:36.062   492   504 I ActivityManager: START u0 {act=android.intent.action.MAIN cat=[android.intent.category.HOME] flg=0x10000100 cmp=com.android.launcher/com.android.launcher2.Launcher} from uid 0 on display 0
03-04 18:01:36.082   903   903 W art     : Before Android 4.1, method android.graphics.PorterDuffColorFilter android.support.graphics.drawable.VectorDrawableCompat.updateTintFilter(android.graphics.PorterDuffColorFilter, android.content.res.ColorStateList, android.graphics.PorterDuff$Mode) would have incorrectly overridden the package-private method in android.graphics.drawable.Drawable
03-04 18:01:36.154   492   545 D NetworkNotificationManager: clearNotification id=100
03-04 18:01:36.155   492   545 D ConnectivityService: NetworkAgentInfo [Ethernet () - 100] validation passed
03-04 18:01:36.160   492   504 W ActivityManager: Slow operation: 57ms so far, now at startProcess: returned from zygote!
03-04 18:01:36.160   492   504 W ActivityManager: Slow operation: 58ms so far, now at startProcess: done updating battery stats
03-04 18:01:36.161   492   504 W ActivityManager: Slow operation: 58ms so far, now at startProcess: building log message
03-04 18:01:36.161   492   504 I ActivityManager: Start proc 931:com.android.launcher/u0a11 for activity com.android.launcher/com.android.launcher2.Launcher
03-04 18:01:36.161   492   504 W ActivityManager: Slow operation: 58ms so far, now at startProcess: starting to update pids map
03-04 18:01:36.161   492   504 W ActivityManager: Slow operation: 59ms so far, now at startProcess: done updating pids map
03-04 18:01:36.161   492   504 W ActivityManager: Slow operation: 60ms so far, now at startProcess: done starting proc!
03-04 18:01:36.175   492   502 W art     : Suspending all threads took: 9.338ms
03-04 18:01:36.221   492   502 I art     : Background sticky concurrent mark sweep GC freed 29014(1748KB) AllocSpace objects, 9(180KB) LOS objects, 28% free, 5MB/7MB, paused 16.978ms total 157.336ms
03-04 18:01:36.260   890   890 I CalendarProvider2: Created com.android.providers.calendar.CalendarAlarmManager@43c725f(com.android.providers.calendar.CalendarProvider2@d0fd4ac)
03-04 18:01:36.407   492   762 W ActivityManager: Slow operation: 65ms so far, now at startProcess: returned from zygote!
03-04 18:01:36.407   492   762 W ActivityManager: Slow operation: 65ms so far, now at startProcess: done updating battery stats
03-04 18:01:36.408   492   762 W ActivityManager: Slow operation: 65ms so far, now at startProcess: building log message
03-04 18:01:36.408   492   762 I ActivityManager: Start proc 947:com.android.keychain/1000 for service com.android.keychain/.KeyChainService
03-04 18:01:36.408   492   762 W ActivityManager: Slow operation: 65ms so far, now at startProcess: starting to update pids map
03-04 18:01:36.408   492   762 W ActivityManager: Slow operation: 66ms so far, now at startProcess: done updating pids map
03-04 18:01:36.408   492   762 W ActivityManager: Slow operation: 70ms so far, now at startProcess: done starting proc!
03-04 18:01:36.511   931   931 W System  : ClassLoader referenced unknown path: /system/priv-app/Launcher2/lib/arm
03-04 18:01:36.531   947   947 W System  : ClassLoader referenced unknown path: /system/app/KeyChain/lib/arm
03-04 18:01:36.697   492   492 I AccountManagerService: User 0 is unlocked - opening CE database
03-04 18:01:36.699   492   889 I BackupManagerService: Found stale backup journal, scheduling
03-04 18:01:36.702   492   506 I ActivityManager: Start proc 964:com.android.printspooler/u0a49 for service com.android.printspooler/.model.PrintSpoolerService
03-04 18:01:36.846   903   903 I AlarmClock: AlarmInitReceiver android.intent.action.TIME_SET
03-04 18:01:37.161   492   667 W art     : Long monitor contention with owner main (492) at boolean java.io.UnixFileSystem.checkAccess0(java.io.File, int)(UnixFileSystem.java:-2) waiters=0 in com.android.server.accounts.AccountManagerService$UserAccounts com.android.server.accounts.AccountManagerService.getUserAccounts(int) for 695ms
03-04 18:01:37.807   560   560 I LatinIME: Timeout waiting for dictionary load
03-04 18:01:37.883   492   537 D WIFI    : Registering NetworkFactory
03-04 18:01:37.883   492   537 D WIFI_UT : Registering NetworkFactory
03-04 18:01:37.884   492   545 D ConnectivityService: Got NetworkFactory Messenger for WIFI
03-04 18:01:37.884   492   545 D ConnectivityService: Got NetworkFactory Messenger for WIFI_UT
03-04 18:01:37.885   492   537 D WIFI    : got request NetworkRequest [ REQUEST id=1, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VPN] ] with score 150
03-04 18:01:37.885   492   537 D WIFI_UT : got request NetworkRequest [ REQUEST id=1, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VPN] ] with score 150
03-04 18:01:37.885   903   983 V AlarmClock: AlarmInitReceiver finished
03-04 18:01:37.894   903   903 I AlarmClock: AlarmInitReceiver android.intent.action.LOCKED_BOOT_COMPLETED
03-04 18:01:38.098   903   903 D Events  : [Stopwatch] [Reset] [Reboot]
03-04 18:01:38.249   492   579 W ActivityManager: Slow operation: 54ms so far, now at startProcess: returned from zygote!
03-04 18:01:38.249   492   579 W ActivityManager: Slow operation: 55ms so far, now at startProcess: done updating battery stats
03-04 18:01:38.250   492   579 W ActivityManager: Slow operation: 55ms so far, now at startProcess: building log message
03-04 18:01:38.250   492   579 I ActivityManager: Start proc 988:android.process.media/u0a7 for broadcast com.android.providers.downloads/.DownloadReceiver
03-04 18:01:38.250   492   579 W ActivityManager: Slow operation: 56ms so far, now at startProcess: starting to update pids map
03-04 18:01:38.250   492   579 W ActivityManager: Slow operation: 56ms so far, now at startProcess: done updating pids map
03-04 18:01:38.250   492   579 W ActivityManager: Slow operation: 56ms so far, now at startProcess: done starting proc!
03-04 18:01:38.300   903   983 V AlarmClock: AlarmInitReceiver finished
03-04 18:01:38.575   988   988 W System  : ClassLoader referenced unknown path: /system/priv-app/DownloadProvider/lib/arm
03-04 18:01:38.699   890   890 I CalendarProvider2: Sending notification intent: Intent { act=android.intent.action.PROVIDER_CHANGED dat=content://com.android.calendar flg=0x20000000 }
03-04 18:01:38.701   890   890 W ContentResolver: Failed to get type for: content://com.android.calendar (Unknown URL content://com.android.calendar)
03-04 18:01:38.762   931   931 I imx6.gralloc: open gpu gralloc module!
03-04 18:01:38.806   574   574 W KeyguardUpdateMonitor: invalid subId in handleServiceStateChange()
03-04 18:01:38.821   988   988 W System  : ClassLoader referenced unknown path: /system/priv-app/MediaProvider/lib/arm
03-04 18:01:38.827   988   988 D ApplicationLoaders: ignored Vulkan layer search path /system/priv-app/MediaProvider/lib/arm:/system/priv-app/MediaProvider/MediaProvider.apk!/lib/armeabi-v7a:/system/lib:/vendor/lib for namespace 0xaa611090
03-04 18:01:38.847   574   574 W KeyguardUpdateMonitor: invalid subId in handleSimStateChange()
03-04 18:01:38.886   931  1008 I OpenGLRenderer: Initialized EGL, version 1.4
03-04 18:01:38.886   931  1008 D OpenGLRenderer: Swap behavior 2
03-04 18:01:39.205   492   502 I art     : Background partial concurrent mark sweep GC freed 16515(1578KB) AllocSpace objects, 12(452KB) LOS objects, 33% free, 5MB/7MB, paused 2.056ms total 143.186ms
03-04 18:01:39.389   492   514 I ActivityManager: Displayed com.android.launcher/com.android.launcher2.Launcher: +3s288ms
03-04 18:01:39.427   988   988 D MediaScannerReceiver: action: android.intent.action.MEDIA_MOUNTED path: /storage/emulated/0
03-04 18:01:39.456   931   931 W System  : ClassLoader referenced unknown path: 
03-04 18:01:39.457   931   931 W System  : ClassLoader referenced unknown path: /system/app/DeskClock/lib/arm
03-04 18:01:39.459   931   931 D ApplicationLoaders: ignored Vulkan layer search path /system/app/DeskClock/lib/arm:/system/lib:/vendor/lib for namespace 0xaa611090
03-04 18:01:39.661   492  1019 I RecoverySystem: No recovery log file
03-04 18:01:39.670   672   672 D CarrierConfigLoader: mHandler: 13 phoneId: 0
03-04 18:01:39.671   672   672 D CarrierConfigLoader: mHandler: 7 phoneId: 0
03-04 18:01:39.675   672   672 E CarrierConfigLoader: Failed to get package version for: com.android.carrierconfig
03-04 18:01:39.675   672   672 D CarrierConfigLoader: Binding to com.android.carrierconfig for phone 0
03-04 18:01:39.686   492  1019 I BootReceiver: Copying audit failures to DropBox
03-04 18:01:39.687   492  1019 I BootReceiver: Checking for fsck errors
03-04 18:01:39.707   492   579 I ActivityManager: Start proc 1021:com.android.calendar/u0a30 for broadcast com.android.calendar/.alerts.AlertReceiver
03-04 18:01:39.714   492   504 W ActivityManager: Unable to start service Intent { act=android.service.carrier.CarrierService pkg=com.android.carrierconfig } U=0: not found
03-04 18:01:39.755   492   492 I Telecom : PhoneAccountRegistrar: SimCallManager queried, returning: null: TSI.gSCMFU@AAg
03-04 18:01:39.847  1021  1021 W System  : ClassLoader referenced unknown path: /system/app/Calendar/lib/arm
03-04 18:01:39.914   988  1017 V MediaScanner: pruneDeadThumbnailFiles... android.content.ContentProviderClient$CursorWrapperInner@53a6f62
03-04 18:01:39.917   988  1017 V MediaScanner: /pruneDeadThumbnailFiles... android.content.ContentProviderClient$CursorWrapperInner@53a6f62
03-04 18:01:39.952  1021  1021 D ExtensionsFactory: No custom extensions.
03-04 18:01:39.973  1021  1021 D AlertReceiver: onReceive: a=android.intent.action.BOOT_COMPLETED Intent { act=android.intent.action.BOOT_COMPLETED flg=0x9000010 cmp=com.android.calendar/.alerts.AlertReceiver (has extras) }
03-04 18:01:39.984   903   903 I AlarmClock: AlarmInitReceiver android.intent.action.BOOT_COMPLETED
03-04 18:01:40.139   931  1008 W OpenGLRenderer: Incorrectly called buildLayer on View: ShortcutAndWidgetContainer, destroying layer...
03-04 18:01:40.409  1021  1040 D AlertService: 0 Action = android.intent.action.BOOT_COMPLETED
03-04 18:01:40.417   903   983 V AlarmClock: AlarmInitReceiver finished
03-04 18:01:40.418  1021  1040 D AlertService: Scheduling next alarm with AlarmScheduler. sEventReminderReceived: null
03-04 18:01:40.434   492   621 I ActivityManager: Start proc 1043:com.android.email/u0a38 for broadcast com.android.email/.service.EmailBroadcastReceiver
03-04 18:01:40.775  1021  1040 D AlarmScheduler: No events found starting within 1 week.
03-04 18:01:41.223  1043  1043 W System  : ClassLoader referenced unknown path: /system/app/Email/lib/arm
03-04 18:01:41.562   492   504 W ActivityManager: Unable to start service Intent { act=com.android.email.EXCHANGE_INTENT pkg=com.android.exchange } U=0: not found
03-04 18:01:41.575  1043  1061 D ActivityThread: Loading provider com.android.email.provider;com.android.email.notifier: com.android.email.provider.EmailProvider
03-04 18:01:41.578   492   667 W ActivityManager: Unable to start service Intent { act=com.android.email.EXCHANGE_INTENT pkg=com.android.exchange } U=0: not found
03-04 18:01:41.585  1043  1062 D ActivityThread: Loading provider com.android.email.provider;com.android.email.notifier: com.android.email.provider.EmailProvider
03-04 18:01:41.586  1043  1063 D ActivityThread: Loading provider com.android.email.provider;com.android.email.notifier: com.android.email.provider.EmailProvider
03-04 18:01:41.593   492   505 W ActivityManager: Unable to start service Intent { act=com.android.email.EXCHANGE_INTENT pkg=com.android.exchange } U=0: not found
03-04 18:01:41.594   492   579 W ActivityManager: Unable to start service Intent { act=com.android.email.EXCHANGE_INTENT pkg=com.android.exchange } U=0: not found
03-04 18:01:41.655   492   505 W ActivityManager: Unable to start service Intent { cmp=com.android.email/.service.AttachmentService } U=0: not found
03-04 18:01:41.658   492   667 W ActivityManager: Unable to start service Intent { cmp=com.android.email/.service.AttachmentService } U=0: not found
03-04 18:01:41.660   492   505 W ActivityManager: Unable to start service Intent { act=com.android.email.EXCHANGE_INTENT pkg=com.android.exchange } U=0: not found
03-04 18:01:41.672   492   505 W ActivityManager: Unable to start service Intent { act=com.android.email.EXCHANGE_INTENT pkg=com.android.exchange } U=0: not found
03-04 18:01:41.684   492   621 W ActivityManager: Unable to start service Intent { cmp=com.android.email/.service.AttachmentService } U=0: not found
03-04 18:01:41.686   560   560 I SystemBroadcastReceiver: Boot has been completed
03-04 18:01:41.688   560   560 I SystemBroadcastReceiver: toggleAppIcon() : FLAG_SYSTEM = true
03-04 18:01:41.696  1043  1068 I Email   : Observing account changes for notifications
03-04 18:01:41.700   492   667 W ActivityManager: Unable to start service Intent { act=com.android.email.EXCHANGE_INTENT pkg=com.android.exchange } U=0: not found
03-04 18:01:41.701   492   504 W ActivityManager: Unable to start service Intent { cmp=com.android.email/.service.AttachmentService } U=0: not found
03-04 18:01:41.705   492   505 W ActivityManager: Unable to start service Intent { act=com.android.email.EXCHANGE_INTENT pkg=com.android.exchange } U=0: not found
03-04 18:01:41.712  1043  1043 E ActivityThread: Service com.android.email.service.EmailBroadcastProcessorService has leaked ServiceConnection com.android.emailcommon.service.ServiceProxy$ProxyConnection@3094f74 that was originally bound here
03-04 18:01:41.712  1043  1043 E ActivityThread: android.app.ServiceConnectionLeaked: Service com.android.email.service.EmailBroadcastProcessorService has leaked ServiceConnection com.android.emailcommon.service.ServiceProxy$ProxyConnection@3094f74 that was originally bound here
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at android.app.LoadedApk$ServiceDispatcher.<init>(LoadedApk.java:1336)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at android.app.LoadedApk.getServiceDispatcher(LoadedApk.java:1231)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at android.app.ContextImpl.bindServiceCommon(ContextImpl.java:1450)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at android.app.ContextImpl.bindService(ContextImpl.java:1422)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at android.content.ContextWrapper.bindService(ContextWrapper.java:636)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at com.android.emailcommon.service.ServiceProxy.setTask(ServiceProxy.java:181)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at com.android.emailcommon.service.ServiceProxy.test(ServiceProxy.java:224)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at com.android.email.service.EmailServiceUtils.isServiceAvailable(EmailServiceUtils.java:160)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at com.android.email.provider.AccountReconciler.reconcileAccountsInternal(AccountReconciler.java:171)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at com.android.email.provider.AccountReconciler.reconcileAccounts(AccountReconciler.java:115)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at com.android.email.service.EmailBroadcastProcessorService.reconcileAndStartServices(EmailBroadcastProcessorService.java:305)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at com.android.email.service.EmailBroadcastProcessorService.onBootCompleted(EmailBroadcastProcessorService.java:295)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at com.android.email.service.EmailBroadcastProcessorService.onHandleIntent(EmailBroadcastProcessorService.java:130)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at android.app.IntentService$ServiceHandler.handleMessage(IntentService.java:68)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at android.os.Handler.dispatchMessage(Handler.java:102)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at android.os.Looper.loop(Looper.java:154)
03-04 18:01:41.712  1043  1043 E ActivityThread: 	at android.os.HandlerThread.run(HandlerThread.java:61)
03-04 18:01:41.712   492   667 W ActivityManager: Unbind failed: could not find connection for android.os.BinderProxy@f0c8790
03-04 18:01:41.735   492   621 I ActivityManager: Start proc 1069:com.android.managedprovisioning/u0a12 for broadcast com.android.managedprovisioning/.BootReminder
03-04 18:01:41.736   492   505 W ActivityManager: Unable to start service Intent { act=com.android.email.EXCHANGE_INTENT pkg=com.android.exchange } U=0: not found
03-04 18:01:41.752   492   667 W ActivityManager: Unable to start service Intent { act=com.android.email.EXCHANGE_INTENT pkg=com.android.exchange } U=0: not found
03-04 18:01:41.805  1069  1069 W System  : ClassLoader referenced unknown path: /system/priv-app/ManagedProvisioning/lib/arm
03-04 18:01:41.872   492   667 I ActivityManager: Start proc 1084:com.android.onetimeinitializer/u0a14 for broadcast com.android.onetimeinitializer/.OneTimeInitializerReceiver
03-04 18:01:41.930  1084  1084 W System  : ClassLoader referenced unknown path: /system/priv-app/OneTimeInitializer/lib/arm
03-04 18:01:41.959  1084  1084 V OneTimeInitializerRece: OneTimeInitializerReceiver.onReceive
03-04 18:01:41.983   672   672 V VvmBootCompletedRcvr: processing subId list
03-04 18:01:42.054  1021  1021 D AlertReceiver: onReceive: a=android.intent.action.PROVIDER_CHANGED Intent { act=android.intent.action.PROVIDER_CHANGED dat=content://com.android.calendar flg=0x20000010 cmp=com.android.calendar/.alerts.AlertReceiver }
03-04 18:01:42.063  1021  1103 D AlertService: 0 Action = android.intent.action.PROVIDER_CHANGED
03-04 18:01:42.080   672   672 I VvmSimChangeReceiver: Received SIM change for invalid subscription id.
03-04 18:01:42.635   988  1102 W MediaScanner: Error opening directory '/oem/media/', skipping: No such file or directory.
03-04 18:01:43.823   988  1102 V MediaScanner: pruneDeadThumbnailFiles... android.content.ContentProviderClient$CursorWrapperInner@e9fc437
03-04 18:01:43.824   988  1102 V MediaScanner: /pruneDeadThumbnailFiles... android.content.ContentProviderClient$CursorWrapperInner@e9fc437
03-04 18:01:47.108  1021  1103 I GlobalDismissManager: no sender configured
03-04 18:01:47.109  1021  1103 D AlertService: Beginning updateAlertNotification
03-04 18:01:47.124  1021  1103 D AlertService: No fired or scheduled alerts
03-04 18:01:47.134  1021  1103 D AlertService: Scheduling next alarm with AlarmScheduler. sEventReminderReceived: null
03-04 18:01:47.148  1021  1103 D AlarmScheduler: No events found starting within 1 week.
03-04 18:01:55.421   492   507 I ActivityManager: Waited long enough for: ServiceRecord{9775242 u0 com.android.calendar/.alerts.InitAlarmsService}
03-04 18:02:10.458  1021  1042 D InitAlarmsService: Clearing and rescheduling alarms.
```