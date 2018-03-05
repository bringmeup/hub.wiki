Short status:
- nothing shows up
- no +12V on backlight supply
- userspace is 'sort-of' happy

This is what I currently have on kernel-side:
```
$ adb shell dmesg | ack "lcd|lvds|ldb|backlight|pwm"
lvds_backlight_supply: supplied by lvds_enable
lvds_backlight_enable: supplied by lvds_backlight_supply
ldb 2000000.aips-bus:ldb@020e0008: split mode
ldb 2000000.aips-bus:ldb@020e0008: split mode or dual mode, ignoring second output
mxc_sdc_fb fb@0: registered mxc display driver ldb
ldb 2000000.aips-bus:ldb@020e0008: failed(-22) to set parent of ldb_di0 to pll2_pfd0_352m
pwm-clock: probe of mipi_mclk failed with error -16
ueventd: Coldboot took 0.27s.
ldb 2000000.aips-bus:ldb@020e0008: failed(-22) to set parent of ldb_di0 to pll2_pfd0_352m
```
I think that ldb_di0 is not required, we use both of them in 'split mode', but I am not sure

And from userspace:
```
01-01 00:00:05.516   215   215 I SurfaceFlinger: SurfaceFlinger is starting
01-01 00:00:05.516   215   215 I SurfaceFlinger: SurfaceFlinger's main thread ready to run. Initializing graphics H/W...
01-01 00:00:06.877   215   215 I imx6.gralloc: open gpu gralloc module!
01-01 00:00:06.882   215   215 I imx6.gralloc: fb_device_open dispid:0, fb:0
01-01 00:00:06.986   215   215 I imx6.gralloc: 16bpp setting of Framebuffer with RGB565 format!
01-01 00:00:06.986   215   215 W imx6.gralloc: using (fd=12)
01-01 00:00:06.986   215   215 W imx6.gralloc: id           = DISP3 BG - DI1
01-01 00:00:06.986   215   215 W imx6.gralloc: xres         = 1920 px
01-01 00:00:06.986   215   215 W imx6.gralloc: yres         = 1080 px
01-01 00:00:06.986   215   215 W imx6.gralloc: xres_virtual = 1920 px
01-01 00:00:06.986   215   215 W imx6.gralloc: yres_virtual = 3264 px
01-01 00:00:06.986   215   215 W imx6.gralloc: bpp          = 16
01-01 00:00:06.986   215   215 W imx6.gralloc: r            = 11:5
01-01 00:00:06.986   215   215 W imx6.gralloc: g            =  5:6
01-01 00:00:06.986   215   215 W imx6.gralloc: b            =  0:5
01-01 00:00:06.986   215   215 W imx6.gralloc: width        = 305 mm (159.895081 dpi)
01-01 00:00:06.986   215   215 W imx6.gralloc: height       = 171 mm (160.421051 dpi)
01-01 00:00:06.986   215   215 W imx6.gralloc: refresh rate = 60.00 Hz
01-01 00:00:07.013   215   215 I FslHwcomposer: using fsl hwc!!!
01-01 00:00:07.013   215   215 I FslHwcomposer: hwc_device_open,579
01-01 00:00:07.013   215   215 I FslHwcomposer: using fsl hwc!
01-01 00:00:07.014   215   215 I FslHwcomposer: fb0 is ldb
01-01 00:00:07.014   215   215 I FslHwcomposer:  device
01-01 00:00:07.014   215   215 I FslHwcomposer: fb1 is overlay device
01-01 00:00:07.014   215   215 W FslHwcomposer: open /sys/class/graphics/fb2 failed
01-01 00:00:07.014   215   215 W FslHwcomposer: open /sys/class/graphics/fb3 failed
01-01 00:00:07.014   215   215 W FslHwcomposer: open /sys/class/graphics/fb4 failed
01-01 00:00:07.014   215   215 W FslHwcomposer: open /sys/class/graphics/fb5 failed
01-01 00:00:07.015   215   215 I FslHwcomposer: hwcomposer: open framebuffer fb0
01-01 00:00:07.015   215   215 I imx6.gralloc: fb_device_open dispid:0, fb:0
01-01 00:00:07.015   215   215 I imx6.gralloc: display already initialized...
01-01 00:00:07.015   215   215 I FslHwcomposer: hwc_device_open,426
01-01 00:00:07.015   215   215 I SurfaceFlinger: Using composer version 1.3
01-01 00:00:07.016   215   215 E FslHwcomposer: unknown display attribute 6
01-01 00:00:07.016   215   215 W SurfaceFlinger: no suitable EGLConfig found, trying a simpler query
01-01 00:00:07.016   215   215 I SurfaceFlinger: EGL information:
01-01 00:00:07.016   215   215 I SurfaceFlinger: vendor    : Android
01-01 00:00:07.016   215   215 I SurfaceFlinger: version   : 1.4 Android META-EGL
01-01 00:00:07.016   215   215 I SurfaceFlinger: extensions: EGL_KHR_get_all_proc_addresses EGL_ANDROID_presentation_time EGL_KHR_swap_buffers_with_damage EGL_ANDROID_create_native_client_buffer EGL_ANDROID_front_buffer_auto_refresh EGL_KHR_image EGL_KHR_image_base EGL_KHR_image_pixmap EGL_KHR_lock_surface EGL_KHR_gl_texture_2D_image EGL_KHR_gl_texture_cubemap_image EGL_KHR_gl_renderbuffer_image EGL_KHR_reusable_sync EGL_KHR_fence_sync EGL_KHR_create_context EGL_KHR_surfaceless_context EGL_EXT_create_context_robustness EGL_ANDROID_image_native_buffer EGL_KHR_wait_sync EGL_ANDROID_recordable EGL_EXT_buffer_age 
01-01 00:00:07.016   215   215 I SurfaceFlinger: Client API: OpenGL_ES
01-01 00:00:07.016   215   215 I SurfaceFlinger: EGLSurface: 5-6-5-0, config=0x1
01-01 00:00:07.064   215   215 I SurfaceFlinger: OpenGL ES informations:
01-01 00:00:07.064   215   215 I SurfaceFlinger: vendor    : Vivante Corporation
01-01 00:00:07.064   215   215 I SurfaceFlinger: renderer  : Vivante GC2000+
01-01 00:00:07.064   215   215 I SurfaceFlinger: version   : OpenGL ES 3.1 V6.2.0.p2.79565
01-01 00:00:07.064   215   215 I SurfaceFlinger: extensions: GL_EXT_debug_marker GL_OES_vertex_type_10_10_10_2 GL_OES_vertex_half_float GL_OES_element_index_uint GL_OES_mapbuffer GL_OES_vertex_array_object GL_OES_compressed_ETC1_RGB8_texture GL_OES_compressed_paletted_texture GL_OES_texture_npot GL_OES_rgb8_rgba8 GL_OES_depth_texture GL_OES_depth_texture_cube_map GL_OES_depth24 GL_OES_depth32 GL_OES_packed_depth_stencil GL_OES_fbo_render_mipmap GL_OES_get_program_binary GL_OES_fragment_precision_high GL_OES_standard_derivatives GL_OES_EGL_image GL_OES_EGL_image_external GL_OES_EGL_sync GL_OES_texture_stencil8 GL_OES_shader_image_atomic GL_OES_texture_storage_multisample_2d_array GL_OES_required_internalformat GL_OES_surfaceless_context GL_OES_texture_half_float GL_OES_texture_float GL_KHR_texture_compression_astc_ldr GL_KHR_blend_equation_advanced GL_KHR_debug GL_KHR_robustness GL_EXT_texture_type_2_10_10_10_REV GL_EXT_texture_filter_anisotropic GL_EXT_texture_format_BGRA8888 GL_EXT_read_format_bgra GL_EXT_multi_draw_arrays GL_EXT_frag_depth GL_EXT_discard
01-01 00:00:07.064   215   215 I SurfaceFlinger: GL_MAX_TEXTURE_SIZE = 8192
01-01 00:00:07.064   215   215 I SurfaceFlinger: GL_MAX_VIEWPORT_DIMS = 8192
01-01 00:00:07.069   215   215 I imx6.gralloc: fb_device_open dispid:0, fb:0
01-01 00:00:07.069   215   215 I imx6.gralloc: display already initialized...
01-01 00:00:07.417   215   215 D SurfaceFlinger: shader cache generated - 24 shaders in 344.306671 ms
01-01 00:00:07.426   215   215 D SurfaceFlinger: Set power mode=2, type=0 flinger=0xaa1b2000
01-01 00:00:07.452   215   215 I FslHwcomposer: prepare: targetHandle is null
01-01 00:00:09.204   332   400 I imx6.gralloc: open gpu gralloc module!
01-01 00:00:20.686   490   490 I lights  : found backlight under /sys/class/backlight/backlight_lvds
01-01 00:00:20.686   490   490 I lights  : max backlight file is /sys/class/backlight/backlight_lvds/max_brightness
01-01 00:00:20.686   490   490 I lights  : backlight brightness file is /sys/class/backlight/backlight_lvds/brightness
01-01 00:00:20.686   490   490 I SystemServiceManager: Starting com.android.server.display.DisplayManagerService
01-01 00:00:20.696   490   512 I DisplayManagerService: Display device added: DisplayDeviceInfo{"Built-in Screen": uniqueId="local:0", 1920 x 1080, modeId 1, defaultModeId 1, supportedModes [{id=1, width=1920, height=1080, fps=60.000004}], colorMode 0, supportedColorModes [0], HdrCapabilities android.view.Display$HdrCapabilities@a69d6308, density 160, 159.895 x 160.421 dpi, appVsyncOff 1000000, presDeadline 16666666, touch INTERNAL, rotation 0, type BUILT_IN, state UNKNOWN, FLAG_DEFAULT_DISPLAY, FLAG_ROTATES_WITH_CONTENT, FLAG_SECURE, FLAG_SUPPORTS_PROTECTED_BUFFERS}
01-01 00:00:20.697   215   215 D SurfaceFlinger: Set power mode=2, type=0 flinger=0xaa1b2000
01-01 00:00:20.697   215   215 D SurfaceFlinger: Screen type=0 is already mode=2
01-01 00:00:20.698   490   512 I DisplayManagerService: Display device changed state: "Built-in Screen", ON
01-01 00:00:30.254   490   512 I imx6.gralloc: open gpu gralloc module!
01-01 00:00:36.849   572   572 I imx6.gralloc: open gpu gralloc module!
01-01 00:00:37.788   683   683 I imx6.gralloc: open gpu gralloc module!
01-01 00:00:39.198   215   239 I SurfaceFlinger: Boot is finished (33689 ms)
03-05 23:22:02.832   920   920 I imx6.gralloc: open gpu gralloc module!
```
