# Patches

Patches applied on top of BASE.env. Each entry's `source` is a URL pinned to a
commit, or `armada` for original work; a URL source with no `notes` is verbatim.
`notes` explain modifications or important differences from linked upstream work.
A patch entry's `upstream` is `local` for an Armada-authored change, `unknown` when
no equivalent submission was found, or a permanent URL to the upstream submission.

- `patches/0002-qcom-dispcc-sm8550-Fix-disp_cc_mdss_mdp_clk_src.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0002-qcom-dispcc-sm8550-Fix-disp_cc_mdss_mdp_clk_src.patch
  upstream: unknown
- `patches/0004-drm-msm-a6xx-Enable-IFPC-on-Adreno-740.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0004-drm-msm-a6xx-Enable-IFPC-on-Adreno-740.patch
  upstream: unknown
- `patches/0010-msm-resource-cleanup.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/packages/linux/patches/7.0/0010-msm-resource-cleanup.patch
  upstream: unknown
  notes: Armada initialises cstate before the num_mixers reset it adds; the ROCKNIX version writes through an uninitialised pointer.
- `patches/0048-drm-msm-dsi-reparent-byte-pixel-src-to-xo-on-disable.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0048-drm-msm-dsi-reparent-byte-pixel-src-to-xo-on-disable.patch
  upstream: unknown
- `patches/0048b-drm-msm-dsi-fix-pll-init-in-bonded-mode.patch`
  source: armada
  upstream: local
- `patches/0049-drm-msm-dpu-panel-opt-in-8bpc-dither.patch`
  source: armada
  upstream: local
  notes: Armada wrote this patch; it has not been submitted upstream.
- `patches/0066-drm-msm-dpu-enable-inline-rotation.patch`
  source: https://github.com/ROCKNIX/distribution/blob/60bb58c1db053255b700f3953b72d619ec5aa85d/projects/ROCKNIX/devices/SM8550/patches/linux/0066-drm-msm-dpu-enable-sm8550-inline-rotation.patch
  upstream: unknown
  notes: Armada merged the ROCKNIX SM8550, SM8650 and SM8750 patches into one for the combined kernel, with one shared feature mask and rotation config.
- `patches/0068-drm-msm-dpu-lutdma-dspp-igc-gamut.patch`
  source: armada
  upstream: local
- `patches/0733-drm-msm-dpu-Fix-GAMMA-LUT-for-sm8750-related-DPUs.patch`
  source: https://git.kernel.org/next/linux-next/c/3389406e6a032b92c4770380c4aeec8dbf38cfae
  upstream: https://lore.kernel.org/r/20260930152645.22194-1-robin.clark@oss.qualcomm.com
  notes: Ported onto 0068's SM8750 DSPP block, which now lists GC next to its IGC and gamut; drops 0068's comment that SM8750 GC is a LUT bus block, since upstream drives it through the plain GC registers.
- `patches/0069-dt-bindings-display-msm-dpu-lutdma-reg.patch`
  source: armada
  upstream: local
- `patches/0070-arm64-dts-qcom-dpu-lutdma-reg.patch`
  source: armada
  upstream: local
- `patches/0076-drm-msm-dpu-expose-abgr-xbgr-2101010-on-planes.patch`
  source: armada
  upstream: local
- `patches/0077-drm-msm-dpu-plane-igc-3d-lut-color-pipelines.patch`
  source: armada
  upstream: local
- `patches/0077a-drm-atomic-duplicate-state-of-all-colorops.patch`
  source: https://lore.kernel.org/r/20260811171011.184964-4-mwen@igalia.com
  upstream: https://lore.kernel.org/r/20260811171011.184964-4-mwen@igalia.com
  notes: Patch 3 of the v4 series "drm/atomic: don't allow changes to inactive colorops & other fixes", taken alone; the patch 2 check it depends on isn't in this kernel. Keeps a plane's colorops across a suspend entered while gamescope was compositing.
- `patches/0077b-drm-msm-dpu-return-einval-when-no-sspp-is-free.patch`
  source: armada
  upstream: local
- `patches/0078-drm-msm-dpu-fix-vblank-timestamps-on-command-mode-panels.patch`
  source: armada
  upstream: local
- `patches/0078a-drm-msm-dpu-program-merge3d-for-command-mode.patch`
  source: https://github.com/RetroidPocket/linux/commit/b547718c91dbaf8fe27745afced8de00d1f7415b
  upstream: unknown
  notes: Unmodified Retroid fix that programs and flushes MERGE_3D for command-mode displays using two layer mixers. Required by the uncompressed 1280x960 Nova/Duo panel; otherwise DSI receives half a line and reports FIFO underflow.
- `patches/0016-rp5-smooth-brightness-adjustment.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0016-rp5-smooth-brightness-adjustment.patch
  upstream: unknown
  notes: Armada limited the ROCKNIX brightness change to SM8250 panels. A [related upstream proposal](https://lore.kernel.org/r/20260706180753.408753-1-kavansmith82@gmail.com) uses a different implementation.
- `patches/0028-drm-panel-Add-panel-driver-for-Chipone-ICNA35XX-base.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0028-drm-panel-Add-panel-driver-for-Chipone-ICNA35XX-base.patch
  upstream: https://lore.kernel.org/r/20260607-icna35xx-v4-2-64de514add34@gmail.com
  notes: The carried implementation differs from the linked upstream submission and is ported to Linux 7.2's managed DRM panel allocator.
- `patches/0051-gpu-panel-add-Pocket-ACE-panel-driver.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0051-gpu-panel-add-Pocket-ACE-panel-driver.patch
  upstream: unknown
  notes: Ported to Linux 7.2's managed DRM panel allocator.
- `patches/0052-gpu-panel-add-Pocket-DMG-panel-driver.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0052-gpu-panel-add-Pocket-DMG-panel-driver.patch
  upstream: unknown
  notes: Ported to Linux 7.2's managed DRM panel allocator.
- `patches/0055_Synaptics-TD4328-LCD-panel.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0055_Synaptics-TD4328-LCD-panel.patch
  upstream: https://lore.kernel.org/r/20240424-ayn-odin2-initial-v1-4-e0aa05c991fd@gmail.com
  notes: The carried implementation predates the linked upstream submission and is ported to Linux 7.2's managed DRM panel allocator.
- `patches/0056_Xm-Plus-XM91080G-panel.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0056_Xm-Plus-XM91080G-panel.patch
  upstream: unknown
  notes: Ported to Linux 7.2's managed DRM panel allocator.
- `patches/0057_DDIC-CH13726A-panel.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0057_DDIC-CH13726A-panel.patch
  upstream: unknown
  notes: Retains additional compatibles and the 120 ms sleep-out delay, using Linux 7.2's managed DRM panel allocator.
- `patches/0059-drm-panel-add-brightness-levels-helper.patch`
  source: armada
  upstream: not submitted
- `patches/0060-drm-panel-icna35xx-luminance-linear-backlight-scale.patch`
  source: armada
  upstream: not submitted
- `patches/0060a-drm-panel-icna35xx-add-mangmi-pocket-max.patch`
  source: https://github.com/ROCKNIX/distribution/blob/807c74fc46c124891d8aa9b57a68533d38e9a6b2/projects/ROCKNIX/devices/SM8250/patches/linux/0057_Chipone-ICNA35XX-panel.patch
  upstream: unknown
  notes: Ports the Pocket Max init sequence, four vendor modes and per-panel shutdown delays onto Armada's Linux 7.2 managed-panel driver while retaining Armada's luminance-linear backlight scale.
- `patches/0518-ROCKNIX-odin3-panel-frame-length-calibration.patch`
  source: https://github.com/ROCKNIX/distribution/blob/abfdcfb57ff42180a50fca60a2a150641608d57e/projects/ROCKNIX/devices/SM8750/patches/linux/0518-ROCKNIX-odin3-panel-frame-length-calibration.patch
  upstream: unknown
  notes: Context refreshed onto Armada's 0060 and 0060a; the code is unchanged.
- `patches/0518a-drm-panel-icna35xx-serialise-live-frame-length-writes.patch`
  source: armada
  upstream: local
- `patches/0518b-drm-panel-icna35xx-calibrate-the-ICNA3512-frame-length.patch`
  source: armada
  upstream: local
- `patches/0105-dt-bindings-display-panel-retroid-il97680a.patch`
  source: https://github.com/RetroidPocket/linux/commit/9bfe85be2179d03338d09b8900f3b1916999ef15
  upstream: not submitted
- `patches/0105a-drm-panel-retroid-il97680a.patch`
  source: https://github.com/JPyke3/linux/commit/c102403bfcfe545d34e7124630f60e56d090753b
  upstream: not submitted
- `patches/0108-drm-msm-dpu-send-the-flip-event-after-the-vblank-irq.patch`
  source: https://github.com/portare-ch/portareos/blob/be06100b6d127692ed99401d23980fc04888ae01/projects/PortareOS/devices/SM8550/patches/linux/1098-drm-msm-dpu-send-the-flip-event-after-the-vblank-irq.patch
  upstream: unknown
  notes: Companion flip-event ordering fix for AVR; refreshed offsets for Armada and added the source link to the patch header. Armada restricts the kickoff-count wait to encoders that receive the vblank irq: a bonded DSI slave never does, so on dual-DSI panels (AYANEO Pocket S 2K) every commit hit the 50 ms timeout.
- `patches/0109-drm-panel-il97680a-defer-display-enable.patch`
  source: armada
  upstream: local
- `patches/0062-gpu-drm-panel-add-wt0630-panel.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0062-gpu-drm-panel-add-wt0630-panel.patch
  upstream: https://lore.kernel.org/r/20260625-topic-sm8650-ayaneo-pocket-s2-r63419-v8-2-8570e692143e@linaro.org
  notes: Ported to Linux 7.2's managed DRM panel allocator.
- `patches/0063-gpu-drm-panel-add-wt0600-1k-panel.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0063-gpu-drm-panel-add-wt0600-1k-panel.patch
  notes: Standalone single-DSI driver for the 1080x1920 60Hz WT0600 panel (Pocket S 1K) from ROCKNIX PR #3007.
- `patches/0104-drm-panel-Add-Retroid-Pocket-6-panel.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0104-drm-panel-Add-Retroid-Pocket-6-panel.patch
  upstream: unknown
  notes: Ported to Linux 7.2's managed DRM panel allocator.
- `patches/0104a-drm-panel-visionox-vtdr6130-add-sm8250.patch`
  source: https://github.com/armada-os/armada/issues/327
  upstream: unknown
  notes: Adds support for Visionox VTDR6130 panel revisions found in the Retroid Pocket Flip 2, derived from the affected device's live Android device tree. Reuses the Pocket 6 initialization sequence and DSC configuration with the Flip 2 regulator supplies.
- `patches/0064_Mangmi-Air-Y-Pro-panel.patch`
  source: https://github.com/ROCKNIX/distribution/blob/807c74fc46c124891d8aa9b57a68533d38e9a6b2/projects/ROCKNIX/devices/SM8250/patches/linux/0064_Mangmi-Air-Y-Pro-panel.patch
  upstream: unknown
- `patches/0058_AYN-Odin2-Mini--backlight.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0058_AYN-Odin2-Mini--backlight.patch
  upstream: unknown
  notes: Armada refreshed only the Makefile context for Linux 7.1's backlight object list; driver behavior is unchanged.
- `patches/0060-backlight-sy7758-make-the-enable-gpio-optional.patch`
  source: armada
  upstream: local
  notes: The SY7758 driver itself is upstream since Linux 7.3; this keeps Armada's optional enable GPIO. The upstream binding still lists `enable-gpios` as required, which only affects dtbs_check for the Pocket DS.
- `patches/0054-regulator-add-sgm3804-i2c-regulator-for-panel-power-.patch`
  source: armada
  upstream: local
  notes: Armada adds compatibility for existing flat fixed-5-V nodes; child-regulator nodes use the Linux 7.2 upstream behavior unchanged.
- `patches/0056-backlight-aw99706-enable-hwen-before-chip-id-read.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0056-backlight-aw99706-enable-hwen-before-chip-id-read.patch
  upstream: unknown
- `patches/0057-backlight-aw99706-konkr-cfg7.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0057-backlight-aw99706-konkr-cfg7.patch
  upstream: unknown
- `patches/0066-regulator-add-qcom-pm8150l-lcdb.patch`
  source: https://github.com/ROCKNIX/distribution/blob/807c74fc46c124891d8aa9b57a68533d38e9a6b2/projects/ROCKNIX/devices/SM8250/patches/linux/0066-regulator-add-qcom-pm8150l-lcdb.patch
  upstream: unknown
- `patches/0015-touchscreen-edt-ft5x06-allow-to-override-input-name.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0015-touchscreen-edt-ft5x06-allow-to-override-input-name.patch
  upstream: https://lore.kernel.org/r/20260409-ft5x06-label-v1-1-21e8a9ae9a60@gmail.com
- `patches/0030-input-rmi4-add-reset-gpio.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0030-input-rmi4-add-reset-gpio.patch
  upstream: https://lore.kernel.org/r/20250210050220.634497-2-felix@kaechele.ca
- `patches/0032-rmi4-silence-spam-irq-errors.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0032-rmi4-silence-spam-irq-errors.patch
  upstream: unknown
- `patches/0053-add-hynitron-touchscreen.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0053-add-hynitron-touchscreen.patch.disabled
  upstream: unknown
  notes: Armada retains this disabled ROCKNIX driver for the Pocket DMG and refreshed only its Makefile context for Linux 7.1's Himax entry; driver behavior is unchanged.
- `patches/0053a-input-hynitron-port-to-gpiod.patch`
  source: armada
  upstream: local
  notes: Armada added this follow-up because Linux 7.1 removed the legacy OF GPIO-number API; it ports the retained Hynitron driver to GPIO descriptors.
- `patches/0053b-input-hynitron-restore-gpio-init-order.patch`
  source: armada
  upstream: local
  notes: Armada added this follow-up to preserve the vendor driver's pinctrl, GPIO-direction, power, and reset ordering after the GPIO-descriptor port.
- `patches/0065-input-touchscreen-add-hynitron-cst66xx.patch`
  source: https://github.com/ROCKNIX/distribution/blob/807c74fc46c124891d8aa9b57a68533d38e9a6b2/projects/ROCKNIX/devices/SM8250/patches/linux/0065-input-touchscreen-add-hynitron-cst66xx.patch
  upstream: unknown
- `patches/0054-input-goodix-override-resolution-from-dt.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0054-input-goodix-override-resolution-from-dt.patch
  upstream: unknown
  notes: Armada replaced ROCKNIX's automatic resolution-mismatch heuristic and hardcoded fallback with explicit `goodix,native-size-x` and `goodix,native-size-y` properties. Scaling is dormant unless a device opts in with both native and standard touchscreen dimensions.
- `patches/0054a-dt-bindings-input-goodix-document-input-device-label.patch`
  source: armada
  upstream: local
  notes: Documents the optional Goodix `label` property used to name the input device.
- `patches/0054b-input-goodix-allow-overriding-input-device-name.patch`
  source: armada
  upstream: local
  notes: Allows the Pocket DS lower GT911 to expose its `bottom_touchscreen` label as the input device name.
- `patches/0029-Input-edt-ft5x06-add-no_regmap_bulk_read-option.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0029-Input-edt-ft5x06-add-no_regmap_bulk_read-option.patch
  upstream: https://lore.kernel.org/r/20260723-b4-ft5426-v1-3-d4b4e32be042@gmail.com
- `patches/0030-input-edt-ft5x06-thor-release-contacts-a-frame-leaves-out.patch`
  source: https://github.com/hashtagbasit/SteamOS-ARM-Port/blob/e54dac93afccf76e5fefe998399b6c1b1a23f3a1/external-and-mods/kernel-sm8550/patches/0030-input-edt-ft5x06-thor-release-contacts-a-frame-leaves-out.patch
  upstream: local
  notes: Scoped to focaltech,ft5452 on ayn,thor (lower touchscreen only) instead of all edt-ft5x06 devices on ayn,thor.
- `patches/0059_AYN-Odin2-Mini--hynitron--cstxxx.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0059_AYN-Odin2-Mini--hynitron--cstxxx.patch
  upstream: unknown
- `patches/0060-input-touchscreen-add-synaptics-dsx-kconfig.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0060-input-touchscreen-add-synaptics-dsx-kconfig.patch
  upstream: unknown
- `patches/0060-input-touchscreen-add-synaptics-dsx-driver.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0060-input-touchscreen-add-synaptics-dsx-driver.patch
  upstream: unknown
- `patches/0058-input-joystick-add-ayaneo-mcu-joystick.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0058-input-joystick-add-ayaneo-mcu-joystick.patch
  upstream: unknown
- `patches/0069-input-misc-add-konkr-sysbtn-MCU-system-buttons.patch`
  source: https://github.com/ROCKNIX/distribution/blob/024028b4f3fdd139ae1e575efb25914b8f76595d/projects/ROCKNIX/devices/SM8750/patches/linux/0069-input-misc-add-konkr-sysbtn-MCU-system-buttons.patch
  upstream: unknown
  notes: Updated to ROCKNIX #3089, which adds the MCU-rendered stick lighting effects (sysfs "effect": static/breath/rainbow) and fixes the PM notifier to replay the active lighting mode after resume instead of only the last static colour.
- `patches/0069a-input-konkr-sysbtn-add-pocket-fit-mcu.patch`
  source: armada
  upstream: local
- `patches/0541-input-joystick-mcu-joystick-power-the-mcu-off-in-suspend.patch`
  source: armada
  upstream: local
- `patches/0060_Mangmi-Pocket-Max-SPI-joypad.patch`
  source: https://github.com/ROCKNIX/distribution/blob/807c74fc46c124891d8aa9b57a68533d38e9a6b2/projects/ROCKNIX/devices/SM8250/patches/linux/0060_Mangmi-Pocket-Max-SPI-joypad.patch
  upstream: unknown
- `patches/0060b-input-mangmi-pocket-max-keep-trigger-conversion-independent-of-calibration.patch`
  source: armada
  upstream: local
- `patches/0031_input--Add-driver-for-RSInput-Gamepad.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0031_input--Add-driver-for-RSInput-Gamepad.patch
  upstream: unknown
- `patches/0508-input-rsinput-add-pm-resume-to-reinit-mcu-after-suspend.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0508-input-rsinput-add-pm-resume-to-reinit-mcu-after-suspend.patch
  upstream: unknown
- `patches/0515-input-rsinput-reassemble-uart-frames-instead-of-dropping-them.patch`
  source: armada
  upstream: not submitted
  notes: serdev delivers arbitrary byte batches and the old parser dropped any batch that was not exactly one frame, visible as resume-correlated checksum mismatches on the rsinput gamepad devices.
- `patches/0504-Enable-64-bit-processes-to-use-compat-input-syscalls.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0504-Enable-64-bit-processes-to-use-compat-input-syscalls.patch
  upstream: unknown
  notes: Armada rebased the unchanged compat-input prctl behavior onto Linux 7.1's current task-structure, UAPI, and prctl switch layout.
- `patches/0506-usbcore-add-interrupt-interval-override.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0506-usbcore-add-interrupt-interval-override.patch
  upstream: unknown
- `patches/1008-HID-uhid-read-the-output-queue-under-qlock.patch`
  source: armada
  upstream: local
  notes: Fixes a NULL dereference in `uhid_char_read()` on arm64 that orphans InputPlumber's virtual controller and stalls Steam's controller thread until reboot. Mainline carries the same lockless read; this is a candidate for upstream submission.
- `patches/0071-HACK-fix-usb-boot-hang.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0071-HACK-fix-usb-boot-hang.patch
  upstream: unknown
  notes: ROCKNIX carries this workaround in its SM8550 and SM8650 kernels. Armada preserves the normal xHCI readiness handshake on every other SoC.
- `patches/1000-input-misc-qcom-hv-haptics-sm8750.patch`
  source: https://github.com/ROCKNIX/distribution/blob/47e077d0bbc714abb05afea6b68144b6f28ee19a/projects/ROCKNIX/devices/SM8750/patches/linux/1000-input-misc-qcom-hv-haptics-sm8750.patch
  upstream: unknown
- `patches/1001-input-qcom-haptics-update-assign-str.patch`
  source: armada
  upstream: local
  notes: Armada updates the vendored driver for Linux 7.1's one-argument `__assign_str()` API.
- `patches/1001-haptics-driver-support-periodic-sine-and-fixes.patch`
  source: https://github.com/ROCKNIX/distribution/blob/47e077d0bbc714abb05afea6b68144b6f28ee19a/projects/ROCKNIX/devices/SM8750/patches/linux/1001-haptics-driver-support-periodic-sine-and-fixes.patch
  upstream: unknown
- `patches/1002-input-rsinput-sm8750-ff.patch`
  source: https://github.com/ROCKNIX/distribution/blob/47e077d0bbc714abb05afea6b68144b6f28ee19a/projects/ROCKNIX/devices/SM8750/patches/linux/1002-input-rsinput-sm8750-ff.patch
  upstream: unknown
  notes: Armada rebased ROCKNIX's force-feedback bridge because its final hunk is malformed and it targets a different RSInput revision. ROCKNIX enables rumble for every RSInput device; Armada gates it with a DT property set only by the supported SM8550 and SM8750 trees that also instantiate the Qualcomm haptics device. The SM8550 common tree intentionally covers both AYN and Retroid products.
- `patches/1003-input-haptics-fix-rumble-bridge-atomic-sleep.patch`
  source: armada
  upstream: local
  notes: The imported bridge called the haptics driver's sleeping upload, playback, and erase callbacks under spin_lock_irq, which emitted "BUG: scheduling while atomic" on every rumble stop and intermittently hard-locked the Odin 3 (reproduced on hardware). The bridge now serializes with a mutex and is process-context only, RSInput defers its atomic playback callback to a work item, and the haptics suspend path cancels the pending stop and set-gain workers so they cannot fire into resume. ROCKNIX carries the identical bug as of 2026-08-04; worth upstreaming once soak-tested.
- `patches/1004-input-haptics-stop-zero-amplitude-immediately.patch`
  source: armada
  upstream: local
  notes: The imported periodic-sine compatibility patch changed zero-amplitude updates to gain 1, then stopped the motor five seconds later. The configured brake pattern made that stop a distinct delayed tap. Zero-amplitude updates now erase immediately, a following playback request cannot restart stale motor state when no effect is loaded, and in-place gain updates balance their transient runtime-PM reference.
- `patches/1005-input-rsinput-quiesce-the-mcu-across-system-sleep.patch`
  source: https://github.com/shuuri-labs/pocknix-os/blob/d2544c1481b55e9dec18ff74a8751d4a67b351f8/kernel/sm8550/patches/20-sm8550/1004-input-rsinput-suspend-resume-gamepad-mcu.patch
  upstream: local
  notes: Carries only the suspend-side MCU quiesce from the source patch; the source's resume and pm_ops additions are omitted because this tree already has both and rsinput_init_commands() performs the full power-on itself.
- `patches/1006-tty-serial-qcom-geni-mask-non-console-irq-on-suspend.patch`
  source: https://github.com/thorch-os/thorch/blob/2614a262d7de3f31bd47a0c92981461146663847/packages/linux-thorch/patches/0010-tty-serial-qcom-geni-mask-non-console-irq-on-suspend.patch
  upstream: unknown
- `patches/1007-input-rsinput-drop-the-mcu-supply-across-system-sleep.patch`
  source: armada
  upstream: local
- `patches/1300-input-rsinput-axis-deadzone.patch`
  source: armada
  upstream: local
  notes: Armada replaced ROCKNIX's global experimental Odin 3 range and deadzone defaults with a per-device `axis-deadzone` property. The Odin 3 DTS supplies its range and deadzone explicitly.
- `patches/1301-input-rsinput-decouple-trigger-reference-from-calibration.patch`
  source: armada
  upstream: local
  notes: Keeps the RSInput MCU trigger release reference independent of the calibrated evdev maximum, fixing incomplete travel and deteriorating repeated calibration on AYN devices (issue #423).
- `patches/0059-ASoC-aw88395-lib-skip-monitor-sections-in-V1-ACF-parse.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0059-ASoC-aw88395-lib-skip-monitor-sections-in-V1-ACF-parse.patch
  upstream: unknown
- `patches/0063-ASoC-wcd939x-route-usbss-on-integrated-jack-insert.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0063-ASoC-wcd939x-route-usbss-on-integrated-jack-insert.patch
  upstream: unknown
- `patches/0064-ASoC-wcd-mbhc-clear-stale-jack-report-on-mechanical-removal.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0064-ASoC-wcd-mbhc-clear-stale-jack-report-on-mechanical-removal.patch
  upstream: unknown
- `patches/0036_ASoC--qcom--sc8280xp-Add-support-for-Primary-I2S.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0036_ASoC--qcom--sc8280xp-Add-support-for-Primary-I2S.patch
  upstream: https://lore.kernel.org/r/20251008-topic-sm8x50-next-hdk-i2s-v2-3-6b7d38d4ad5e@linaro.org
  notes: Rebased onto Linux 7.3, which handles MI2S formats and LPAIF sysclks in hw_params per card data. Keeps the optional `i2s_clk` board clock, now counted across all MI2S DAIs (the former 0060), and the Primary MI2S formats at startup for cards without `codec_dai_fmt` (SM8750).
- `patches/0032-ASoC-codecs-aw88166-AYN-Products-Specific-modificati.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0032-ASoC-codecs-aw88166-AYN-Products-Specific-modificati.patch
  upstream: unknown
- `patches/0030-leds-Add-driver-for-HEROIC-HTR3212.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0030-leds-Add-driver-for-HEROIC-HTR3212.patch
  upstream: unknown
- `patches/0061_leds-aw200xx-vdd-supply.patch`
  source: https://github.com/ROCKNIX/distribution/blob/807c74fc46c124891d8aa9b57a68533d38e9a6b2/projects/ROCKNIX/devices/SM8250/patches/linux/0061_leds-aw200xx-vdd-supply.patch
  upstream: unknown
- `patches/0054_sn3112-pwm-driver.patch`
  source: https://github.com/ROCKNIX/distribution/blob/4609c5017f350e6e2307ec909e328454d5bec062/projects/ROCKNIX/devices/SM8550/patches/linux/0054_sn3112-pwm-driver.patch
  upstream: https://lore.kernel.org/r/20240424-ayn-odin2-initial-v1-2-e0aa05c991fd@gmail.com
  notes: Includes ROCKNIX #3110's fix for the arm64 probe crash: set_bit()/clear_bit() on a cast uint8_t[3] alignment-faults under LSE atomics, replaced with plain bitwise ops under priv->lock. The matching Odin 2 DTS change re-enables the sn3112 nodes that were disabled to dodge the crash.
- `patches/0054c-pwm-sn3112-power-down-across-system-suspend.patch`
  source: armada
  upstream: local
- `patches/0734-dt-bindings-clock-qcom-gcc-sm8250-Add-CX-power-domai.patch`
  source: https://git.kernel.org/next/linux-next/c/98e936c9d46a25b4eceacf907fe5d87b3999040e
  upstream: https://patch.msgid.link/20260924-qcom-tie-cx-to-gcc-v5-3-38732033e5b5@oss.qualcomm.com
  notes: Replaces Neil Armstrong's earlier DT-only series (20260424) together with 0735-0741 and 0746-0748.
- `patches/0735-arm64-dts-qcom-sm8250-Add-GCC-CX-power-domain.patch`
  source: https://git.kernel.org/next/linux-next/c/389a0144c511316cf21d5dc2aa30028de87f9d00
  upstream: https://patch.msgid.link/20260924-qcom-tie-cx-to-gcc-v5-36-38732033e5b5@oss.qualcomm.com
- `patches/0736-dt-bindings-clock-qcom-sm8550-gcc-Add-CX-power-domai.patch`
  source: https://git.kernel.org/next/linux-next/c/5a577a480dd3d764cc2f55a112efc92d59ad59ec
  upstream: https://patch.msgid.link/20260924-qcom-tie-cx-to-gcc-v5-7-38732033e5b5@oss.qualcomm.com
- `patches/0737-clk-qcom-gcc-sm8550-Tie-the-CX-power-domain-to-contr.patch`
  source: https://git.kernel.org/next/linux-next/c/1f15b20e7c78641406746e8a9d6907c312c8d907
  upstream: https://patch.msgid.link/20260924-qcom-tie-cx-to-gcc-v5-24-38732033e5b5@oss.qualcomm.com
- `patches/0738-arm64-dts-qcom-sm8550-Add-GCC-CX-power-domain.patch`
  source: https://git.kernel.org/next/linux-next/c/df50f5c5690a472d750a0e327ac4d05a4a9c8b79
  upstream: https://patch.msgid.link/20260924-qcom-tie-cx-to-gcc-v5-39-38732033e5b5@oss.qualcomm.com
- `patches/0739-dt-bindings-clock-qcom-sm8650-gcc-Add-CX-power-domai.patch`
  source: https://git.kernel.org/next/linux-next/c/76615e10462c425f926e50dce52e9d23bb2f9428
  upstream: https://patch.msgid.link/20260924-qcom-tie-cx-to-gcc-v5-8-38732033e5b5@oss.qualcomm.com
- `patches/0740-clk-qcom-gcc-sm8650-Tie-the-CX-power-domain-to-contr.patch`
  source: https://git.kernel.org/next/linux-next/c/23d9b62d602e5429fd0147fdc0dc2aae15ed932c
  upstream: https://patch.msgid.link/20260924-qcom-tie-cx-to-gcc-v5-25-38732033e5b5@oss.qualcomm.com
- `patches/0741-arm64-dts-qcom-sm8650-Add-GCC-CX-power-domain.patch`
  source: https://git.kernel.org/next/linux-next/c/108a8d51fba8432c5d5253dec1c565ffe7c1edbc
  upstream: https://patch.msgid.link/20260924-qcom-tie-cx-to-gcc-v5-40-38732033e5b5@oss.qualcomm.com
- `patches/0504-mailbox-qcom-ipcc-mask-summary-irq-for-suspend-to-ram.patch`
  source: https://github.com/ROCKNIX/distribution/commit/f955f5b6137554253e4d52bbe72f9b4936fb253d
  upstream: not submitted
  notes: Reworked from ROCKNIX's blanket IRQF_NO_SUSPEND removal: the summary
  irq is masked (unlazy) only for suspend-to-RAM on the SM8550/SM8750
  compatibles, so suspend-to-idle keeps the doorbell live and charging can
  start while asleep.
- `patches/0505-msm_gem-lock-before-put_iova_spaces.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0505-msm_gem-lock-before-put_iova_spaces.patch
  upstream: unknown
- `patches/0204-thermal-qcom-tsens-mask-lower-threshold-irqs-across-suspend.patch`
  source: armada
  upstream: local
  notes: Lower threshold crossings during the suspend transition cannot be serviced while thermal zones are quiesced, so the level IRQ storms and aborts suspend; masking LOWER across the transition removes the cause and keeps upper/critical wake armed.
- `patches/0510-soc-qcom-ice-unwind-clocks-on-resume-failure.patch`
  source: armada
  upstream: local
- `patches/0511-scsi-ufs-qcom-reenable-irq-on-host-reset-failure.patch`
  source: armada
  upstream: local
- `patches/0533-scsi-ufs-ufs-qcom-enable-only-lane-clocks-in-lane-clock-apis.patch`
  source: https://git.kernel.org/pub/scm/linux/kernel/git/mkp/scsi.git/commit/?id=f07317a8d57f382ec505597816271dd72ffa20c7
  upstream: https://git.kernel.org/pub/scm/linux/kernel/git/mkp/scsi.git/commit/?id=f07317a8d57f382ec505597816271dd72ffa20c7
- `patches/0535-scsi-ufs-core-fast-abort-unsupported-query-idns.patch`
  source: https://git.kernel.org/pub/scm/linux/kernel/git/mkp/scsi.git/commit/?id=d1fa5cea5dcd72a9ec21b835c572a28c0c3f4fbf
  upstream: https://git.kernel.org/pub/scm/linux/kernel/git/mkp/scsi.git/commit/?id=d1fa5cea5dcd72a9ec21b835c572a28c0c3f4fbf
- `patches/0536-scsi-ufs-core-dynamically-disable-timestamp-on-unsupported-devices.patch`
  source: https://git.kernel.org/pub/scm/linux/kernel/git/mkp/scsi.git/commit/?id=00eec343c7306be7f1103f5002abd77496937ff9
  upstream: https://git.kernel.org/pub/scm/linux/kernel/git/mkp/scsi.git/commit/?id=00eec343c7306be7f1103f5002abd77496937ff9
- `patches/0537-usb-xhci-pci-renesas-let-the-controller-power-off-in-suspend.patch`
  source: armada
  upstream: local
- `patches/0566-clk-qcom-gcc-sm8550-let-the-pcie-gdscs-collapse-in-suspend.patch`
  source: armada
  upstream: local
- `patches/0567-clk-qcom-gcc-sm8650-let-the-pcie-gdscs-collapse-in-suspend.patch`
  source: armada
  upstream: local
- `patches/0568-arm64-dts-qcom-sm8250-cpu-ddr-votes-active-only.patch`
  source: https://github.com/kettlelinux/kettlelinux/blob/c2849b95b3af9bf6d1d52cefa1e66167a22c86b4/kernel/patches/21-sm8250/0114-arm64-dts-qcom-sm8250-cpu-ddr-votes-active-only.patch
  upstream: unknown
  notes: Context refreshed for the 7.3 includes.
- `patches/0512-PCI-qcom-skip-L23-ready-poll-on-SM8550.patch`
  source: armada
  upstream: local
- `patches/0513-PCI-qcom-honour-an-opp-suspend-opp-as-the-non-s2ram-memory-floor.patch`
  source: armada
  upstream: not submitted
  notes: On OPP-scaling platforms the OPP carries the only PCIe memory-path votes, so dropping it to NULL on non-S2RAM suspend leaves the RPMh sleep set with no DDR/LLCC contract and the AOP never resumes. Deliberately does not populate `pcie->icc_mem` on OPP platforms: `qcom_pcie_icc_opp_update()` prefers an `icc_mem` handle over the OPP branch, so providing one silently disables the post-link-training OPP update and pins the OPP at the probe-time maximum.
- `patches/0522-PCI-host-common-let-only-endpoints-veto-d3cold.patch`
  source: armada
  upstream: local
- `patches/0523-regulator-qcom-rpmh-add-suspend-state-support.patch`
  source: https://github.com/thorch-os/thorch/blob/82e7472e6cad5c08a55c3aef92ef5be218621b2c/packages/linux-thorch/patches/0218-regulator-qcom-rpmh-add-suspend-state-support.patch
  upstream: unknown
  notes: Uses the PMIC's own bypass mode (`pmic_bypass_mode`) instead of `PMIC4_BOB_MODE_PASS`, which is wrong on PMIC5.
- `patches/0524-regulator-core-apply-mem-state-for-s2idle.patch`
  source: https://github.com/thorch-os/thorch/blob/82e7472e6cad5c08a55c3aef92ef5be218621b2c/packages/linux-thorch/patches/0219-regulator-core-apply-mem-state-for-s2idle.patch
  upstream: unknown
- `patches/0525-regulator-core-log-missing-suspend-configuration-at-debug.patch`
  source: armada
  upstream: local
- `patches/0526-regulator-apply-state-mem-in-s2idle-only-for-opted-in-drivers.patch`
  source: armada
  upstream: local
- `patches/0541-soc-qcom-add-a-suspend-breadcrumb-trail.patch`
  source: armada
  upstream: local
- `patches/0543-PCI-qcom-let-the-suspend-opp-floor-be-skipped-for-debugging.patch`
  source: armada
  upstream: local
- `patches/0544-interconnect-qcom-bcm-voter-debug-sleep-keepalive-for-named-bcms.patch`
  source: armada
  upstream: local
  notes: Test knob. icc_bcm_voter.sleep_keepalive_bcms (default empty) keeps a one-unit sleep vote on the listed BCMs, to find the minimal suspend floor. `SN4` restores the old SM8750 sleep keepalive at runtime if an s2idle wake hang ever needs ruling out.
- `patches/0514a-of-property-honor-iommu-cells-in-iommu-map-devlinks.patch`
  source: armada
  upstream: local
- `patches/0001-pcie-update-sm8550-dtsi.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0001-pcie-update-sm8550-dtsi.patch
  upstream: https://lore.kernel.org/r/20260611-wake-v2-33-2744251b1181@oss.qualcomm.com
- `patches/0120-20250728_konradybcio_gpu_cc_power_requirements_reality_check.patch`
  source: https://github.com/ROCKNIX/distribution/blob/ef264a238d5e2ba960145e3fda663dc27de49a80/projects/ROCKNIX/devices/SM8550/patches/linux/0120-20250728_konradybcio_gpu_cc_power_requirements_reality_check.patch
  upstream: https://lore.kernel.org/r/20250728-topic-gpucc_power_plumbing-v1-22-09c2480fe3e6@oss.qualcomm.com
- `patches/0121-pmdomain-qcom-rpmhpd-presync-floor-gmu-rails.patch`
  source: https://github.com/ROCKNIX/distribution/blob/ef264a238d5e2ba960145e3fda663dc27de49a80/projects/ROCKNIX/devices/SM8550/patches/linux/0121-pmdomain-qcom-rpmhpd-presync-floor-gmu-rails.patch
  source: https://github.com/ROCKNIX/distribution/blob/ef264a238d5e2ba960145e3fda663dc27de49a80/projects/ROCKNIX/devices/SM8750/patches/linux/0052-pmdomain-qcom-rpmhpd-presync-floor-gmu-rails.patch
  upstream: unknown
  notes: Armada applies the presync_floor and skip_retention_level flags via private descriptors (gfx_gmu for SM8550+SM8750, gmxc_sm8750) so GMU rail pre-sync behavior cannot change on other SoCs; ROCKNIX instead flags the shared gfx/gmxc structs, which would leak onto every SoC sharing them in a combined kernel. SM8250 and SM8650 have no Linux-side voter on these rails (their gpucc/gmu nodes reference only gpucc GDSCs), so the flags would be inert there today; revisit the scoping if the upstream gpucc power plumbing series lands and adds voters on more SoCs.
- `patches/0122-interconnect__qcom__sm8550__Enable_QoS_configuration.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0122-interconnect__qcom__sm8550__Enable_QoS_configuration.patch
  upstream: unknown
- `patches/0200-ASoC-wcd938x-add-DMIC-DAPM-inputs.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0200-ASoC-wcd938x-add-DMIC-DAPM-inputs.patch
  upstream: unknown
- `patches/1020-wifi-ath12k-send-the-computed-scan-priority-to-the-f.patch`
  source: https://github.com/ROCKNIX/distribution/blob/10b09e8df73b2b07ff04a243ded7425e41cd67fa/projects/ROCKNIX/devices/SM8550/patches/linux/1020-wifi-ath12k-send-the-computed-scan-priority-to-the-f.patch
  upstream: unknown
- `patches/1021-wifi-ath12k-convert-scan-timeout-to-wiphy-delayed-work.patch`
  source: https://lkml.iu.edu/2609.1/17957.html
  upstream: https://lkml.iu.edu/2609.1/17957.html
- `patches/1030-media-iris-send-the-stream-POC-type.patch`
  source: armada
  upstream: local
- `patches/1031-media-iris-stop-AV1-tier-overwriting-HEVC-tier.patch`
  source: armada
  upstream: local
- `patches/1032-media-iris-count-CABAC-cost-in-the-decoder-VSP-clock.patch`
  source: armada
  upstream: local
- `patches/1033-media-iris-add-decoder-display-delay-controls.patch`
  source: armada
  upstream: local
- `patches/1034-media-iris-decode-in-stage-1-for-decode-order.patch`
  source: armada
  upstream: local
- `patches/1035-media-iris-run-decode-order-sessions-at-the-highest-clock.patch`
  source: armada
  upstream: local
- `patches/1036-media-iris-only-rescale-decoder-power-on-bitstream-queue.patch`
  source: armada
  upstream: local
- `patches/1037-media-iris-decode-in-stage-1-at-the-top-clock-by-default.patch`
  source: armada
  upstream: local
- `patches/1370-media-iris-a-resolution-change-last-buffer-is-not-an-error.patch`
  source: https://github.com/kettlelinux/kettlelinux/blob/2b7661b4d937d7efbb487c4bba84f8705be7cc5d/kernel/patches/40-kettle/1370-media-iris-a-resolution-change-last-buffer-is-not-an-error.patch
  upstream: unknown
- `patches/1087-media-iris-release-gen1-input-internal-buffers-when-stopping-before-decode.patch`
  source: https://github.com/shuuri-labs/pocknix-os/blob/97ee6429d6e68f82d10309aeae390b9d2fa4a220/kernel/common/patches/1087-media-iris-release-gen1-input-internal-buffers-when-stopping-before-decode.patch
  upstream: unknown
  notes: Context refreshed for Linux 7.3; the fix itself is unchanged.
- `patches/1088-media-iris-defer-gen1-capture-setup-until-the-sequence-is-known.patch`
  source: https://github.com/shuuri-labs/pocknix-os/blob/97ee6429d6e68f82d10309aeae390b9d2fa4a220/kernel/common/patches/1088-media-iris-defer-gen1-capture-setup-until-the-sequence-is-known.patch
  upstream: unknown
- `patches/1089-media-iris-never-return-a-gen1-decoded-frame-stamped-zero.patch`
  source: https://github.com/shuuri-labs/pocknix-os/blob/00f393be748c778d117fd98e38b42533785d6b74/kernel/common/patches/1089-media-iris-never-return-a-gen1-decoded-frame-stamped-zero.patch
  upstream: unknown
- `patches/1038-media-iris-allow-larger-capture-buffer-pools-on-HFI-gen2.patch`
  source: https://github.com/radxa-pkg/qcom-va-driver/blob/38b59e5ed90dc64520ac550f05f6230e48d9f441/patches/0002-media-iris-allow-larger-capture-buffer-pools-on-HFI-.patch
  upstream: unknown
- `patches/1039-media-iris-add-deblocking-filter-controls-for-HFI-gen2.patch`
  source: https://github.com/radxa-pkg/qcom-va-driver/blob/38b59e5ed90dc64520ac550f05f6230e48d9f441/patches/0003-media-iris-Add-deblocking-filter-controls-for-HFI-ge.patch
  upstream: unknown
  notes: Dropped the inst_fw_cap_milos_enc hunk, since Linux 7.2 has no Milos encoder table.
- `patches/1040-media-iris-preserve-timestamps-on-error-buffers.patch`
  source: https://github.com/radxa-pkg/qcom-va-driver/blob/38b59e5ed90dc64520ac550f05f6230e48d9f441/patches/0004-media-iris-Preserve-timestamps-on-error-buffers.patch
  upstream: unknown
- `patches/1041-media-iris-recycle-decoder-buffers-for-non-display-pictures.patch`
  source: https://github.com/radxa-pkg/qcom-va-driver/blob/38b59e5ed90dc64520ac550f05f6230e48d9f441/patches/0005-media-iris-Recycle-decoder-buffers-for-non-display-p.patch
  upstream: unknown
  notes: Rebased onto 1370: the empty-buffer check tests V4L2_BUF_FLAG_LAST, which already covers PSC_LAST.
- `patches/0500-ROCKNIX-set-boot-fanspeed.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0500-ROCKNIX-set-boot-fanspeed.patch
  upstream: unknown
- `patches/0501-ROCKNIX-fix-wifi-and-bt-mac.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0501-ROCKNIX-fix-wifi-and-bt-mac.patch
  upstream: unknown
  notes: Armada refreshed only the ath12k insertion context for Linux 7.1's rate-table macros; MAC derivation behavior is unchanged.
- `patches/0503-ROCKNIX-battery-name.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0503-ROCKNIX-battery-name.patch
  upstream: unknown
- `patches/0901-power-supply-qcom-battmgr-fix-charge-unit.patch`
  source: https://lkml.iu.edu/2608.3/10893.html
  upstream: https://lkml.iu.edu/2608.3/10893.html
  notes: Carries the upstream SM8350-class fix that initializes the charge unit to mAh so CHARGE_FULL* is available to userspace.
- `patches/0902-power-supply-qcom-battmgr-expose-charge-now.patch`
  source: https://lkml.iu.edu/2608.3/10890.html
  upstream: https://lkml.iu.edu/2608.3/10890.html
  notes: Carries the upstream SM8350/SM8550 mapping of the firmware remaining-charge counter to CHARGE_NOW.
- `patches/0903-power-supply-qcom-battmgr-expose-the-charge-current-limit.patch`
  source: armada
  upstream: local
- `patches/0904-power-supply-qcom-battmgr-report-charge-threshold-set-failures.patch`
  source: armada
  upstream: local
- `patches/0910-firmware-qcom-scm-allow-QSEECOM-on-OpenABL-s-platforms.patch`
  source: https://github.com/OpenHandheldCollective/OpenABL/blob/8f09253f8f93e7d9ff0b5baf3bda87976f0c54ac/Linux/0001-firmware-qcom-scm-allow-QSEECOM-on-OpenABL-s-platforms.patch
  upstream: unknown
  notes: Upstream tested it on SM6115 only. Armada needs it for SM8250, SM8550, SM8650 and SM8750, where OpenABL keeps its settings in UEFI variables.
- `patches/0001-pcie-update-sm8650-dtsi.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8650/patches/linux/0001-pcie-update-sm8650-dtsi.patch
  upstream: https://lore.kernel.org/r/20260611-wake-v2-35-2744251b1181@oss.qualcomm.com
- `patches/0006-add-hw_params-callback-function-to-drm_connector_hdmi_audio_ops.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0006-add-hw_params-callback-function-to-drm_connector_hdmi_audio_ops.patch
  upstream: https://lore.kernel.org/r/20250925040530.20731-1-liujianfeng1994@gmail.com
- `patches/0010-ASoC-qcom-add-KONKR-Pocket-FIT-WSA2-card.patch`
  source: armada
  upstream: local
  notes: Pocket FIT uses the same WSA2-only speaker wiring as Pocket S2. Armada adds a board-specific compatible backed by the accepted Pocket S2 channel mapping.
- `patches/0011-ASoC-qcom-audioreach-use-wsa-interface-for-sm8650-wsa2.patch`
  source: armada
  upstream: local
  notes: Restores the WSA2-to-WSA interface rewrite that ROCKNIX bundled inside its replaced channel-map workaround; the SM8650 topology declares the speaker backend as WSA2, which the shipped ADSP firmware rejects. Gated to `qcom,sm8650`; remove once a corrected topology stops declaring WSA2.
- `patches/0063-gpu-drm-panel-add-pocket-fit-panel.patch`
  source: https://github.com/ROCKNIX/distribution/blob/5cff2f7918ca6bd56d8a884f0837309529a058bc/projects/ROCKNIX/devices/SM8750/patches/linux/0055-gpu-drm-panel-add-pocket-fit-panel.patch
  upstream: unknown
  notes: Uses the four-mode SM8750 variant and Linux 7.2's managed DRM panel allocator.
- `patches/0064-input-touchscreen-add-rocknix-chipone-tddi.patch`
  source: https://github.com/ROCKNIX/chipone_tddi/commit/af27029fa2b27c4a77d16809298ed5d03c9da5a6
  upstream: unknown
  notes: ROCKNIX ships this full driver as an out-of-tree module for the SM8650 KONKR Pocket FIT. Armada converts the pinned fork to an in-tree patch; its C and header files are unchanged, while Kconfig and Kbuild are adapted for the combined kernel. The fork includes ROCKNIX's Linux 7.1 GPIO compatibility update.
- `patches/0014-sm8250-ath11k-fix-wifi-mac.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0014-fix-wifi-and-bt-mac.patch
  upstream: unknown
  notes: Armada carries only the ath11k portion of the shared ROCKNIX patch; the Bluetooth and SoC-serial changes are supplied by `0501-ROCKNIX-fix-wifi-and-bt-mac.patch`.
- `patches/0067-arm64-dts-qcom-pm8150l-add-lcdb-node.patch`
  source: https://github.com/ROCKNIX/distribution/blob/063e530e58d380aa17a7c608f0853898cc3911a5/projects/ROCKNIX/devices/SM8250/patches/linux/0067-arm64-dts-qcom-pm8150l-add-lcdb-node.patch
  upstream: unknown
- `patches/0004-pm8150b.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0004-pm8150b.patch
  upstream: unknown
- `patches/0009-qcom-spmi-haptics.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0009-qcom-spmi-haptics.patch
  upstream: unknown
  notes: Armada refreshed only the Kconfig insertion context so the SM8250 haptics driver follows Linux 7.1's high-voltage haptics entry; driver behavior is unchanged.
- `patches/0008-retroid-gamepad.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0008-retroid-gamepad.patch
  upstream: unknown
- `patches/0013-add-force-feedback.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0013-add-force-feedback.patch
  upstream: unknown
- `patches/0008a-input-retroid-keep-trigger-conversion-independent-of-calibration.patch`
  source: armada
  upstream: local
- `patches/0063_Mangmi-Pocket-Max-HL7139-charge-pump.patch`
  source: https://github.com/ROCKNIX/distribution/blob/807c74fc46c124891d8aa9b57a68533d38e9a6b2/projects/ROCKNIX/devices/SM8250/patches/linux/0063_Mangmi-Pocket-Max-HL7139-charge-pump.patch
  upstream: unknown
- `patches/0011-qcom-pm8150b-charger.patch`
  source: https://github.com/ROCKNIX/distribution/blob/7b4da83200a051c27b691f4b86c0e06bb79d2bdb/projects/ROCKNIX/devices/SM8250/patches/linux/0011-qcom-pm8150b-charger.patch
  upstream: unknown
  notes: Armada refreshed only the Makefile context for Linux 7.2's expanded Surface power-supply entries; charger and fuel-gauge behavior is unchanged.
- `patches/0005-sm8250-uart.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0005-sm8250-uart.patch
  upstream: unknown
- `patches/9998-sm8250-gpu-tuning.patch`
  source: https://github.com/ROCKNIX/distribution/blob/f3e2b6187cd2ae2dc5122edfebe84228a314f2c5/projects/ROCKNIX/devices/SM8250/patches/linux/9998-gpu-tuning.patch
  upstream: unknown
  notes: Contents are verbatim; Armada renamed the file from the ROCKNIX `9998-gpu-tuning.patch`.
- `patches/0001-msm-dsi-restore-wide_bus-bpp-calculation.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0001-msm-dsi-restore-wide_bus-bpp-calculation.patch
  upstream: unknown
  notes: Armada limited the ROCKNIX change to SM8250 so it does not alter the shared DSI path on other supported SoCs.
- `patches/0012-ASoC-qcom-q6asm-dai-Change-some-default-periods.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0012-ASoC-qcom-q6asm-dai-Change-some-default-periods.patch
  upstream: unknown
- `patches/0100-revert-force-16bit-audio.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0100-revert-force-16bit-audio.patch
  upstream: unknown
- `patches/0300-batocera-fix-headphone-jack-detection.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0300-batocera-fix-headphone-jack-detection.patch
  upstream: unknown
  notes: Armada limited the ROCKNIX headphone-jack workaround to SM8250 so it does not alter shared codec behavior on other supported SoCs.
- `patches/0102-arm64-dts-qcom-pm8150-Add-nvmem-support-for-PM8150-R.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/0102-arm64-dts-qcom-pm8150-Add-nvmem-support-for-PM8150-R.patch
  upstream: unknown
- `patches/9999-sm8250-disable-coresight-stm.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/patches/linux/9999-remove-log-spam.patch
  upstream: unknown
  notes: Armada carries only the ROCKNIX device-tree change that disables CoreSight STM and omits the broader log-suppression changes from the source patch.
- `patches/0301-drm-panel-add-ayaneo-ar18-panel.patch`
  source: https://github.com/ROCKNIX/distribution/blob/aa418ad72e3e661b3834f46168bdf183276df2ac/projects/ROCKNIX/devices/SM8550/patches/linux/0064-gpu-drm-panel-add-ar16-4inch-panel.patch
  upstream: not submitted
  notes: Rewritten for the AYANEO Pocket MICRO 2 ST7123 panel on the mipi_dsi_multi_context API; timings and init sequence from the vendor device tree.
- `patches/0302-input-touchscreen-add-sitronix-st7123.patch`
  source: https://github.com/raspberrypi/linux/commit/6d4adb6bfea64581dff1c670a17333b63b8ba05d
  upstream: not submitted
  notes: Waveshare's Sitronix ST7123 driver from the Raspberry Pi kernel (rpi-6.18.y), with chip id 0x87 accepted for the AYANEO Pocket MICRO 2.
- `patches/0303-hid-add-ayaneo-pocket-micro2-force-feedback.patch`
  source: armada
  upstream: local
  notes: Rumble report format from the stock Android kernel's hid-ayaneo. Binds on every AYANEO 4001:0428 pad, rumble only on the Pocket MICRO 2.
- `patches/0304-ASoC-wcd938x-treat-failed-zdet-ramp-as-floating.patch`
  source: armada
  upstream: local
- `patches/0026-dt-bindings-arm-qcom-ids-Add-SoC-ID-for-CQ8725S.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0026-dt-bindings-arm-qcom-ids-Add-SoC-ID-for-CQ8725S.patch
  upstream: https://lore.kernel.org/r/20260605-cq8725s-soc-id-v1-1-bb1ef93de649@gmail.com
- `patches/0027-soc-qcom-socinfo-Add-CQ8725S-SoC-ID.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0027-soc-qcom-socinfo-Add-CQ8725S-SoC-ID.patch
  upstream: https://lore.kernel.org/r/20260605-cq8725s-soc-id-v1-2-bb1ef93de649@gmail.com
- `patches/0742-dt-bindings-display-msm-Document-Adreno-830-GPU-GMU.patch`
  source: https://git.kernel.org/next/linux-next/c/ab20121e021588b634671958f7caa346bfa69621
  upstream: https://patch.msgid.link/20260809-pakala-gpu-v1-2-207ad1fac1c7@oss.qualcomm.com
  notes: 0742-0750 replace the ROCKNIX SM8750 GPU patches (0033, 0038, 0049) and Armada's 0038a and 0725. Upstream maps the GPU registers to `0x6d000` (covering RSCC), uses chip id 0x44050001 (Mesa 0002 matches it), reads the speed-bin fuse and places the GMU at `0x3d6c000`.
- `patches/0743-arm64-dts-qcom-sm8750-Add-GPU-clock-IOMMU-nodes.patch`
  source: https://git.kernel.org/next/linux-next/c/f695831a7af1f8d39203357572683981ebe4de77
  upstream: https://lore.kernel.org/r/20260714-gpucc_dt_v6-v6-1-16bf5289572d@oss.qualcomm.com
- `patches/0744-arm64-dts-qcom-sm8750-Add-GPU-and-GMU-nodes.patch`
  source: https://git.kernel.org/next/linux-next/c/9e39531ce39a98a77ddcf58f838a50dbf164092c
  upstream: https://patch.msgid.link/20260809-pakala-gpu-v1-3-207ad1fac1c7@oss.qualcomm.com
- `patches/0745-arm64-dts-qcom-sm8750-Add-GPU-cooling.patch`
  source: https://git.kernel.org/next/linux-next/c/c4dc1775c7723e9ed1ff74b649fe72d8aa741eb1
  upstream: https://patch.msgid.link/20260809-pakala-gpu-v1-4-207ad1fac1c7@oss.qualcomm.com
- `patches/0747-clk-qcom-gcc-sm8750-Tie-the-CX-power-domain-to-contr.patch`
  source: https://git.kernel.org/next/linux-next/c/ff2531978f12b4727d79fd759f8c4b2ea2c63cf8
  upstream: https://patch.msgid.link/20260924-qcom-tie-cx-to-gcc-v5-26-38732033e5b5@oss.qualcomm.com
- `patches/0748-arm64-dts-qcom-sm8750-Add-GCC-CX-power-domain.patch`
  source: https://git.kernel.org/next/linux-next/c/ee35c132956f4797ed6be33c451decb94d1752af
  upstream: https://patch.msgid.link/20260924-qcom-tie-cx-to-gcc-v5-41-38732033e5b5@oss.qualcomm.com
- `patches/0038b-arm64-dts-qcom-sm8750-keep-the-A830-chip-id-0x44050000.patch`
  source: armada
  upstream: local
- `patches/0038c-arm64-dts-qcom-sm8750-poll-the-GPU-thermal-zones-while-throttling.patch`
  source: armada
  upstream: local
  notes: 0038b and 0038c apply after 0542/0557 on this branch because 0542's tcsr hunk uses the GPU compatible line as context.
- `patches/0035-arm64-dts-qcom-sm8750-set-CPU-capacity-dmips-mhz.patch`
  source: https://github.com/ROCKNIX/distribution/blob/f3e2b6187cd2ae2dc5122edfebe84228a314f2c5/projects/ROCKNIX/devices/SM8750/patches/linux/0076-arm64-dts-qcom-sm8750-set-CPU-capacity-dmips-mhz.patch
  upstream: unknown
- `patches/0037-arm64-dts-qcom-sm8750-add-CPU-thermal-cooling.patch`
  source: https://github.com/ROCKNIX/distribution/blob/b1e9d07b251c5a013d303a518106c547db001b74/projects/ROCKNIX/devices/SM8750/patches/linux/0075-arm64-dts-qcom-sm8750-add-CPU-thermal-cooling.patch
  upstream: unknown
  notes: Linux 7.2 supplies the CPU cooling-cell properties; Armada retains the missing passive trips and cooling maps.
- `patches/0542-arm64-dts-qcom-sm8750-describe-the-tcsr-download-mode-cookie.patch`
  source: armada
  upstream: local
- `patches/0557-arm64-dts-qcom-sm8750-add-the-soccp.patch`
  source: armada
  upstream: local
  notes: Companion DT for 0556: the SoCCP remoteproc, its SMP2P edge and the TCSR D-state register (needs the `tcsr` syscon from 0542). Enabled in the SoC file so every SM8750 board gets at least the fallback bus vote; a board sets `firmware-name` to get the reload.
- `patches/0749-drm-msm-a8xx-Add-support-for-Adreno-830-GPU.patch`
  source: https://git.kernel.org/next/linux-next/c/2c94d177a927a25d3eb111fe83694b5f84239069
  upstream: https://patch.msgid.link/20260809-pakala-gpu-v1-1-207ad1fac1c7@oss.qualcomm.com
- `patches/0049c-drm-msm-a8xx-accept-the-A830-chip-id-0x44050000.patch`
  source: armada
  upstream: local
- `patches/0039-wifi-ath12k-add-initial-hardware-definition-for-WCN7.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0039-wifi-ath12k-add-initial-hardware-definition-for-WCN7.patch
  upstream: unknown
  notes: Armada refreshed only the hardware-parameter insertion context for Linux 7.2's expanded IPQ5332 entry; WCN7860 behavior is unchanged.
- `patches/0040-wifi-ath12k-send-QDSS-config-when-CNSS_QDSS_CFG_MISS.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0040-wifi-ath12k-send-QDSS-config-when-CNSS_QDSS_CFG_MISS.patch
  upstream: unknown
- `patches/0041-wifi-ath12k-disable-CNSS_QDSS_CFG_MISS_V01-for-the-W.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0041-wifi-ath12k-disable-CNSS_QDSS_CFG_MISS_V01-for-the-W.patch
  upstream: unknown
- `patches/0042-PCI-pwrctrl-pwrseq-add-support-for-WCN7860.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0042-PCI-pwrctrl-pwrseq-add-support-for-WCN7860.patch
  upstream: unknown
- `patches/0043-power-sequencing-qcom-wcn-add-support-for-WCN7860.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0043-power-sequencing-qcom-wcn-add-support-for-WCN7860.patch
  upstream: unknown
- `patches/0045-Bluetooth-qca-add-WCN7860-support.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0045-Bluetooth-qca-add-WCN7860-support.patch
  upstream: unknown
  notes: Armada rebased ROCKNIX's WCN7860 additions onto Linux 7.1 after upstream restructured the QCA Bluetooth switch cases and renamed the power-off helper.
- `patches/0066-scsi-ufs-ufs-qcom-add-sm8750-compatible.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0066-scsi-ufs-ufs-qcom-add-sm8750-compatible.patch
  upstream: unknown
- `patches/0509-soc-qcom-pmic_glink_altmode-defer-until-mux-switch-ready.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0509-soc-qcom-pmic_glink_altmode-defer-until-mux-switch-ready.patch
  upstream: unknown
  notes: Armada gates both deferrals on `qcom,sm8750`. ROCKNIX runs this only in its SM8750 kernel, where the mode-switch supplier registers late. Boards that declare no mode-switch at all (the AYANEO SM8550 family) would defer forever, which blocks the DP aux bridges, keeps the msm DRM aggregate from binding, and leaves the internal panel dark. Hardware-confirmed on the Pocket EVO. In Linux 7.2.6, a declared-but-late provider already returns `-EPROBE_DEFER` through the `IS_ERR()` path ahead of these NULL checks, so the gated checks are ROCKNIX's SM8750 fallback on top of that distinction rather than the primary defer mechanism.
- `patches/0519-usb-typec-ucsi-clear-USB-role.patch`
  source: https://github.com/ROCKNIX/distribution/commit/c9629c95a5655dcfb68e8f3aaf75f9967a9e9656
  upstream: unknown
- `patches/0517-usb-typec-mux-dont-swallow-EPROBE_DEFER.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0517-usb-typec-mux-dont-swallow-EPROBE_DEFER.patch
  upstream: unknown
  notes: Retains only array initialization; Linux 7.2.6 includes the probe-deferral fixes.
- `patches/0603-ASoC-codecs-wcd939x-keep-the-codec-resumed-while-a-ja.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0603-ASoC-codecs-wcd939x-keep-the-codec-resumed-while-a-ja.patch
  upstream: unknown
  notes: Armada holds only the TX SoundWire device (the source held RX and TX). MBHC reports through TX; the RX link suspends and is resumed on demand for impedance detection. Releasing TX as well loses plug events because the in-band wake from clock stop never raises swr_wake_irq on SM8750.
- `patches/0072-ASoC-lpass-rx-macro-add-HPH-PCM-mode.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0072-ASoC-lpass-rx-macro-add-HPH-PCM-mode.patch
  upstream: unknown
- `patches/0073-ASoC-wcd939x-add-HPH-PCM-HiFi-mode.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0073-ASoC-wcd939x-add-HPH-PCM-HiFi-mode.patch
  upstream: unknown
  notes: Armada keeps the HPH PCM remap off the TX device, whose channel ids overlap the HPH ones, and writes the crosstalk coefficients before the compander-off return. The remap is rebased onto the per-channel SoundWire port switches that 7.3.8 carries.
- `patches/0081-ASoC-wcd939x-fix-headphone-analog-volume-controls.patch`
  source: armada
  upstream: local
- `patches/0082-ASoC-wcd939x-sdw-program-the-class-H-port-window.patch`
  source: armada
  upstream: local
  notes: Declares only the class-H port SDW_DPN_FULL; the SM8550, SM8650 and SM8750 RX masters all give port 2 hstart 3 and hstop 6. Hardware-confirmed on the KONKR Pocket FIT.
- `patches/0083-ASoC-wcd-clsh-run-the-class-H-start-up-only-once.patch`
  source: armada
  upstream: local
  notes: Matches Qualcomm's downstream wcd-clsh.c, whose stereo state does nothing when the second headphone channel joins. Hardware-confirmed on the KONKR Pocket FIT.
- `patches/0084-ASoC-wcd-common-skip-the-interrupt-loop-without-a-regmap.patch`
  source: armada
  upstream: not submitted
  notes: The WCD937x/8x/9x RX SoundWire device has no regmap, but shares wcd_interrupt_callback(); an interrupt from it NULL-derefs in regmap_read() and kills the SoundWire IRQ thread. Return early without a regmap.
- `patches/0074-soundwire-qcom-PCM-data-port-format-enable.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0074-soundwire-qcom-PCM-data-port-format-enable.patch
  upstream: unknown
- `patches/0086-soundwire-qcom-add-an-optional-SSP-period.patch`
  source: armada
  upstream: local
  notes: Optional qcom,ssp-period for the master FRAME_CTRL. The WCD939x class-H port (interval 64) does not divide the 50x16 RX frame; without an SSP its stream starts at a random phase and about half of the Odin 3's headphone streams are fuzzy.
- `patches/0087-ASoC-wcd939x-read-the-codec-version-once-it-is-on-the-bus.patch`
  source: armada
  upstream: local
  notes: Reads the codec version in the component probe, after the TX device has enumerated, and keeps it in the driver data; a failed read warns and assumes v2.0. The bind-time read could run before the codec was on the bus and returned garbage (an Odin 3 Portal's v2.0 part reported v1.0). 0088 and 0089 depend on the stored version.
- `patches/0088-ASoC-wcd939x-fix-the-first-impedance-ramp-on-HPH_L.patch`
  source: armada
  upstream: local
  notes: On v2.0 WCD9395s, brings up the ZDET negative supply (vendor sequence) and discards the first HPH_L impedance ramp, which reads low and made stereo headphones detect as mono. Also reads the HPH_R trim from EFUSE_REG_21 + 4.
- `patches/0089-ASoC-wcd939x-reset-an-untrimmed-codec-once-the-SoundWire-bus-runs.patch`
  source: armada
  upstream: local
  notes: Resets an untrimmed WCD9395 (BIAS_VBG_FINE_ADJ not 0xa5) once the TX device is on the bus, holding reset until the core sees it leave, so the codec gets its power-on trims; fixes the per-boot HPH cut-out on the KONKR Pocket FIT and Odin 3 Portal.
- `patches/0075-ASoC-wsa884x-preserve-Pocket-S2-compander-gain.patch`
  source: armada
  upstream: local
  notes: AYANEO Pocket S2 and Pocket FIT fix. The WSA884x amplifier's POST_PMU sequence selects the SoundWire compander, but the unmute path immediately overrode it with the fixed CSR gain, discarding the boards' matched compander plus digital-volume configuration. The driver now keeps the compander selection when its port is enabled, gated on the `ayaneo,pocket-s2` and `konkr,pocket-fit` machine compatibles, so every other WSA884x machine keeps the original fixed-gain behavior. This requires a matching UCM that enables both macro companders, initializes both PA controls to 17 (hardware gain index 14, unity), and uses digital volume. Scoped to the Armada distribution; not a Linux upstream submission.
- `patches/0612-ROCKNIX-odin3-q6apm-start-mi2s-port-at-prepare.patch`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/patches/linux/0612-ROCKNIX-odin3-q6apm-start-mi2s-port-at-prepare.patch
  upstream: unknown
- `patches/0613-ASoC-q6apm-scope-prepare-start-to-MI2S.patch`
  source: armada
  upstream: local
  notes: Armada added this follow-up to limit `0612` to playback MI2S DAIs; without it, the ROCKNIX change would affect every playback DAI using the shared q6apm driver.
- `patches/0528-ASoC-qcom-sc8280xp-suspend-the-card-and-its-streams.patch`
  source: armada
  upstream: local
- `patches/0529-ASoC-qdsp6-q6apm-fail-the-graph-open-when-the-DSP-rejects-it.patch`
  source: armada
  upstream: local
- `patches/0530-ASoC-qdsp6-release-AudioReach-graphs-across-system-suspend.patch`
  source: armada
  upstream: local
- `patches/0531-ASoC-qcom-sc8280xp-release-the-board-i2s-clock-across-system-suspend.patch`
  source: armada
  upstream: local
  notes: A PCM still open at suspend (on the Odin 3, the power key's UI sound) kept the q6prm "i2s_clk" enabled, so the ADSP's AUDIO DRV blocked CX power collapse for the whole sleep. The card now drops the clock in suspend_post and restores it in resume_pre.
- `patches/0532-hwmon-pwm-fan-optionally-run-the-fan-while-charging-in-s2idle.patch`
  source: armada
  upstream: local
- `patches/0540-arm64-signal-reapply-the-ssbs-policy-on-sigreturn.patch`
  source: armada
  upstream: local
- `patches/0619-drm-msm-map-submitqueue-priority-onto-high-low.patch`
  source: armada
  upstream: local
- `patches/0620-drm-msm-a6xx-hfi-irq-clears-only-the-cm3-fault.patch`
  source: https://github.com/kettlelinux/kettlelinux/blob/d379ae1d0efeb8dd282647a1598efd719c6ecd4d/kernel/patches/40-kettle/1350-drm-msm-a6xx-hfi-irq-clears-only-the-cm3-fault.patch
  upstream: unknown
- `patches/0621-drm-msm-a6xx-bound-the-gmu-wait-for-a-fault-devcoredump.patch`
  source: https://github.com/kettlelinux/kettlelinux/blob/d379ae1d0efeb8dd282647a1598efd719c6ecd4d/kernel/patches/40-kettle/1351-drm-msm-a6xx-bound-the-gmu-wait-for-a-fault-devcoredump.patch
  upstream: unknown
- `patches/0622-drm-msm-a6xx-mask-the-hfi-interrupt-before-booting-the-gmu.patch`
  source: armada
  upstream: local
- `patches/0623-arm64-dts-qcom-sm8550-sm8650-add-the-ADSP-FastRPC-remote-heap.patch`
  source: https://github.com/hashtagbasit/SteamOS-ARM-Port/blob/162a3d97e61d94e0740193a8af49fc95de408439/external-and-mods/kernel-sm8550/dts/qcs8550-ayn-odin2-gyro.dtsi
  upstream: not submitted
  notes: justjoseorg's heap node, memory-region and qcom,vmids, moved from a board file into the SM8550, QCS8550 and SM8650 SoC dtsi so every board on those SoCs has them; qcom,fastrpc-adsp-sensors-pdr is dropped because this kernel does not read it.
- `dts/qcs8550-ayaneo-pocketace.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayaneo-pocketace.dts
- `dts/qcs8550-ayaneo-pocket-common.dtsi`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayaneo-pocket-common.dtsi
- `dts/qcs8550-ayaneo-pocketdmg.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayaneo-pocketdmg.dts
- `dts/qcs8550-ayaneo-pocketds.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayaneo-pocketds.dts
- `dts/qcs8550-ayaneo-pocketevo.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayaneo-pocketevo.dts
- `dts/qcs8550-ayaneo-pockets1k.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayaneo-pockets1k.dts
- `dts/qcs8550-ayaneo-pockets2k.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayaneo-pockets2k.dts
- `dts/qcs8550-ayn-common.dtsi`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayn-common.dtsi
- `dts/qcs8550-ayn-odin2.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayn-odin2.dts
- `dts/qcs8550-ayn-odin2mini.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayn-odin2mini.dts
- `dts/qcs8550-ayn-odin2portal.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayn-odin2portal.dts
- `dts/qcs8550-ayn-odin2portal-vtdr6130.dts`
  source: https://github.com/jsmith13/armada/blob/40a46ad4e8877f4f102ba5a42ccb296efd5e1b85/packages/kernel/dts/qcs8550-ayn-odin2portal-vtdr6130.dts
  notes: Sets a distinct model string so OpenABL can select the display variant.
- `dts/qcs8550-ayn-thor.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-ayn-thor.dts
- `dts/qcs8550-retroidpocket-rp6.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-retroidpocket-rp6.dts
- `dts/qcs8550-retroidpocket-rp6-top-dpad.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-retroidpocket-rp6-top-dpad.dts
- `dts/qcs8550-retroidpocket-rpnova.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8550/linux/dts/qcom/qcs8550-retroidpocket-rpnova.dts
- `dts/sm8650-ayaneo-common.dtsi`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8650/linux/dts/qcom/sm8650-ayaneo-common.dtsi
- `dts/sm8650-ayaneo-ps2.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8650/linux/dts/qcom/sm8650-ayaneo-ps2.dts
- `dts/sm8650-konkr-pf.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8650/linux/dts/qcom/sm8650-konkr-pf.dts
- `dts/sm8250-retroidpocket-common.dtsi`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/linux/dts/qcom/sm8250-retroidpocket-common.dtsi
- `dts/sm8250-ayaneo-pocket-micro2.dts`
  source: armada
  notes: Board file for the AYANEO Pocket MICRO 2; fan is left to armada-powerd (no thermal-zone include).
- `dts/sm8250-ayn-thorlite.dts`
  source: https://github.com/ROCKNIX/distribution/blob/dbea089dd83e156babbbcabc677117cef08f1148/projects/ROCKNIX/devices/SM8250/linux/dts/qcom/sm8250-ayn-thorlite.dts
  notes: Imported verbatim from ROCKNIX; SHA-256 `62a06545c46fe052c69699c20c8c6b330c4b64a3ecdb6b5ba99420868a78597d`. Authored by Philippe Simons; retains the original BSD-3-Clause SPDX identifier and Retroid Pocket copyright notice.
- `dts/sm8250-ayn-thorlite.dts.patch`
  source: armada
  notes: Armada removes the kernel touchscreen coordinate transforms after copying `dts/sm8250-ayn-thorlite.dts`; Gamescope/libinput maps the native digitizer coordinates to the rotated outputs, and applying both transforms makes the right edge behave as the top edge. This matches Armada's full Thor handling. Also enables the AYN button.
- `dts/sm8250-mangmi-air-y-pro.dts`
  source: https://github.com/ROCKNIX/distribution/blob/807c74fc46c124891d8aa9b57a68533d38e9a6b2/projects/ROCKNIX/devices/SM8250/linux/dts/qcom/sm8250-mangmi-air-y-pro.dts
  notes: Imported verbatim from ROCKNIX; SHA-256 `d98f1104f4fe29f9bf8c94692beb491e840332a851f1f6994f015973ba24c018`.
- `dts/sm8250-mangmi-air-y-pro.dts.patch`
  source: armada
  notes: Exposes the two centre-logo RGB LEDs on left AW20036 channels 24–29, verified on Air Y Pro hardware.
- `dts/sm8250-mangmi-pocket-max.dts`
  source: https://github.com/ROCKNIX/distribution/blob/807c74fc46c124891d8aa9b57a68533d38e9a6b2/projects/ROCKNIX/devices/SM8250/linux/dts/qcom/sm8250-mangmi-pocket-max.dts
  notes: Imported verbatim from ROCKNIX; SHA-256 `f6128a97cf510fcd9ecf568a2e512c3f6f4210ad43e4fb1f542740f4b140dfd2`.
- `dts/sm8250-mangmi-pocket-max.dts.patch`
  source: armada
  notes: Drops ROCKNIX's kernel thermal-zone fan include after copying the DTS; Armada powerd owns the PWM fan curve and must not race a second controller.
- `dts/sm8250-retroidpocket-flip2.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/linux/dts/qcom/sm8250-retroidpocket-flip2.dts
- `dts/sm8250-retroidpocket-flip2-visionox.dts`
  source: armada
  notes: Support for Visionox display panel models
- `dts/sm8250-retroidpocket-rp5.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/linux/dts/qcom/sm8250-retroidpocket-rp5.dts
- `dts/sm8250-retroidpocket-rp5-visionox.dts`
  source: armada
  notes: Support for Visionox display panel models
- `dts/sm8250-retroidpocket-rpmini.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/linux/dts/qcom/sm8250-retroidpocket-rpmini.dts
- `dts/sm8250-retroidpocket-rpminiv2.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8250/linux/dts/qcom/sm8250-retroidpocket-rpminiv2.dts
- `dts/sm8750-konkr-pf-elite.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/linux/dts/qcom/sm8750-konkr-pf-elite.dts
- `dts/sm8750-konkr-pf-elite.dts.patch`
  source: armada
  notes: Armada adapts the Elite touchscreen node to the full ROCKNIX Chipone fork shared with the SM8650 Pocket FIT, keeps volume-up from waking the system, and adds the DisplayPort playback link required for USB-C DP Alt Mode audio; the touchscreen driver is selected only by those two device-tree nodes. Armada also marks PCIe WAKE# active-low and idles the codec rails in LPM during s2idle, and points the SoCCP remoteproc at the Elite's own firmware.
- `dts/cq8725s-ayn-common.dtsi`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0046-arm64-dts-qcom-Add-AYN-CQ8725S-Common.patch
  notes: Maintained directly by Armada. Shares clocks, regulators, ADSP and CDSP enablement, PMIC-GLINK, speaker I2S wiring and amplifiers, Adreno 830, WCN7860 Wi-Fi, RSInput controller and back paddles, SD, display/touch wiring, keys, fan wiring and USB2 between Odin 3 and Portal. The USB QMP PHY takes vdda-phy from the 0.88 V rail and vdda-pll from the 1.2 V rail, the swap upstream also fixed on the SM8750 MTP/QRD.
- `dts/cq8725s-ayn-odin3.dts`
  source: https://github.com/ROCKNIX/distribution/blob/bcf3b5bc574990b96543484575b06f912153a715/projects/ROCKNIX/devices/SM8750/patches/linux/0047-arm64-dts-qcom-Add-AYN-Odin3.patch
  notes: Maintained directly by Armada with later ROCKNIX updates, including haptics from commit `81a31e3d0f`. Carries Odin 3 peripherals and Armada display, audio, gamepad and suspend settings, including the suspend-trail and ramoops memory with its PMK8550 SDAMs (0541), LPM sleep states for the WCN7860 rails, and the display sequencer handoff node (0566).
- `dts/qcs8550-ayaneo-pocket-common.dtsi.patch`
  source: armada
  notes: Armada keeps volume-up from waking the system, removes the SDHCI capability mask, marks PCIe WAKE# active-low, and idles the codec rail in LPM during s2idle after copying `dts/qcs8550-ayaneo-pocket-common.dtsi`.
- `dts/qcs8550-ayaneo-pocketace.dts.patch`
  source: armada
  notes: Armada applies this local patch after copying `dts/qcs8550-ayaneo-pocketace.dts`.
- `dts/qcs8550-ayaneo-pocketdmg.dts.patch`
  source: armada
  notes: Armada applies this local patch after copying `dts/qcs8550-ayaneo-pocketdmg.dts`.
- `dts/qcs8550-ayaneo-pockets1k.dts.patch`
  source: armada
  notes: Armada applies this local patch after copying `dts/qcs8550-ayaneo-pockets1k.dts`.
- `dts/qcs8550-ayaneo-pockets2k.dts.patch`
  source: armada
  notes: Armada applies this local patch after copying `dts/qcs8550-ayaneo-pockets2k.dts`.
- `dts/qcs8550-ayaneo-pocketds.dts.patch`
  source: armada
  notes: Armada applies this local patch after copying `dts/qcs8550-ayaneo-pocketds.dts`. It labels the lower GT911 input device as `bottom_touchscreen` and moves the lower panel onto the ST7703 driver contract: `vcc-supply` for the SGM3804 charge pump, and the former `enable-gpio` on TCA6408 GPIO0 re-modeled as a fixed regulator consumed as `iovcc-supply`. It also declares `vin-supply = <&tca6424_vcc>` on both expander-switched fixed regulators (`vdd_ts`, `panel1-iovcc`): the pca953x suspend callback disables its own VCC, and without the vin link the regulator core would cut the expander while the GT911 still holds VDDIO enabled, aborting async deep suspend mid Goodix screen-off write. It also adds a `gpio-keys-lid` node for the hinge hall sensor: stock Android reads it as a ROHM BU52053NVx (`qti.sensor.hall_effect`) through the SLPI sensor HAL rather than any Linux input driver, with no devicetree node of its own — its GPIO (TLMM 166, active-low, no internal pull; confirmed live via `/sys/kernel/debug/gpio` while toggling the lid) came from `dri_irq_num` in the vendor's `/vendor/etc/sensors/config/kailua_bu52053nvx_0.json` on-device.
- `dts/qcs8550-ayaneo-pocketevo.dts.patch`
  source: armada
  notes: Armada keeps the AYA Space, Menu, LC, and RC auxiliary keys from waking the system.
- `dts/qcs8550-ayn-common.dtsi.patch`
  source: armada
  notes: Armada keeps volume-up from waking the system, removes the SDHCI capability mask, and marks the shared RSInput node as connected to the PM8550B haptics device declared in the same common tree; this covers the AYN and Retroid products that inherit both nodes, including Pocket 6 and Nova. Armada also marks PCIe WAKE# active-low, idles the codec rails in LPM during s2idle, and powers RSInput from `vdd_mcu_3v3` instead of the shared `vreg_bob2`, without always-on, so the driver can cut the MCU in suspend. It also sets `link-frequencies` on the DisplayPort output so the link can train at HBR3; without it the msm DP driver caps it at HBR2.
- `dts/qcs8550-ayn-odin2.dts.patch`
  source: armada
  upstream: local
- `dts/qcs8550-ayn-odin2portal.dts.patch`
  source: armada
  notes: Adds the back buttons from the Odin 2 DTS into the Odin 2 Portal DTS
- `dts/qcs8550-retroidpocket-rp6.dts.patch`
  source: armada
  notes: Armada switches Pocket 6 from ROCKNIX's Odin 2 fallback to audio firmware extracted from a Pocket 6 vendor image, and drives its haptics actuator as an LRA with the stock Android values (board-id 0x1001f overlay) instead of the inherited Odin 2 ERM config.
- `dts/qcs8550-retroidpocket-rpnova.dts.patch`
  source: armada
  reference: https://github.com/RetroidPocket/linux/blob/2209a42da1a891d0d140293f5831c50e4aa9cc61/arch/arm64/boot/dts/qcom/qcs8550-retroidpocket-rpnova.dts
  notes: Armada disables the inherited Pocket 6 PWM backlight and removes its panel reference so Nova uses its panel driver’s DSI backlight. Matches Retroid’s Nova panel wiring: L11B/L12B/L13B for vdd/vddio/vci, GPIO 70/143 fixed regulators for vdd18/vdd28, and rotation 0. Removes the inherited avdd supply and retains Armada DPU dithering and Nova's own ADSP firmware. The ROCKNIX Nova → RP6 → AYN common inheritance remains unchanged for other systems.
- `dts/qcs8550-ayn-thor.dts.patch`
  source: armada
  notes: Armada fixes the hall-sensor pinctrl, makes only the lid-open edge wake, corrects touch orientation, and enables DPU dithering on the top panel after copying `dts/qcs8550-ayn-thor.dts`. It also sets `lid-switch` on the power key so it can't wake the device with the lid closed (patches 1306 and 1307). It marks `usb_1` as a Type-C mode switch, so patch 0631 can run USB 2.0 from the UTMI clock while DisplayPort has all four lanes (#959).
- `dts/sm8650-ayaneo-common.dtsi.patch`
  source: armada
  notes: Armada keeps volume-up from waking the system, wires the upstream SY7758 driver, marks PCIe WAKE# active-low, idles the codec rails in LPM during s2idle, and keeps the RTC offset in an SDAM cell with the alarm enabled after copying `dts/sm8650-ayaneo-common.dtsi`.
- `dts/sm8650-ayaneo-ps2.dts.patch`
  source: armada
  notes: Armada selects the accepted Pocket S2 WSA2 sound-card mapping after copying the ROCKNIX DTS.
- `dts/sm8650-konkr-pf.dts.patch`
  source: armada
  notes: Armada selects the shared WSA2 channel mapping through a Pocket FIT-specific sound-card compatible and binds `konkr_sysbtn` to the controller MCU UART, and loads its own ADSP firmware, marks the WCD939x headphone jack switches normally-closed so MBHC detects a plug (without them the jack never reports inserted), and sets up RX SoundWire port 9 (PCM timing and format enable) for the HPH PCM path the UCM profile uses. The class-H port (2) is programmed as on stock Android: PCM format, a 64-slot sample interval and a 6-frame SSP period (0086), so its stream starts in phase. Keeps the shared fan and gamepad supply enabled when the fan stops.

- `patches/0505-arm64-emulate-unaligned-atomics.patch`
  source: https://github.com/bylaws/linux/commit/7ae989a43ae7e3cb8007ac21c28dacc24c9d8320
  upstream: unknown
  notes: Rebased patch context for Linux 7.2.3 and Armada's compat-input patch; the strict split-lock semaphore is a mutex that fails page faults fast, and split operations probe both halves for write first and undo the first half when the second cannot be stored.
- `patches/0505a-arm64-unaligned-atomics-cover-the-load128-store-exclusive.patch`
  source: armada
  upstream: local
- `patches/0563-ASoC-codecs-lpass-macro-force-runtime-suspend-across-system-sleep.patch`
  source: armada
  upstream: local
  notes: The macros stay runtime-active through s2idle while SoundWire is held; force-suspend so the ADSP (the "AUDIO" CXPC voter) can release LPASS.
- `patches/0080-ASoC-codecs-lpass-tx-macro-track-every-active-decimator.patch`
  source: armada
  upstream: local
- `patches/0564-soundwire-qcom-force-runtime-suspend-across-system-sleep.patch`
  source: armada
  upstream: local
  notes: Same for the SoundWire controller; the WCD9390 peripherals are kept runtime-active for jack detection.
- `patches/0570-soundwire-qcom-skip-the-clock-stop-handshake-for-the-pmic-haptics-port.patch`
  source: armada
  upstream: local
- `patches/0090-soundwire-qcom-wait-for-the-link-to-stop-before-gating-the-clock.patch`
  source: armada
  upstream: local
  notes: After the ClockStopNow broadcast, keeps the clock on until the controller reports the link stopped (up to about 50 ms), as the vendor driver does, and warns if it does not; skipped when no device acknowledged the clock stop and on v1.5.1 and older controllers, which do not report it. Mainline gated the clock while the link was often still running, so the devices lost sync on resume, dropped to device number 0 and were enumerated again, now and then failing or hanging and leaving the headphones silent. On the KONKR Pocket FIT's WCD9395 RX bus this took drops from 19 of 40 resumes to none, with no bus clashes or parity errors.
- `patches/0091-soundwire-qcom-restart-the-enumeration-when-it-fails.patch`
  source: armada
  upstream: local
  notes: Handles the controller's AUTO_ENUM_FAILED interrupt, which mainline logs as "SWR unknown interrupt value: 2048", by restarting the hardware enumeration as the vendor driver does (v2.0 and later controllers only, where the bit has that meaning; at most five restarts per runtime resume). A safety net for devices that still lose sync; before 0090 it brought the KONKR Pocket FIT's WCD9395 RX device back after resumes where it would otherwise have stayed unattached. On this 7.3 branch the define block hunk is refreshed: 7.3 no longer has `SWRM_MAX_DAIS` after `DEFAULT_CLK_FREQ`.
- `patches/0565-pinctrl-qcom-sm8650-lpass-lpi-force-runtime-suspend-across-system-sleep.patch`
  source: armada
  upstream: local
  notes: Same for the LPASS LPI pin controller, which the SoundWire controllers keep runtime-active through their device links (held by 0603); otherwise it keeps LPASS_HW_MACRO/DCODEC voted in s2idle.
- `patches/0570-pmdomain-core-Rename-genpd_status_on.patch`
  source: https://git.kernel.org/next/linux-next/c/81f1099186fd501768ea4bd24523347211322fbe
  upstream: n/a
  notes: Prerequisite for 0573.
- `patches/0571-pmdomain-core-Allow-a-non-CPU-device-in-a-CPU-PM-dom.patch`
  source: https://git.kernel.org/next/linux-next/c/9e8dff8e097814e4d7c65cd211ccb1e2fceb460a
  upstream: https://lore.kernel.org/all/CAPx+jO-sCierYj8jnoKQHckJG16dOBxnNrsZVYO=38R2cLV8nw@mail.gmail.com/
  notes: Prerequisite for 0573.
- `patches/0572-pmdomain-core-Add-a-genpd-config-to-support-unknown-.patch`
  source: https://git.kernel.org/next/linux-next/c/2224d686e788d6ad3af4cc48bbf68723f8abd326
  upstream: https://lore.kernel.org/all/20260811-domain_off_ss3-v1-0-6a0a0fc023f5@oss.qualcomm.com/
  notes: Prerequisite for 0573 (GENPD_FLAG_POWER_UNKNOWN).
- `patches/0573-cpuidle-psci-Initialize-the-PM-domains-in-powered-of.patch`
  source: https://git.kernel.org/next/linux-next/c/6d3080bfe007c88c38b6faf6d3ab23171af359f0
  upstream: https://lore.kernel.org/all/20260811-domain_off_ss3-v1-0-6a0a0fc023f5@oss.qualcomm.com/
  notes: SM8750 uses PSCI OS-initiated mode; the CPU cluster genpds were registered as on, which can pick a shallower domain idle state.
- `patches/0574-cpuidle-psci-Move-initialization-a-bit-earlier-in-th.patch`
  source: https://git.kernel.org/next/linux-next/c/65705b18162bbf0771adf742ee528521957fb496
  upstream: n/a
  notes: Second half of the OSI init fix.
- `patches/0555-soc-qcom-aoss-add-a-raw-qmp-send-debugfs-file.patch`
  source: armada
  upstream: local
  notes: Debug only. /sys/kernel/debug/qcom_aoss/send forwards a raw QMP message, used to start the AOP lpm_mon violator log (read back from 0xc320000) that shows which DRV blocks CX power collapse in suspend.
- `patches/0556-remoteproc-qcom-pas-manage-the-sm8750-soccp.patch`
  source: armada
  upstream: local
  notes: Fixes the SM8750 s2idle wake hang at its cause and replaces the SN4 sleep keepalive (and the 0521 PCIe suspend OPP floor before it). The bootloader's early SoCCP image sits in D0 behind the system NoC with no bus vote; the driver reloads soccp.mbn, which parks itself in D3, and the SoC then also reaches CX shutdown and DDR low power in suspend. Until the TCSR D-state register shows D3 the driver holds the SoCCP's path to DDR itself, so a board without soccp.mbn still wakes, without the deeper sleep. Odin 3 firmware: `qcom/sm8750/ayn/odin3/soccp.mbn`, from the device's modem partition.
- `patches/0561-soc-qcom-override-the-sm8750-pcie-state-manager-power-control.patch`
  source: armada
  upstream: local
  notes: The SM8750 PCIe state managers (CESTA) report a power state to the AOSS. Downstream pci-msm sets their PWR_CTRL/PWR_CTRL_MASK override at init and only clears it once it runs the state manager program, which pcie-qcom never does; without the override the PCI0_CESTA requestor stays busy in suspend and blocks AOSS deep sleep. Set once at boot on SM8750.
- `patches/0566-soc-qcom-hand-the-sm8750-mdss-to-the-display-sequencer-at-suspend.patch`
  source: armada
  upstream: local
  notes: The display RSC/CESTA keeps reporting the display active (DISPLAY requestor busy, no AOSS deep sleep) until its CRM software client releases its pass-through votes with the MDSS GDSC under hardware control; then the sequencer collapses the GDSC itself ("mode2"). Replays the downstream display-off handoff at system suspend (after the MDSS, MMCX held) and wakes the sequencer again on resume before msm. Bound by an `armada,sm8750-disp-cesta` node (Odin 3 DTS). With 0561, the Odin 3 reaches AOSS deep sleep for all of s2idle. Writing pass-through votes with the display running stalls the CRM and hangs the next CX collapse, so they are only written with the display suspended.
- `patches/0726-phy-qualcomm-phy-qcom-eusb2-repeater-Fix-SMB-Power-l.patch`
  source: https://lore.kernel.org/r/20260917-smb-repeater-power-leakage-v1-1-6d7311c3c03e@oss.qualcomm.com
  upstream: https://lore.kernel.org/r/20260917-smb-repeater-power-leakage-v1-1-6d7311c3c03e@oss.qualcomm.com
  notes: Posted, not yet merged. Found on Glymur's SMB2370; the Odin 3 uses the PMIH0108 repeater and the SM8550/SM8650 boards the PM8550B one, which the same exit path covers.
- `patches/0727-drm-msm-dsi-fix-AHB-clock-staying-enabled-across-sus.patch`
  source: https://lore.kernel.org/r/20261006-dsi-ahb-clk-suspend-fix-v1-1-67da848e1b0a@oss.qualcomm.com
  upstream: https://lore.kernel.org/r/20261006-dsi-ahb-clk-suspend-fix-v1-1-67da848e1b0a@oss.qualcomm.com
  notes: Posted, not yet merged. Releases disp_cc_mdss_ahb_clk (and its XO vote) in s2idle; replaces the earlier runtime-PM attempt, which caused display problems around suspend.
- `patches/0731-Bluetooth-hci_qca-reset-the-in-band-sleep-state-on-power-off.patch`
  source: https://patchwork.kernel.org/project/linux-arm-msm/patch/20261014180201.57109-1-birk.skyum@pm.me/
  upstream: https://lore.kernel.org/r/20261014180201.57109-1-birk.skyum@pm.me
  notes: Posted, not yet merged (v2). The Odin 3's WCN7860 Bluetooth runs on hci_qca. v2 also stops the IBS work and timers before resetting the state; tested on an SM8750 OnePlus Pad 3.
- `patches/0732-arm64-dts-qcom-disable-the-qce-crypto-engine.patch`
  source: armada
  upstream: local
  notes: Linux 7.3 made CRYPTO_DEV_QCE depend on BROKEN. With fw_devlink.strict=1 the never-probing crypto@1dfa000 kept the interconnect providers out of sync_state, so every BCM stayed at its maximum vote, asleep included. It is also what broke the SM8750 display on 7.3: MDSS does not survive a power collapse while the multimedia NoC is still voted on, so every blank and suspend left the DSI command engine stuck. Any other multimedia NoC user (video decoder, camera) active across a display power cycle still triggers that.

- `patches/1021-wifi-ath12k-fix-single-pdev-frequency-ranges.patch`
  source: https://lore.kernel.org/r/20260715065218.41232-1-gsh20040816@gmail.com
  upstream: https://lore.kernel.org/r/20260715065218.41232-1-gsh20040816@gmail.com
  notes: Backports Shenghan Gao's proposed single-pdev range fix to Linux 7.2.6. The upstream discussion identifies this as a local workaround pending a per-radio regulatory-state redesign; it is not a merged upstream architectural fix.
- `patches/1022-wifi-ath12k-split-WCN7860-scans-by-firmware-ranges.patch`
  source: armada
  upstream: local
  notes: Splits WCN7860 scans by firmware range, preserving one overall timeout and completion. Tested on KONKR Pocket FIT Elite.
- `patches/1023-wifi-ath12k-protect-TX-during-associated-range-scans.patch`
  source: armada
  upstream: local
  notes: Uses single-channel associated scans with TX draining and home-channel rest. Tested on KONKR Pocket FIT Elite.
- `patches/0756-PCI-qcom-Block-accesses-to-downstream-devices-on-lin.patch`
  source: https://git.kernel.org/next/linux-next/c/967a73293ae5f57af68e815942078e110c1f6d08
  upstream: https://patch.msgid.link/20260819-ecam_blocker-v2-1-e7a8fdc1c5cb@oss.qualcomm.com
- `patches/0757-serial-qcom-geni-Drop-unsafe-rx_buf-realloc-from-set.patch`
  source: https://git.kernel.org/next/linux-next/c/16ccb505ff021ebbd1207c66e5f68521f6d7fa4c
  upstream: https://patch.msgid.link/20260824-drop-unsafe-rx-buf-realloc-from-setup-fifos-v1-1-52d231c840e1@oss.qualcomm.com
- `patches/0758-usb-typec-ucsi-allow-retries-of-ucsi_resume_work.patch`
  source: https://git.kernel.org/next/linux-next/c/a2463e239443d7a132624700153f0cb1fab13b2c
  upstream: https://patch.msgid.link/20260904234124.2336922-1-jthies@google.com
- `patches/0769-wifi-ath12k-clear-dangling-channel-pointers-on-error.patch`
  source: https://git.kernel.org/next/linux-next/c/507478f6f93864978a399173d4f54c8a987c8235
  upstream: https://patch.msgid.link/20260811020523.387433-1-gonglinkai@kylinos.cn
- `patches/0776-wifi-ath12k-use-per-device-max-QMI-chunk-size.patch`
  source: https://git.kernel.org/next/linux-next/c/4e286c780d75831a169b0489afd015214838affd
  upstream: https://patch.msgid.link/20260730-ath12k-align-qmi-memory-v1-1-0fef98dda614@oss.qualcomm.com
- `patches/0777-wifi-ath12k-clear-chunk-paddr-and-size-in-ath12k_qmi.patch`
  source: https://git.kernel.org/next/linux-next/c/a1af8645cf2dcdac5c6b3929e1dcb2274ca9f27e
  upstream: https://patch.msgid.link/20260730-ath12k-align-qmi-memory-v1-2-0fef98dda614@oss.qualcomm.com
- `patches/0778-wifi-ath12k-align-QMI-target-memory-to-64-KB.patch`
  source: https://git.kernel.org/next/linux-next/c/f7f05c443361ebaa503e054e882633913273b3fa
  upstream: https://patch.msgid.link/20260730-ath12k-align-qmi-memory-v1-3-0fef98dda614@oss.qualcomm.com
- `patches/0779-drm-msm-a6xx-Factor-out-RPMh-arc-vote-helpers.patch`
  source: https://git.kernel.org/next/linux-next/c/b5269bf0e1adc2f5d313fce9268b9ac594dc26e0
  upstream: https://lore.kernel.org/r/20260923-hawi-gpu-v1-4-0c3c79a1a470@oss.qualcomm.com
  notes: 0779-0781 complete the series 0723 and 0724 come from; 0779 and 0780 are prerequisites for 0781.
- `patches/0780-drm-msm-a6xx-Add-BX-rail-support-to-GMU-dependency-v.patch`
  source: https://git.kernel.org/next/linux-next/c/020b8eaa1db838c6b58fd500a03218cd1ac76176
  upstream: https://lore.kernel.org/r/20260923-hawi-gpu-v1-5-0c3c79a1a470@oss.qualcomm.com
- `patches/0781-drm-msm-a6xx-Clamp-MX-dependency-vote.patch`
  source: https://git.kernel.org/next/linux-next/c/86f80884fb7f4601a49444a3c36df894b218336e
  upstream: https://lore.kernel.org/r/20260923-hawi-gpu-v1-6-0c3c79a1a470@oss.qualcomm.com
- `patches/0794-soc-qcom-pmic_glink-Hold-back-notifications-over-sys.patch`
  source: https://patchwork.kernel.org/project/linux-arm-msm/patch/20261022164151.592-2-tvlad744@gmail.com/
  upstream: https://lore.kernel.org/r/20261022164151.592-2-tvlad744@gmail.com
  notes: RFC, posted, not yet merged; 0794-0797 are one series. Notifications that arrive from ->prepare() on are passed to the clients from freezable work after resume, so the UCSI connector work can no longer touch suspended devices (the other half of the SM8750 unplug reset). 0713's freezable-workqueue stop-gap stays in place.
- `patches/0795-soc-qcom-pmic_glink-Report-wakeup-events-on-behalf-o.patch`
  source: https://patchwork.kernel.org/project/linux-arm-msm/patch/20261022164151.592-3-tvlad744@gmail.com/
  upstream: https://lore.kernel.org/r/20261022164151.592-3-tvlad744@gmail.com
  notes: RFC, posted, not yet merged.
- `patches/0796-usb-typec-ucsi-glink-Wake-up-the-system-on-connector.patch`
  source: https://patchwork.kernel.org/project/linux-arm-msm/patch/20261022164151.592-4-tvlad744@gmail.com/
  upstream: https://lore.kernel.org/r/20261022164151.592-4-tvlad744@gmail.com
  notes: RFC, posted, not yet merged. A USB-C plug or unplug now wakes the system from s2idle.
- `patches/0797-power-supply-qcom_battmgr-Allow-charger-changes-to-w.patch`
  source: https://patchwork.kernel.org/project/linux-arm-msm/patch/20261022173225.58-1-tvlad744@gmail.com/
  upstream: https://lore.kernel.org/r/20261022173225.58-1-tvlad744@gmail.com
  notes: RFC, posted, not yet merged.
- `patches/0798-power-supply-qcom_battmgr-do-not-report-power_now-on.patch`
  source: https://patchwork.kernel.org/project/linux-arm-msm/patch/20261013002124.332111-1-xiaqinghuan@mail.ustc.edu.cn/
  upstream: https://lore.kernel.org/r/20261013002124.332111-1-xiaqinghuan@mail.ustc.edu.cn
  notes: Posted, not yet merged. The SM8750 firmware fills POWER_NOW from its maximum-load path. Rebased onto 0903, keeping the charge-current properties ahead of POWER_NOW so the SM8750 descriptor still drops only POWER_NOW. SM8750 boards previously matched the SM8550 entry; the new SM8750 variant is otherwise handled like SM8550, since the driver's other variant checks only single out SC8280XP and X1E80100.
- `patches/0798a-power-supply-qcom_battmgr-name-the-SM8750-battery-battery.patch`
  source: armada
  upstream: local
  notes: Extends 0503's "battery" name to the SM8750 descriptor that 0798 adds. Without it the Odin 3 charge LED's `battery-charging-orange-full-green` trigger never registers and MangoHud's battery path is missing on SM8750.
- `patches/0799-serial-qcom-geni-Clear-pending-IRQs-while-suspended.patch`
  source: https://patchwork.kernel.org/project/linux-arm-msm/patch/20261021-ack-interrupts-on-suspended-port-v1-1-2747a58ca7cb@oss.qualcomm.com/
  upstream: https://lore.kernel.org/r/20261021-ack-interrupts-on-suspended-port-v1-1-2747a58ca7cb@oss.qualcomm.com
  notes: Posted, not yet merged.
- `patches/0800-dt-bindings-clock-qcom-sm8450-videocc-Fix-clock-inpu.patch`
  source: https://patchwork.kernel.org/project/linux-arm-msm/patch/20261017045817.1506961-2-shengchao.guo@oss.qualcomm.com/
  upstream: https://lore.kernel.org/r/20261017045817.1506961-2-shengchao.guo@oss.qualcomm.com
  notes: Posted, not yet merged (v3). Binding for 0801; the series' Glymur and Nord DTS patches are not carried.
- `patches/0801-arm64-dts-qcom-sm8750-Fix-videocc-clock-inputs.patch`
  source: https://patchwork.kernel.org/project/linux-arm-msm/patch/20261017045817.1506961-4-shengchao.guo@oss.qualcomm.com/
  upstream: https://lore.kernel.org/r/20261017045817.1506961-4-shengchao.guo@oss.qualcomm.com
  notes: Posted, not yet merged (v3). Describes the controller's real inputs (XO, active-only XO, sleep clock); no functional change.
- `patches/0802-wifi-ath12k-Fix-missing-station-power-save-configura.patch`
  source: https://github.com/qualcomm-linux/kernel/commit/9ce0019b303715c1b8b5e37fcca18660da7f1325
  upstream: https://lore.kernel.org/r/20250908015025.1301398-1-miaoqing.pan@oss.qualcomm.com
  notes: Posted, not yet merged; carried in qcom-next. ath12k disables power save when it creates a station vdev and only re-enables it on BSS_CHANGED_PS, which it handled in the link callback while mac80211 reports it through vif_cfg_changed. Without this, the WCN7860 on the Odin 3 stays out of power save for the whole connection.
- `patches/0811-soc-qcom-apr-Publish-GPR-callback-before-client-prob.patch`
  source: https://github.com/qualcomm-linux/kernel/commit/4e0101dea22b76f128a939ea4f17c89565c5ebda
  upstream: https://lore.kernel.org/r/20261022144130.2443667-3-mohit.sharma@oss.qualcomm.com
  notes: Posted, not yet merged; carried in qcom-next.
- `patches/0814-drm-msm-dp-wake-threaded-handler-for-HPD-IRQs.patch`
  source: https://github.com/qualcomm-linux/kernel/commit/b09ba7ef33e7d0726065118997ce7d4db62b999e
  upstream: https://lore.kernel.org/r/20260929-msm-dp-mst-v7-33-4b81473185e7@oss.qualcomm.com
  notes: Posted as patch 33 of the DP MST series, not yet merged; carried in qcom-next. Stands alone.
- `patches/0815-phy-qcom-qmp-combo-delay-Type-C-mux-switch-while-DP-.patch`
  source: https://github.com/qualcomm-linux/kernel/commit/47ac5dcc84f730a0c6fc314956d2709748030ccf
  upstream: https://lore.kernel.org/r/20260824-qcom-dp-typec-reconnect-fixes-v1-1-2825e5bf8a96@oss.qualcomm.com
  notes: Posted, not yet merged; carried in qcom-next.
- `patches/0816-arm64-dts-qcom-sm8750-bind-traceNoC-on-the-platform-.patch`
  source: https://github.com/qualcomm-linux/kernel/commit/6f7cb71984a572869d71be4baff76cdbfe8a07b2
  upstream: https://lore.kernel.org/r/20260710-fix-tracenoc-probe-issue-v6-4-41eb36fef8d9@oss.qualcomm.com
  notes: Posted, not yet merged; carried in qcom-next.
- `patches/0817-arm64-dts-qcom-sm8250-Fix-PCIe-wake-GPIO-polarity.patch`
  source: https://github.com/qualcomm-linux/kernel/commit/a44a69c59a22628efcfbc34b61f27881e0235945
  upstream: https://lore.kernel.org/r/20260611-wake-v2-6-2744251b1181@oss.qualcomm.com
  notes: Posted, not yet merged; carried in qcom-next.
- `patches/0818-wifi-ath12k-fix-incorrect-channel-survey-index.patch`
  source: https://github.com/qualcomm-linux/kernel/commit/193c7df72d5b3c784c5f664c75a38eedd020b331
  upstream: https://lore.kernel.org/r/20260210024440.3422264-1-yingying.tang@oss.qualcomm.com
  notes: Posted, not yet merged; carried in qcom-next.

- `patches/1303-serial-qcom-geni-allow-shorter-rx-dma-transfer.patch`
  source: armada
  upstream: local
  notes: Adds an optional qcom,rx-dma-len DT property to shorten GENI UART RX DMA transfers. The Duo gamepad MCU streams without idle gaps, so the default 2048-byte transfer delivered input in ~245 ms bursts. On Linux 7.3 the RX buffer is mapped once at probe, so only the programmed transfer length and the cache sync length change.

- `patches/1306-input-gpio-keys-let-other-drivers-read-a-button-state.patch`
  source: armada
  upstream: local
  notes: Lets another driver read a gpio-keys button or switch through a DT phandle, including from hard IRQ context. gpio-keys still owns the GPIO. Used by 1307 to read the lid during suspend.

- `patches/1307-input-pm8941-pwrkey-ignore-presses-while-lid-is-closed.patch`
  source: armada
  upstream: local
  notes: Adds an optional lid-switch phandle so the power key can't wake the device while the lid is closed (lid sensors only wake on open). Reads the lid through 1306. Enabled on the Duo and Thor.

- `patches/0626-drm-msm-dp-mask-link-interrupts-while-link-clocks-are-off.patch`
  source: armada
  upstream: local
  notes: Fixes a livelock on the AYN Thor when a late IDLE_PATTERN_SENT interrupt latches after a DP unplug has gated the link clocks (#957).
- `patches/0627-phy-qcom-qmp-combo-leave-the-USB-PCS-alone-in-DP-only-mode.patch`
  source: https://lore.kernel.org/all/20261103135051.1668-1-26rote@gmail.com/
  upstream: https://lore.kernel.org/all/20261103135051.1668-1-26rote@gmail.com/
  notes: Variant of the v3 patch for kernels without the phy-next mux rework (89563a152973), which 7.2 and 7.3 lack, so in DP-only mode USB init/exit only take and drop the common reference and don't count the USB user, and the switch/reconfigure hunks are dropped. Fixes USB and then DP failing after an s2idle resume on the AYN Thor with a 4-lane DP sink attached (#959).
- `patches/0628-phy-qcom-qmp-combo-dont-disable-the-pipe-clock-when-USB-power-on-fails.patch`
  source: armada
  upstream: local
  notes: Fixes the pipe clock being disabled twice when the USB PCS times out (#959).
- `patches/0629-usb-dwc3-qcom-check-for-hcd-in-dwc3_qcom_read_usb2_speed.patch`
  source: https://lore.kernel.org/all/20261126051958.2983579-1-prashanth.k@oss.qualcomm.com/
  upstream: https://git.kernel.org/next/linux-next/c/d68a0893209244d922ce77d911a7a54b5ddf2abd

- `patches/0630-usb-dwc3-qcom-restore-UTMI-PIPE-clock-on-resume.patch`
  source: https://lore.kernel.org/all/20261027-dwc3-utmi-resume-v1-1-ca9f0aa65783@gmail.com/
  upstream: https://lore.kernel.org/all/20261027-dwc3-utmi-resume-v1-1-ca9f0aa65783@gmail.com/
  notes: Prerequisite for 0631, which is based on it.

- `patches/0631-usb-dwc3-qcom-use-the-UTMI-clock-as-PIPE-clock-in-DisplayPort-only-modes.patch`
  source: https://lore.kernel.org/all/20261119124558.1548-3-26rote@gmail.com/
  upstream: https://lore.kernel.org/all/20261119124558.1548-3-26rote@gmail.com/
  notes: v4, applied unchanged. Only boards whose `usb_1` node has `mode-switch` use it (the Thor, through `dts/qcs8550-ayn-thor.dts.patch`). The dt-binding patch (1/2) is not needed to build. With 0627 the PHY stops the USB3 PIPE clock in DP-only mode; without this the controller then faults on the first s2idle resume (SMMU fault, xHCI Host System Error) and USB stays down until reboot (#959).

- `patches/0632-usb-dwc3-tell-xHCI-that-it-lost-its-state-when-the-core-is-powered-off.patch`
  source: https://git.kernel.org/next/linux-next/c/7de1b8c87e052a642447be77f2a7553e6016365a
  upstream: https://git.kernel.org/next/linux-next/c/7de1b8c87e052a642447be77f2a7553e6016365a
  notes: Context refreshed for 7.3, which lacks the neighbouring `skip_phy_init` field in `struct dwc3`.

- `dts/sm7750-retroidpocket-duo.dts`
  source: armada
  upstream: local
  notes: Standalone Duo board description using the shared IL97680A driver for the bottom panel, with three supplies and normal orientation.

- `dts/sm7750-retroidpocket-duo-lite-plus.dts`
  source: https://github.com/spycat88/os-build/blob/a1d66cddb35e90c4160afcb53f1ff874a9bfcdbd/kernel/dts/qcom/sm7750-retroidpocket-duo-lite-plus.dts
  upstream: unknown
  notes: Use Armada's Duo fallback, Android panel supply limits, a driver-managed touchscreen supply and distinct backlight names.

- `patches/1309-clk-qcom-eliza-support-pwm-on-gp1-and-gp3.patch`
  source: armada
  upstream: local

- `patches/1310-dt-bindings-describe-retroid-pocket-duo-lite-plus-and-touch.patch`
  source: armada
  upstream: local

- `patches/1311-drm-panel-add-the-retroid-pocket-duo-lite-plus-top-panel.patch`
  source: https://github.com/spycat88/os-build/blob/1d4ab5e4884522cb6e9755979778eb30caa12d07/kernel/patches/0563-drm-panel-add-the-retroid-pocket-duo-lite-plus-top-panel.patch
  upstream: unknown
  notes: Rebase panel registration and orientation lookup onto Linux 7.3 and shorten the vendor sequence comments.

- `patches/1312-drm-panel-add-the-retroid-pocket-duo-lite-plus-bottom-panel.patch`
  source: https://github.com/spycat88/os-build/blob/1d4ab5e4884522cb6e9755979778eb30caa12d07/kernel/patches/0564-drm-panel-add-the-retroid-pocket-duo-lite-plus-bottom-panel.patch
  upstream: unknown
  notes: Rebase panel registration and orientation lookup onto Linux 7.3 and shorten the vendor sequence comments.

- `patches/1313-pwm-clk-park-the-line-in-its-sleep-state-at-zero-duty.patch`
  source: https://github.com/spycat88/os-build/blob/1d4ab5e4884522cb6e9755979778eb30caa12d07/kernel/patches/0695-pwm-clk-park-the-line-in-its-sleep-state-at-zero-duty.patch
  upstream: unknown

- `patches/1314-input-himax_hx83112b-add-hx83112a.patch`
  source: https://github.com/ROCKNIX/distribution/blob/19d2594377f2a5bc529918278f33d40edf2c2c62/projects/ROCKNIX/devices/SM6115/patches/linux/0064-input-himax_hx83112b-add-hx83112a.patch
  upstream: unknown

- `patches/1315-input-himax-hx83112b-follow-the-panel.patch`
  source: https://github.com/spycat88/os-build/blob/a1d66cddb35e90c4160afcb53f1ff874a9bfcdbd/kernel/patches/0734-input-himax-hx83112b-follow-the-panel.patch
  upstream: unknown

- `patches/1316-input-himax-support-vdd-and-label.patch`
  source: armada
  upstream: local

- `patches/1317-input-rsinput-add-digital-triggers.patch`
  source: https://github.com/ROCKNIX/distribution/blob/19d2594377f2a5bc529918278f33d40edf2c2c62/projects/ROCKNIX/devices/SM4450/patches/linux/0059-input-rsinput-add-digital-triggers.patch
  upstream: unknown
  notes: Rebase the receive buffer and force feedback context onto Armada's rsinput stack.

- `patches/1318-input-aw86927-support-the-aw8692x-family-and-vendor-waveform-libraries.patch`
  source: https://github.com/spycat88/os-build/blob/1d4ab5e4884522cb6e9755979778eb30caa12d07/kernel/patches/0772-input-aw86927-support-the-aw8692x-family-and-vendor-waveform-libraries.patch
  upstream: unknown

- `patches/1100-drm-msm-a6xx-fix-a730-hwcg.patch`
  source: https://git.kernel.org/torvalds/c/01bcc0398f43099acb407a6067481e635c3e1b84
  upstream: https://git.kernel.org/torvalds/c/01bcc0398f43099acb407a6067481e635c3e1b84





- `patches/1105-dt-bindings-clock-eliza-gpucc.patch`
  source: https://git.kernel.org/torvalds/c/26461dcf5de1a3645bf9bdb1558f12ea20df991f
  upstream: https://git.kernel.org/torvalds/c/26461dcf5de1a3645bf9bdb1558f12ea20df991f

- `patches/1106-clk-qcom-add-eliza-gpucc.patch`
  source: https://git.kernel.org/torvalds/c/4cfe35f2ef21c4b6281d8b73fdbabaa6a8aa1440
  upstream: https://git.kernel.org/torvalds/c/4cfe35f2ef21c4b6281d8b73fdbabaa6a8aa1440
  notes: Makefile context refreshed for Linux 7.3's Eliza video clock entry; driver unchanged.

- `patches/1107-arm64-dts-qcom-eliza-gpu-clock.patch`
  source: https://lore.kernel.org/r/20260806-eliza-mm-cc-v9-v10-10-6ba52dd14343@oss.qualcomm.com
  upstream: https://lore.kernel.org/r/20260806-eliza-mm-cc-v9-v10-10-6ba52dd14343@oss.qualcomm.com
  notes: Extracted only the GPUCC header and node from the multimedia clock series; camera/video controllers omitted. GPU clock and power-domain definitions unchanged.

- `patches/1108-arm64-dts-qcom-eliza-gpu-smmu.patch`
  source: https://git.kernel.org/torvalds/c/0cb81794dea5b236122578bd49e3e6bfdc6adf87
  upstream: https://git.kernel.org/torvalds/c/0cb81794dea5b236122578bd49e3e6bfdc6adf87

- `patches/1109-arm64-dts-qcom-eliza-gpu.patch`
  source: https://git.kernel.org/torvalds/c/5cc169156d877a4aa947092dd3c9dbd784d62f93
  upstream: https://git.kernel.org/torvalds/c/5cc169156d877a4aa947092dd3c9dbd784d62f93

- `patches/1110-arm64-dts-qcom-eliza-gpu-cooling.patch`
  source: https://git.kernel.org/torvalds/c/c53d30b2814e0f0215cdafe9ccf691eace2949ff
  upstream: https://git.kernel.org/torvalds/c/c53d30b2814e0f0215cdafe9ccf691eace2949ff
  notes: Include context refreshed for Linux 7.3; GPU thermal trips and cooling maps unchanged.

- `patches/1111-drm-panel-vtdr6130-add-pocket-duo.patch`
  source: Armada implementation from the unit's Android panel properties.
  upstream: No.



- `patches/1114-remoteproc-qcom-add-eliza-wpss.patch`
  source: Armada; existing Linux Milos/SC7280 WPSS support and Qualcomm Kera downstream sources, checked against the Duo Android FDT.
  upstream: No.
  notes: Reuses the PAS driver with auto_boot=false. Adds the WPSS firmware processor support used by the WCN7750 ath12k backport.

- `patches/1115-drm-msm-a6xx-mask-unhandled-rbbm-interrupts.patch`
  source: armada
  upstream: local
  notes: A6XX/A7XX_INT_MASK enable sources a6xx_irq() never handles; one re-asserting on a hung A722 stormed CPU0 and froze the Duo. Masks each unhandled bit the first time it fires, with a rate-limited warning; hw_init restores the mask.

- `patches/1116-drm-msm-a6xx-set-up-a722-without-a-bv-pipe.patch`
  source: armada
  upstream: local
  notes: Follows KGSL's gen7 no-concurrent-binning setup: GRAS/SP_NC_MODE_CNTL restored from the static list, no per-pipe GRAS entries, no BV/LPAC registers.

- `patches/1140-wifi-ath12k-move-MSI-state-from-ath12k-pci-to-ath12k-base.patch`
  source: https://github.com/RetroidPocket/linux/commit/be7f234a62cd0a47ce043fa9329faaef509eb030
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support. Move the existing WCN7860 MSI reference as well.

- `patches/1141-wifi-ath12k-share-the-register-window-geometry-with-the-core.patch`
  source: https://github.com/RetroidPocket/linux/commit/d1ef16ccc3d1c67d590986e51f15d3cbb5797942
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1142-wifi-ath12k-let-the-MSI-CE-DP-IRQ-setup-serve-platform-devices.patch`
  source: https://github.com/RetroidPocket/linux/commit/f2c4631acf1e6a497cee3610d1bcddbe13d1a75c
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1143-wifi-ath12k-allow-receive-only-services-in-map-service-to-pipe.patch`
  source: https://github.com/RetroidPocket/linux/commit/7dae8198ef2133b30fadc1f2ac312031dab3d2ee
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1144-wifi-ath12k-keep-the-CE-interrupt-mask-balanced-across-restarts.patch`
  source: https://github.com/RetroidPocket/linux/commit/ca800f8cd0e2b19ffca0df6a5fdbeea312ddb479
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1145-wifi-ath12k-add-an-optional-cfg-static-window-hif-op.patch`
  source: https://github.com/RetroidPocket/linux/commit/bdbf8cc0bb5a31a32251f9cdc8718fba2c500373
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1146-wifi-ath12k-take-the-shadow-register-base-from-hw-params.patch`
  source: https://github.com/RetroidPocket/linux/commit/7d9b6f2688952f71b4125cdb2974054330823609
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1147-wifi-ath12k-support-targets-with-fixed-firmware-memory.patch`
  source: https://github.com/RetroidPocket/linux/commit/444bb9b352908ce84ab7425a1e747772bc7ec6da
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1148-wifi-ath12k-cap-the-shadow-register-configuration-at-38-entries.patch`
  source: https://github.com/RetroidPocket/linux/commit/364880382bfaa6ed1c96522dd9070dfd8ebc6d94
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1149-wifi-ath12k-add-the-QMI-device-info-request.patch`
  source: https://github.com/RetroidPocket/linux/commit/c8d5b4abbc9af8fa3e1d4fc8fd530bb3f6353677
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1150-wifi-ath12k-send-ddr-range-and-gpio-info-in-host-cap.patch`
  source: https://github.com/RetroidPocket/linux/commit/814e706988b98ca39714133980021b39ae3f7403
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support. Keeps Linux 7.3's dynamic_mem_support TLV alongside gpio_info, and sizes the host-capability message for both.

- `patches/1151-wifi-ath12k-support-cold-boot-calibration.patch`
  source: https://github.com/RetroidPocket/linux/commit/2f10dd06904a0af0897bdaa00dcb2e17cffe6b0d
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support. Use Armada's QMI constants and reuse Armada 0040 for QDSS download.

- `patches/1152-wifi-ath12k-track-the-firmware-generation-across-recovery.patch`
  source: https://github.com/RetroidPocket/linux/commit/f23d44355701c909ab63a3253644af114eb0427c
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1153-wifi-ath12k-add-ath12k-core-firmware-crashed.patch`
  source: https://github.com/RetroidPocket/linux/commit/ef330ed2a7cdbd5ae20ee89ec26f62dda1623822
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1154-wifi-ath12k-stop-touching-srngs-after-the-HAL-is-torn-down.patch`
  source: https://github.com/RetroidPocket/linux/commit/5c301a42fc1d833eca66ed8dc5d58a650b3bd66c
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1155-wifi-ath12k-tolerate-a-missing-hwmon-device-on-thermal-cleanup.patch`
  source: https://github.com/RetroidPocket/linux/commit/ecda60ed15f6d05dc2648bf28eb50e0bef800f73
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1156-wifi-ath12k-guard-the-link-peer-table-against-concurrent-teardown.patch`
  source: https://github.com/RetroidPocket/linux/commit/1877d7230554c26f9558b215d0349253df378f5e
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1157-wifi-ath12k-add-the-WCN7750-copy-engine-configuration.patch`
  source: https://github.com/RetroidPocket/linux/commit/c560f20177338be2a376b24e927574e1e0e207f2
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support.

- `patches/1158-wifi-ath12k-add-WCN7750-hw1-0.patch`
  source: https://github.com/RetroidPocket/linux/commit/a432a615be0498793cde6a7524a2746e547c87e6
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support. Omit supports_cong_ctrl_max_msdus, which defaults to false as the reference sets it.

- `patches/1159-wifi-ath12k-ahb-add-the-WCN7750-hybrid-bus-transport.patch`
  source: https://github.com/RetroidPocket/linux/commit/69b93ff4671eb07c1e81015ed3a0ccc106486a02
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Rebased onto Armada Linux 7.3; retain existing WCN7860 and QDSS support. Keep Linux 7.3's IPQ probe and UserPD paths, including its rproc_info locking and descriptor table; add only the WCN7750 branch. The AHB ext NAPI cleanup from 7.3.8 is skipped on the WCN7750 path, where ath12k_pci_free_irq() already frees those NAPIs.

- `patches/1160-wifi-ath12k-unwind-WCN7750-probe-failures.patch`
  source: Armada; review of the RetroidPocket hybrid-bus transport.
  upstream: No.
  notes: Propagates PDC errors and unmaps MSI on probe failure.

- `patches/1161-dt-bindings-net-wireless-describe-WCN7750-resources.patch`
  source: Armada; RetroidPocket WCN7750 driver and board resources.
  upstream: No.
  notes: Documents the hybrid-bus resources in place of the experimental supplies-only binding.

- `patches/1162-scsi-ufs-ufs-qcom-add-Eliza-match-data.patch`
  source: https://github.com/RetroidPocket/linux/commit/1213eb175774de1f4ba6577a4329bba58729840d
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Reuses SM8550 match data for Eliza's lack of PHY retention and legacy-doorbell capability quirk. Refreshed context for Armada's SM8750 entry; driver change otherwise unchanged.

- `patches/1163-dt-bindings-ufs-allow-Eliza-legacy-doorbell-mode.patch`
  source: Armada; RetroidPocket Duo UFS configuration.
  upstream: No.
  notes: Allows the Eliza board to omit MCQ resources while preserving Nord's requirement.

- `patches/1164-arm64-dts-qcom-eliza-add-i2c6.patch`
  source: https://github.com/RetroidPocket/linux/commit/aaa9c19f21f7c651f4a5dd270170f5862b6cabc0
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.

- `patches/1166-Bluetooth-qca-add-WCN7750-support.patch`
  source: https://github.com/RetroidPocket/linux/commit/762bc03f0c4863bad8b935e844cc570517314784
  upstream: RetroidPocket downstream tree, not confirmed merged in mainline.
  notes: Context refreshed for Armada's WCN7860 support, which is retained. Uses ORN firmware from the existing atheros-firmware package.

- `patches/1167-drm-msm-dpu-enable-eliza-inline-rotation.patch`
  source: armada
  upstream: local
  notes: Adds inline rotation for Eliza

- `patches/1168-drm-msm-dpu-enable-eliza-lutdma.patch`
  source: armada
  upstream: local
  notes: Enables LUTDMA for Eliza, matching downstream kera (https://git.codelinaro.org/clo/la/platform/vendor/opensource/display-devicetree/-/blob/1c5de2a5c1743f0693d3b0ca5ff7ca158627fc6b/display/kera-sde-common.dtsi). Needs `0068`.

- `patches/1169-arm64-dts-qcom-eliza-dpu-lutdma.patch`
  source: armada
  upstream: local
  notes: Maps the Eliza DPU LUTDMA registers. Needs `0069`.





- `patches/1174-ASoC-qcom-enable-quaternary-jack.patch`
  source: https://github.com/RetroidPocket/linux/commit/19e15b7d6f340dd636e54eb5b39a2991453d8ad5
  upstream: unknown
  notes: Context refreshed for Linux 7.3's LPI_MI2S_RX_0 case.

- `patches/1175-ASoC-qcom-configure-eliza-mi2s-clocks.patch`
  source: https://github.com/RetroidPocket/linux/commit/592a27a5a0376a80db2271c6e97c4f7643b279d8
  upstream: unknown
  notes: Linux 7.3 already has the priv-data driven hw_params path, so this sets the Eliza flags as the reference commit does and applies the codec format and sysclk to every codec on the link, so both Duo speaker amplifiers get them. Only Eliza, Hawi and Maili set these flags; other cards are unchanged.

- `patches/1176-ASoC-es8326-enable-codec-supplies.patch`
  source: https://github.com/RetroidPocket/linux/commit/f8dfc9104b7c24de07fd839c1cc6468640f2e2a1
  upstream: unknown
  notes: Uses managed bulk regulator enable, propagating probe deferral and unwinding on probe failure/unbind.

- `patches/1177-dt-bindings-describe-eliza-audio-resources.patch`
  source: armada
  upstream: local


- `patches/1179-ASoC-qcom-fix-duo-speaker-slot-width.patch`
  source: armada; register definitions from https://github.com/awinic-driver/aw883xx/blob/main/aw883xx_pid_2066_reg.h
  upstream: local
- `patches/0085-ASoC-qcom-sc8280xp-restart-SoundWire-streams-across-system-suspend.patch`
  source: armada
  upstream: local
  notes: qcom_snd_sdw_prepare() skips a stream still marked prepared, so a SoundWire stream open across s2idle is never re-enabled and headphones come back thin and distorted. Tear the streams down in suspend_post and re-enable them in resume_pre. Needs 0528 and 0530.

- `patches/1180-ASoC-qcom-q6apm-allow-s32-playback.patch`
  source: armada
  upstream: local

- `patches/1181-cpufreq-dt-platdev-blocklist-eliza.patch`
  source: Armada
  upstream: local

- `patches/1182-arm64-dts-qcom-eliza-add-cpu-l3-scaling.patch`
  source: Armada
  upstream: local

- `patches/1183-wifi-ath12k-associate-WCN7750-as-HE-on-6-GHz.patch`
  source: armada
  upstream: local

- `patches/1184-arm64-dts-qcom-eliza-add-adsp-fastrpc.patch`
  source: armada
  upstream: local

- `patches/0515a-input-rsinput-accept-large-uart-batches.patch`
  source: armada
  upstream: local
  notes: Feed large UART receive batches through the existing frame reassembly buffer without dropping complete frames.

- `patches/1302-input-rsinput-support-retroid-pocket-duo.patch`
  source: armada
  upstream: local
  notes: Add configurable ADC references and share reset and supply sequencing between probe and resume; existing board defaults are retained.
- `patches/0848-media-iris-Add-Gen2-firmware-autodetect-and-fallback.patch`
  source: https://git.kernel.org/torvalds/c/a9ff6152780577176fa00fcfa3480e73285099e3
  upstream: unknown
- `patches/0857-ASoC-codecs-wcd939x-fix-ref-leak-and-NULL-deref-with.patch`
  source: https://git.kernel.org/next/linux-next/c/9003f8ad9c4ea1a9f645874ccba6eb77e923120c
  upstream: https://patch.msgid.link/20261020170341.1641325-5-val@packett.cool
- `patches/0859-ASoC-qcom-qdsp6-Add-an-error-handling-path-in-q6usb_.patch`
  source: https://git.kernel.org/next/linux-next/c/789a11cc2f983c1733d081da9a9ccbfc1789e319
  upstream: https://patch.msgid.link/68e28df174c8524bef54cb437e568afcb8a82e1e.1792834312.git.christophe.jaillet@wanadoo.fr
- `patches/1400-serial-qcom-geni-Fix-port_ida-handling-for-console-a.patch`
  source: https://git.kernel.org/torvalds/c/37d7703dbd6ab1303be7be8d1b18df26892a0ed9
  upstream: https://patch.msgid.link/20260828-master-v1-1-1f8afa5f82c2@oss.qualcomm.com
- `patches/1401-serial-qcom-geni-Avoid-double-free-of-PM-domain-list.patch`
  source: https://git.kernel.org/torvalds/c/4a86249c87ec07c0fa89671c39f7b3c1075394fc
  upstream: https://patch.msgid.link/20260901-probe_cleanup_uart-v1-1-0bc2b00c970e@oss.qualcomm.com
- `patches/1402-thermal-drivers-qcom-tsens-Widen-temperature-limits-.patch`
  source: https://git.kernel.org/torvalds/c/eca1247443d41f695c389e4109c2d7986f8fd95e
  upstream: https://patch.msgid.link/20260508100700.772985-3-priyansh.jain@oss.qualcomm.com
- `patches/1404-ASoC-codecs-wcd-mbhc-guard-against-NULL-cfg-in-typec.patch`
  source: https://git.kernel.org/next/linux-next/c/f138c329457a5016bac445e20e4dc28a1a08c554
  upstream: https://patch.msgid.link/20261020170341.1641325-4-val@packett.cool
- `patches/1405-drm-msm-a6xx-Reset-preemption-records-across-suspend.patch`
  source: https://git.kernel.org/torvalds/c/034b2e10481fa8900668eacea00bdb2efe2bc125
  upstream: https://patch.msgid.link/20261024-assorted-fixes-oct-v1-6-2977f974ddb7@oss.qualcomm.com
- `patches/1406-drm-msm-a6xx-Fix-stale-boot-up-BW-vote.patch`
  source: https://git.kernel.org/torvalds/c/0989920b0904cc27ee79dbcdc384aef49298bde3
  upstream: https://patch.msgid.link/20261024-assorted-fixes-oct-v1-3-2977f974ddb7@oss.qualcomm.com
- `patches/1407-drm-msm-devfreq-Record-idle_time-at-GPU-idle-onset.patch`
  source: https://git.kernel.org/torvalds/c/393dc23e41040a0ceba474135dc3f1fe23c2de59
  upstream: https://patch.msgid.link/20261024-assorted-fixes-oct-v1-4-2977f974ddb7@oss.qualcomm.com
- `patches/1408-drm-msm-a6xx-Fix-GMU-shutdown-idle-check.patch`
  source: https://git.kernel.org/torvalds/c/575c09d24b6b3759c4a15e6130788ac3dd7ca509
  upstream: https://patch.msgid.link/20261024-assorted-fixes-oct-v1-2-2977f974ddb7@oss.qualcomm.com
- `patches/1409-drm-msm-a6xx-Check-BX-dependency-vote-index.patch`
  source: https://git.kernel.org/torvalds/c/5933d2311e477e33c485c21e593d02f4190708ee
  upstream: https://patch.msgid.link/20261024-assorted-fixes-oct-v1-1-2977f974ddb7@oss.qualcomm.com
- `patches/1415-mmc-sdhci-msm-Initialize-the-local-ios-in-msm_toggle.patch`
  source: https://git.kernel.org/next/linux-next/c/d4ad97dd0c872bb6a31f1daed8911b568f5d1f58
  upstream: unknown
- `patches/1416-wifi-ath11k-Reject-short-management-RX-frames.patch`
  source: https://git.kernel.org/next/linux-next/c/9e15ccad0877c4a748bf2b817811a23f2d71bd92
  upstream: https://patch.msgid.link/20260926114037.3231795-1-yaojiale02@163.com
- `patches/1417-arm64-dts-qcom-sm8550-Add-missing-CPU7-3.36GHz-OPP.patch`
  source: https://git.kernel.org/next/linux-next/c/2fd7a169faf3a87cdc22a15bf55fb00cb621a522
  upstream: https://patch.msgid.link/20261104-sm8550-prime-3p36ghz-v1-1-c72630265379@dxdmail.cc
- `patches/1418-soc-qcom-pmic_pdcharger_ulog-Match-on-SoCCP.patch`
  source: https://git.kernel.org/next/linux-next/c/303b54549f40401b9c6e6036226b81a57ec9127c
  upstream: https://patch.msgid.link/20261104-topic-soccp_ulog-v1-1-e6e108ad049e@oss.qualcomm.com
- `patches/1419-ASoC-qcom-q6apm-lpass-dais-Reset-the-codec-DMA-chann.patch`
  source: https://git.kernel.org/next/linux-next/c/347e02073b08bfa66e5e200e5f4a0f28da45bfe5
  upstream: https://patch.msgid.link/20261018220857.16819-1-birk.skyum@pm.me
- `patches/1420-ASoC-qcom-q6apm-dai-close-the-graph-when-PCM-open-fa.patch`
  source: https://git.kernel.org/next/linux-next/c/2f85d1d2779e85ae3a415f48cbaa153caf242355
  upstream: https://patch.msgid.link/20261104024046.1508566-1-vulab@iscas.ac.cn
- `patches/1421-soc-qcom-mdt_loader-fix-off-by-one-heap-overflow-in-.patch`
  source: https://git.kernel.org/next/linux-next/c/3e0d5015fc90859ca8c3a2edacdbaad546969f54
  upstream: https://patch.msgid.link/20260912065651.59968-1-kennethkabogo2@gmail.com
- `patches/1422-arm64-dts-qcom-sm8750-Make-the-ADSP-remote-heap-no-m.patch`
  source: https://git.kernel.org/next/linux-next/c/730aae8cf388064ea5ff8df5293019f53a7422dc
  upstream: https://lore.kernel.org/all/20251209-sm8750-fastrpc-adsp-v3-1-ccfff49a8af9@linaro.org/
- `patches/1423-arm64-dts-qcom-sm8250-Make-the-ADSP-remote-heap-no-m.patch`
  source: https://git.kernel.org/next/linux-next/c/c5e78d1c30a53ca7130223c2c742c8840a8c9970
  upstream: https://lore.kernel.org/all/20260619-sm8250-audio-v1-1-8a76e033e209@oss.qualcomm.com/
- `patches/1424-soc-qcom-smp2p-Fix-out-of-bounds-with-incorrect-DTB-.patch`
  source: https://git.kernel.org/next/linux-next/c/be72e07d039377d1b4e07b54ec32908a4f63d3e4
  upstream: https://patch.msgid.link/20261102133531.173434-5-krzysztof.kozlowski@oss.qualcomm.com
- `patches/1425-soc-qcom-smp2p-Fix-possible-out-of-bounds-read-with-.patch`
  source: https://git.kernel.org/next/linux-next/c/72525c6d8cda880fce80d453493878c4dc12fe15
  upstream: https://patch.msgid.link/20261102133531.173434-6-krzysztof.kozlowski@oss.qualcomm.com
- `patches/1426-soc-qcom-cmd-db-Fix-probe-race-with-possible-ERR_PTR.patch`
  source: https://git.kernel.org/next/linux-next/c/12e45556d58ffddfa34e3bdbf65646b5fab06113
  upstream: https://patch.msgid.link/20261104151550.215604-2-krzysztof.kozlowski@oss.qualcomm.com
- `patches/1427-arm64-dts-qcom-sm8750-Set-snps-resume-hs-termination.patch`
  source: https://git.kernel.org/next/linux-next/c/20b95440076de4e62071fa68c4f20f7ecb533d2d
  upstream: https://patch.msgid.link/20261019021547.1694088-3-peter.chen@oss.qualcomm.com
- `patches/1428-arm64-dts-qcom-sm8750-Fix-iommu-stream-ID-masks-for-.patch`
  source: https://git.kernel.org/next/linux-next/c/afe52f52d645c31c201e1e575e781ccb50aa2848
  upstream: https://patch.msgid.link/20261029-sm8750-fix-sid-masks-v1-1-5ed50a1a0342@oss.qualcomm.com
- `patches/1429-scsi-ufs-qcom-Reprogram-ESI-after-a-host-controller-.patch`
  source: https://git.kernel.org/torvalds/c/b3da73f09499b34faf5c43c50e1d09e4286226de
  upstream: https://patch.msgid.link/20261022165006.1275-1-26rote@gmail.com
- `patches/1430-wifi-ath12k-fix-wrong-register-read-for-RU-start-ind.patch`
  source: https://git.kernel.org/next/linux-next/c/e49c1be5860334976e485777b97991aae9b4e8c7
  upstream: https://patch.msgid.link/20261030090906.298234-1-jtornosm@redhat.com
- `patches/1431-wifi-ath12k-Fix-potential-SRNG-configuration-leak-on.patch`
  source: https://git.kernel.org/next/linux-next/c/30cd6ad81f234ee01dc67b1d1166db94078edad5
  upstream: https://patch.msgid.link/20261104-db9e3c75b3-wifi-ath12k-1@mail.sdu.edu.cn
- `patches/1432-wifi-ath12k-register-regulatory-before-wiphy.patch`
  source: https://git.kernel.org/next/linux-next/c/47a3fcf741dccd7ac07d0668588640044fd1daae
  upstream: https://patch.msgid.link/20261105072451.1710800-11-johannes@sipsolutions.net
- `patches/1433-wifi-ath11k-register-regulatory-before-wiphy.patch`
  source: https://git.kernel.org/next/linux-next/c/d99a4ad49d951a65d50314e52cae5026cea453f1
  upstream: https://patch.msgid.link/20261105072451.1710800-10-johannes@sipsolutions.net
- `patches/1435-Bluetooth-hci_qca-Don-t-use-the-serdev-port-after-a-.patch`
  source: https://git.kernel.org/torvalds/c/45e28b01e4d06282d03f08888f09722709d4b552
  upstream: unknown
- `patches/1436-wifi-ath12k-fix-potential-OOB-access-due-to-unverifi.patch`
  source: https://git.kernel.org/next/linux-next/c/d709315edda1fe0742e1178a6085e1db69416af3
  upstream: https://patch.msgid.link/20261110-ath12k-logical-link-id-v5-1-26a3ed38db09@oss.qualcomm.com
- `patches/1438-pmdomain-qcom-rpmhpd-don-t-clamp-gfx-and-gmxc-before.patch`
  source: https://git.kernel.org/torvalds/c/89625a08484d9f671ad76c7ec7c345edad301885
  upstream: https://lore.kernel.org/r/179248663855.32151.9955864156939592299@gmail.com
- `patches/1439-ASoC-codecs-wcd-mbhc-v2-cancel-button-long-press-wor.patch`
  source: https://git.kernel.org/next/linux-next/c/5f702565496df30d4d5a568ad279344b5d274b6f
  upstream: https://patch.msgid.link/20261106114628.2555176-1-hj351016@gmail.com
- `patches/1440-cpuidle-psci-Skip-SET_SUSPEND_MODE-when-OSI-is-unsup.patch`
  source: https://git.kernel.org/torvalds/c/6cb66a7c4897f5011b954c7ed15ffa43c9a49bf9
  upstream: unknown
- `patches/1445-usb-dwc3-qcom-Check-for-L2-only-when-suspending-a-ho.patch`
  source: https://git.kernel.org/next/linux-next/c/b39754cc01e9afb9a1f3725c5e6a455584f35725
  upstream: https://patch.msgid.link/20260928-dwc3-qcom-l2-check-v1-1-43c5c6e97922@gmail.com
- `patches/1446-Input-pm8941-pwrkey-report-wakeup-events.patch`
  source: https://git.kernel.org/next/linux-next/c/53db6cbc9743195d34553b587bf825a8485194f4
  upstream: https://patch.msgid.link/20261123130336.1316006-1-mick@yoxcu.de
- `patches/1447-soundwire-bus-Hold-bus_lock-when-looking-up-slave-de.patch`
  source: https://git.kernel.org/next/linux-next/c/1cba791c9a1b34846d2c89da5220b5bdb8d32539
  upstream: https://patch.msgid.link/20261123075522.405347-2-lee@kernel.org
- `patches/1448-soundwire-stream-Prevent-m_rt_count-underflow-in-sdw.patch`
  source: https://git.kernel.org/next/linux-next/c/9706b821199eed1189d7ec9b17625ca07abe5248
  upstream: https://patch.msgid.link/20261123075522.405347-4-lee@kernel.org
- `patches/1449-soundwire-qcom-Prevent-pconfig-buffer-overflow-in-qc.patch`
  source: https://git.kernel.org/next/linux-next/c/d9ea256ee889f3db9f0bd07ce5d114ce92e31b4f
  upstream: https://patch.msgid.link/20261123075522.405347-7-lee@kernel.org
- `patches/1451-ASoC-aw88166-fix-clearing-of-SYSCTRL-bits.patch`
  source: https://git.kernel.org/next/linux-next/c/da290cad79b6e11bc6fb995ad2087f3eb54ecff8
  upstream: https://patch.msgid.link/SN6PR19MB2303CBDAF11DF2405D138159FC792@SN6PR19MB2303.namprd19.prod.outlook.com
- `patches/1452-drm-msm-a6xx-fall-back-to-MX-when-gmxc.lvl-has-no-le.patch`
  source: https://git.kernel.org/next/linux-next/c/ccf17fee1636d8bad77b28a0a2d2cebc201b6d90
  upstream: https://patch.msgid.link/20261030192014.694393-1-tyler.baker@oss.qualcomm.com
- `patches/1453-drm-msm-adreno-Fix-PROTECT-span-length.patch`
  source: https://git.kernel.org/next/linux-next/c/62fc77a2c13a48ddc57e95ecd0f8f4e49080853e
  upstream: https://patch.msgid.link/20261109142111.256630-9-robin.clark@oss.qualcomm.com
- `patches/1454-drm-msm-Report-no-GPU-time-for-a-submit-killed-by-ha.patch`
  source: https://git.kernel.org/next/linux-next/c/cfb315f8c8db95a01a783f80dcea377fb5b12b5d
  upstream: https://patch.msgid.link/20261031-a5xx-submit-stats-v1-1-16a67ac96edd@gmail.com
- `patches/1455-drm-msm-Keep-objects-of-queued-VM_BIND-unmaps-busy.patch`
  source: https://git.kernel.org/next/linux-next/c/dca2f1b25860f8caa0406f858e76a3a21671a012
  upstream: https://patch.msgid.link/20261111080619.244138-1-julius@bairaktaris.de
- `patches/1456-soc-qcom-aoss-Fix-the-prevent_aoss_sleep-message.patch`
  source: https://git.kernel.org/next/linux-next/c/a88cf74149900b120a456bdbfe90a2a5b0018e73
  upstream: https://patch.msgid.link/20261201-qcom-aoss-prevent-sleep-v1-1-aaf987147148@pm.me
- `patches/1457-soc-qcom-aoss-fix-cooling-device-use-after-free-on-t.patch`
  source: https://git.kernel.org/next/linux-next/c/94281d663d9129d907e24506fbd905adecd4a102
  upstream: https://patch.msgid.link/20261128-b4-aoss_cooling_upstream-v1-1-55c1b0578582@oss.qualcomm.com
- `patches/1458-drm-msm-a8xx-Fix-1-2b-alpha-filtering-precision.patch`
  source: https://git.kernel.org/torvalds/c/6e0bbda7b97bc8fa60ec2a3b43732f4033142109
  upstream: https://patch.msgid.link/20261104212048.21010-1-robin.clark@oss.qualcomm.com
  notes: Backported: on 7.3 the gen8 register lists are still in a6xx_catalog.c, so the bit is set on the A830, X2-85, A810 and A840 entries there; A845/A850 are not in this tree.
- `patches/1459-arm64-pi-Add-an-ISB-after-mapping-the-FDT-in-the-ini.patch`
  source: https://git.kernel.org/torvalds/c/98032adcb615473d3948f79f7b251d5be2ee6233
  upstream: https://git.kernel.org/torvalds/c/98032adcb615473d3948f79f7b251d5be2ee6233
- `patches/1460-arm64-mm-Add-an-ISB-after-remapping-the-KPTI-page-ta.patch`
  source: https://git.kernel.org/torvalds/c/bd63a4741f50844b3f8c2e1159affbf0a44aaa9d
  upstream: https://git.kernel.org/torvalds/c/bd63a4741f50844b3f8c2e1159affbf0a44aaa9d
- `patches/1461-arm64-mm-Don-t-defer-the-barriers-when-installing-a-.patch`
  source: https://git.kernel.org/torvalds/c/bb60ce2c3674ebdb803ff2bce0c0b6f30c80de4c
  upstream: https://git.kernel.org/torvalds/c/bb60ce2c3674ebdb803ff2bce0c0b6f30c80de4c
- `patches/1462-arm64-fixmap-fix-missing-break-before-make-in-__set_.patch`
  source: https://git.kernel.org/torvalds/c/18817028301de963a3a25f6d7d652d1d3b79f570
  upstream: https://git.kernel.org/torvalds/c/18817028301de963a3a25f6d7d652d1d3b79f570
- `patches/1463-usb-dwc3-fix-use-of-destroyed-dwc-connect_mutex-on-g.patch`
  source: https://git.kernel.org/torvalds/c/b2fdb6d0bb146b84479262492cc94796b4d528a6
  upstream: https://patch.msgid.link/20261001213905.3290308-1-m.szyprowski@samsung.com
- `patches/1464-usb-dwc3-host-fix-dangling-xhci-pointer-on-init-fail.patch`
  source: https://git.kernel.org/torvalds/c/a3fee4e3cebe7094864b0c9d0a6176fc7941ff45
  upstream: https://patch.msgid.link/20260905164448.209348-1-davidcollin899@gmail.com
- `patches/1465-usb-dwc3-host-fix-props-overflow-when-all-quirks-are.patch`
  source: https://git.kernel.org/torvalds/c/81cd3d5170197e618526927d23619ae6ca22a2ae
  upstream: https://patch.msgid.link/20260905164448.209348-2-davidcollin899@gmail.com
- `patches/1466-pinctrl-qcom-fix-incorrect-pull-up-reporting.patch`
  source: https://git.kernel.org/torvalds/c/590058e6f640a79ea0ad114cd4213a4e4df27d07
  upstream: https://patch.msgid.link/20261113-qcom-pinctrl-msm-i2c-pull-up-v1-1-0eaf5c154441@oss.qualcomm.com
- `patches/1467-pinctrl-qcom-spmi-gpio-don-t-cache-new-config-until-.patch`
  source: https://git.kernel.org/torvalds/c/21d7ff7d6531b3420727539f04470ddae499592b
  upstream: https://patch.msgid.link/20261110-qcom-spmi-gpio-cache-sync-v1-1-190440d0ef3e@oss.qualcomm.com
- `patches/1468-scsi-ufs-core-Disable-exception-work-before-removing.patch`
  source: https://git.kernel.org/torvalds/c/f38b29f3e677050bd3ea6f23b270934cad181dd3
  upstream: https://patch.msgid.link/20261127072503.3922964-1-shunsheng1218@gmail.com
- `patches/1469-ASoC-qcom-audioreach-Fix-payload_size-in-audioreach_.patch`
  source: https://git.kernel.org/torvalds/c/394e1d6c5edeb9c48c7e550202c732763c061ccd
  upstream: https://patch.msgid.link/20261206-audioreach-shmem-payload-size-v1-1-9a61f46e9bb2@gmail.com
- `patches/1470-usb-typec-ucsi-Leave-the-mux-to-the-altmode-driver-f.patch`
  source: https://git.kernel.org/torvalds/c/776fae6cb47633b4b718322a421a88d0755120b8
  upstream: https://patch.msgid.link/20261103135046.1654-1-26rote@gmail.com
- `patches/1471-misc-fastrpc-avoid-duplicate-DMA-mappings-in-fastrpc.patch`
  source: https://git.kernel.org/torvalds/c/f116b7202308edfe857ce95e9de5f806fbb6448e
  upstream: https://patch.msgid.link/20261127104354.8452-7-srini@kernel.org
- `patches/1472-drm-msm-Check-drm_sched_entity_init-return-value.patch`
  source: https://git.kernel.org/torvalds/c/91de241e22f52a3ac44634e68133306444587231
  upstream: https://lore.kernel.org/r/20261203143807.7404-1-tvrtko.ursulin@igalia.com
- `patches/1473-i2c-qcom-geni-Clear-dma_buf-pointer-after-releasing-.patch`
  source: https://git.kernel.org/torvalds/c/fbfde1cf74356d8f400ca672c4930f475a9b3fc6
  upstream: https://patch.msgid.link/20261208163248.1658285-3-lee@kernel.org
- `patches/1474-pinctrl-qcom-sm8750-add-the-I2C-strong-pull-up-bit.patch`
  source: https://git.kernel.org/next/linux-next/c/88518457ca9a2d306ecc71135b1789833b02e0aa
  upstream: https://patch.msgid.link/20261205-upstream3-pinctrl-sm8750-i2c-pull-v1-1-38077e9a2d42@gmail.com
- `patches/1475-pinctrl-qcom-lpass-lpi-Don-t-touch-reserved-pins.patch`
  source: https://git.kernel.org/next/linux-next/c/c871c47ef4a324764275fe36e05b5cc92e73588d
  upstream: https://patch.msgid.link/20261205140200.1120850-1-gabin278@gmail.com
- `patches/1476-arm64-dts-qcom-sm8750-mark-the-ADSP-fastrpc-node-as-.patch`
  source: https://git.kernel.org/next/linux-next/c/6b032524be16fd2c869f767e1f52c847fec3278f
  upstream: https://patch.msgid.link/20261111035731.940893-1-xiaqinghuan@mail.ustc.edu.cn
- `patches/1477-arm64-dts-qcom-sm8750-add-cpu-OPP-table-with-DDR-and.patch`
  source: https://git.kernel.org/next/linux-next/c/d3fca61fa36db3c085d7c6cce05c97245db23309
  upstream: https://patch.msgid.link/20261209-sm8750-ddr-bw-scaling-v2-1-809197124146@gmail.com
- `patches/1478-arm64-dts-qcom-sm8550-fix-the-swr2-port-configuratio.patch`
  source: https://git.kernel.org/next/linux-next/c/0d3ab4b8d41e6f0e90a51fa8b8c7db8c232a50fc
  upstream: https://patch.msgid.link/20261213140700.11366-1-zy349931@163.com
- `patches/1479-soc-qcom-aoss-bound-the-cooling-devices-to-the-bindi.patch`
  source: https://git.kernel.org/next/linux-next/c/7e497fd52fa2220f1e64bb8360f0ae982f217476
  upstream: https://patch.msgid.link/20261128-b4-aoss_cooling_upstream-v1-2-55c1b0578582@oss.qualcomm.com
- `patches/1480-soc-qcom-smp2p-Reset-the-last-values-only-when-the-r.patch`
  source: https://git.kernel.org/next/linux-next/c/954c2b1bbd77ffe4777f664931f65b00a8362b59
  upstream: https://patch.msgid.link/20261125-smp2p-ssr-reset-v1-1-ed442ed77950@gmail.com
- `patches/1481-soc-qcom-geni-se-Leave-resource-management-to-protoc.patch`
  source: https://git.kernel.org/next/linux-next/c/154677066dfbaa852e9e22745fb848932e40bd52
  upstream: https://patch.msgid.link/20261025-gen-se-remove-resources-handling-v1-1-e81da6707b5f@oss.qualcomm.com
- `patches/1482-soc-qcom-llcc-qcom-Fix-SM8750-settings.patch`
  source: https://git.kernel.org/next/linux-next/c/b30e0cbc96fdce04dc865b4f0f9dda9e58582de9
  upstream: https://patch.msgid.link/20261113-topic-8750_llcc-v1-1-6536cb46d7fe@oss.qualcomm.com
- `patches/1483-soc-qcom-geni-se-skip-the-program-RAM-on-minicore-en.patch`
  source: https://git.kernel.org/next/linux-next/c/0a8d0f1df197050df6652410b30cf8ad8634e9e0
  upstream: https://patch.msgid.link/20261114-geni-minicore-v1-1-a825dd549664@oss.qualcomm.com
- `patches/1484-soc-qcom-geni-se-Silence-firmware-load-warnings-duri.patch`
  source: https://git.kernel.org/next/linux-next/c/d9e7e79f8cc9ad67380f7ff89f2f17472495d6e8
  upstream: https://patch.msgid.link/20261209-silence-firmware-load-warnings-during-probe-v2-2-191c705985e5@oss.qualcomm.com
- `patches/1485-firmware-qcom-scm-Keep-VMIDs-32-in-qcom_scm_assign_m.patch`
  source: https://git.kernel.org/next/linux-next/c/ad767897c007a980b91c9c36a1aafe9a66ddba35
  upstream: https://patch.msgid.link/20261211145753.4046323-1-ramonjesusmiranda@gmail.com
- `patches/1486-soc-qcom-apr-Flush-RX-workqueue-on-device-removal.patch`
  source: https://git.kernel.org/next/linux-next/c/d585740aaf1049fdd2ff033a5f259e41abb2947b
  upstream: https://patch.msgid.link/20261213-apr-gpr-callback-races-v1-2-64cd546c3a65@gmail.com
- `patches/1487-PCI-qcom-Skip-ASPM-enablement-walk-on-resume.patch`
  source: https://git.kernel.org/next/linux-next/c/50844983934e98872a242b471a27e659f8bf7891
  upstream: https://patch.msgid.link/20261126-qcom-aspm-resume-v1-1-a34625656e92@oss.qualcomm.com
- `patches/1488-media-qcom-iris-fix-PAS-ID-passed-to-set_remote_stat.patch`
  source: https://git.kernel.org/next/linux-next/c/0c2909489d47116e222fba5aa1c82984bb1bdac5
  upstream: https://git.kernel.org/next/linux-next/c/0c2909489d47116e222fba5aa1c82984bb1bdac5
- `patches/1489-media-iris-Fix-runtime-PM-reference-imbalance-on-fai.patch`
  source: https://git.kernel.org/next/linux-next/c/bb4e2b75d529e0b2b73834bc74d4a570aa6e59c6
  upstream: https://git.kernel.org/next/linux-next/c/bb4e2b75d529e0b2b73834bc74d4a570aa6e59c6
- `patches/1490-Revert-media-iris-reject-open-when-the-session-limit.patch`
  source: https://git.kernel.org/next/linux-next/c/2da513b37dda3fa8ae0ebf0a321a0bba82a75bb0
  upstream: https://git.kernel.org/next/linux-next/c/2da513b37dda3fa8ae0ebf0a321a0bba82a75bb0
- `patches/1491-media-iris-Fix-out-of-bounds-read-in-timestamp-metad.patch`
  source: https://git.kernel.org/next/linux-next/c/086c6d3d2b4b168cd49a1f6484928051b556b2f3
  upstream: https://git.kernel.org/next/linux-next/c/086c6d3d2b4b168cd49a1f6484928051b556b2f3
- `patches/1492-PM-runtime-Add-memory-barrier-before-reading-last_bu.patch`
  source: https://git.kernel.org/next/linux-next/c/747588f60342a50462aa97378419869dc9db89aa
  upstream: https://patch.msgid.link/14142601.uLZWGnKmhe@rafael.j.wysocki
- `patches/1493-PM-runtime-Avoid-suspends-without-respecting-autosus.patch`
  source: https://git.kernel.org/next/linux-next/c/f25af755f2fec73811d416be7a06f8fc7365e971
  upstream: https://patch.msgid.link/3450859.44csPzL39Z@rafael.j.wysocki
- `patches/1494-PM-runtime-Update-last_busy-in-all-rpm_idle-paths.patch`
  source: https://git.kernel.org/next/linux-next/c/236d545edb010930b8b6cc5ff6c535643044dda6
  upstream: https://patch.msgid.link/2373315.iZASKD2KPV@rafael.j.wysocki
- `patches/1495-PM-devfreq-Resume-at-the-frequency-from-before-suspe.patch`
  source: https://git.kernel.org/next/linux-next/c/b935dea2d6f51be9a95a2da9d5680dc83382ff9d
  upstream: https://git.kernel.org/next/linux-next/c/b935dea2d6f51be9a95a2da9d5680dc83382ff9d
- `patches/1496-PM-devfreq-Fall-back-to-previous_freq-when-get_cur_f.patch`
  source: https://git.kernel.org/next/linux-next/c/137eb7b2be81f5fb33cb6ed11ce04ee73c01db4a
  upstream: https://git.kernel.org/next/linux-next/c/137eb7b2be81f5fb33cb6ed11ce04ee73c01db4a
- `patches/1497-thermal-drivers-qcom-tsens-Validate-the-sensor-count.patch`
  source: https://git.kernel.org/next/linux-next/c/bdec89b78a84d5175e16e4145424d6f0d197f7cc
  upstream: https://patch.msgid.link/20261021085749.3786101-2-daniel.lezcano@oss.qualcomm.com
- `patches/1498-thermal-drivers-qcom-tsens-Do-not-arm-a-threshold-ou.patch`
  source: https://git.kernel.org/next/linux-next/c/2a8c260939f30e36c0b88bdbc4128296d4139889
  upstream: https://patch.msgid.link/20261206230508.629715-1-julius@bairaktaris.de
- `patches/1499-Bluetooth-hci_qca-Cancel-memdump-work-items-in-qca_c.patch`
  source: https://git.kernel.org/next/linux-next/c/691e6bfc2ecdcacb1f236f7d34b6e49e6db9186c
  upstream: https://git.kernel.org/next/linux-next/c/691e6bfc2ecdcacb1f236f7d34b6e49e6db9186c
- `patches/1500-drm-msm-adreno-Fix-invalid-drvdata-typecast-in-adren.patch`
  source: https://git.kernel.org/next/linux-next/c/c7bef0a5cc4d5fb0eeb72db4d0b79e139f4266fe
  upstream: https://patch.msgid.link/20261030-gmu-sync-state-fix-v2-1-89d3082d97af@oss.qualcomm.com
  notes: Backported: 7.3 has no msm_separate_gpu_kms_components(), so adreno_remove() tests msm_gpu_no_components() as adreno_probe() does.
- `patches/1501-drm-msm-dp-don-t-take-extra-references-on-multiple-p.patch`
  source: https://git.kernel.org/next/linux-next/c/c354a5ff0cefaee55e156bed0ddaf5599b5f0c9f
  upstream: https://lore.kernel.org/r/20261024-hpd-irq-events-v8-6-6ee949e7a384@oss.qualcomm.com
- `patches/1502-drm-msm-dp-don-t-gate-link-training-fallback-on-the-.patch`
  source: https://git.kernel.org/next/linux-next/c/1356a1657bf64539373202130fef924de36acb05
  upstream: https://lore.kernel.org/r/20261005131432.22840-2-jean-francois.bobier@laposte.net
- `patches/1503-drm-msm-dp-validate-modes-against-the-trained-link-n.patch`
  source: https://git.kernel.org/next/linux-next/c/d0fa875da621563ce8cc03a315eea717dc152e1f
  upstream: https://lore.kernel.org/r/20261005155615.32923-1-jean-francois.bobier@laposte.net
- `patches/1504-drm-msm-dpu-count-the-pending-frame-before-kicking-i.patch`
  source: https://git.kernel.org/next/linux-next/c/656e6073024eb9b9b96fa60e3bb634fb62d09438
  upstream: https://lore.kernel.org/r/20261013172703.12273-1-me@michaelburch.net
- `patches/1505-drm-msm-dsi-clear-the-DMA-buffer-pointer-after-freei.patch`
  source: https://git.kernel.org/next/linux-next/c/96534b514f32a90ee6eb940ae6b5cd718e7cb446
  upstream: https://lore.kernel.org/r/179458248277.51880.11276326781897812340.msm-dsi-double-free@michaelmcallister.org
- `patches/1506-drm-msm-dsi-Fix-double-put-of-the-PHY-device-on-prob.patch`
  source: https://git.kernel.org/next/linux-next/c/0aa12ba88813d11ffe01f653b070032ab5ec18db
  upstream: https://lore.kernel.org/r/20261127-upstream2-msm-dsi-phy-ref-v2-1-be82aab71166@gmail.com
- `patches/1507-drm-msm-dp-stop-the-rate-set-fallback-at-the-lowest-.patch`
  source: https://git.kernel.org/next/linux-next/c/57194293016a56f974561411e4022f82094a08aa
  upstream: https://lore.kernel.org/r/20261120192050.73315-3-jesse.casco@gmail.com
- `patches/1508-drm-msm-dsi-Fix-TX-buffer-pin-leak-on-command-transf.patch`
  source: https://git.kernel.org/next/linux-next/c/7026f9d394938e152735683f6670f00b18ce86ee
  upstream: https://lore.kernel.org/r/20261126141942.335280-1-vz@kernel.org
- `patches/1509-drm-msm-fbdev-Unpin-the-framebuffer-buffer-object-on.patch`
  source: https://git.kernel.org/next/linux-next/c/c08e61684c8f977d0c4e3ca4539b221bddebdace
  upstream: https://lore.kernel.org/r/20261126170535.361985-2-vz@kernel.org
- `patches/1510-drm-msm-fbdev-Add-the-missing-VMA-reference-of-the-f.patch`
  source: https://git.kernel.org/next/linux-next/c/8b928c37949aa05c1fba82d9950ce0be731dfae6
  upstream: https://lore.kernel.org/r/20261126170535.361985-3-vz@kernel.org
- `patches/1511-drm-msm-dpu-use-single-DSC-encoder-when-slice_count-.patch`
  source: https://git.kernel.org/next/linux-next/c/00a92c1086d083ae5d90de34b4c2e1565845608b
  upstream: https://lore.kernel.org/r/20261130-upstream-drm-msm-dpu-dsc-single-slice-v1-v2-1-0df82a030ab8@gmail.com
- `patches/1512-drm-msm-dp-skip-sink-requests-while-the-mainlink-clo.patch`
  source: https://git.kernel.org/next/linux-next/c/316f1496d730b49671e9e05973a3fcce3a6651b1
  upstream: https://lore.kernel.org/r/20261119-msm-dp-mst-v9-1-ca61be4edfc3@oss.qualcomm.com
- `patches/1513-drm-msm-Wait-for-VM_BIND-jobs-in-msm_gem_vm_close.patch`
  source: https://git.kernel.org/next/linux-next/c/a2c546e1337664b8e3e16dcf09acefef8781b59f
  upstream: https://lore.kernel.org/r/CACSVV00ZppfBKwsHJ+NBYBB7a2f3g1O=6J4Gt1m_A74fudZQoQ@mail.gmail.com
- `patches/1514-drm-msm-Put-the-VM_BIND-queue-last-when-freeing-a-VM.patch`
  source: https://git.kernel.org/next/linux-next/c/f1b4ffc3c055ff0db3c6db2a133544a7841546e9
  upstream: https://patch.msgid.link/20261118020716.1698-6-arpe1618@gmail.com
- `patches/1515-drm-msm-submit-make-fence_id-u32-and-split-idr-error.patch`
  source: https://git.kernel.org/next/linux-next/c/00005ccf5e44b59485c3fe82fc1193dabcd241fe
  upstream: https://git.kernel.org/next/linux-next/c/00005ccf5e44b59485c3fe82fc1193dabcd241fe
- `patches/1516-ASoC-qcom-q6asm-fix-24-bit-PCM-level-via-media-forma.patch`
  source: https://git.kernel.org/next/linux-next/c/f29b683543cca614be3c9d5d02a0034c7617f60a
  upstream: https://patch.msgid.link/20261126115738.1765949-2-srinivas.kandagatla@oss.qualcomm.com
- `patches/1517-ASoC-qcom-q6apm-dai-queue-playback-buffers-only-whil.patch`
  source: https://git.kernel.org/next/linux-next/c/a81d29df131fa3f8b3777f3b8118d6c964af731f
  upstream: https://patch.msgid.link/LV5PR84MB40260AD8BB8842BA97269B9DA7782@LV5PR84MB4026.NAMPRD84.PROD.OUTLOOK.COM
- `patches/1518-ASoC-codecs-lpass-rx-macro-Return-early-for-non-HPH-.patch`
  source: https://git.kernel.org/next/linux-next/c/b1ff4cf03d7e023fd79b1088216806a5cf591bcd
  upstream: https://patch.msgid.link/8af31a87f52c4cebc5ac7db6696a91545adb6ac4.1795106962.git.irogers@google.com
- `patches/1519-ASoC-codecs-wcd939x-check-component-match-allocation.patch`
  source: https://git.kernel.org/next/linux-next/c/441d6a9067353d1473fd2f22e0cc1bf9c40a5953
  upstream: https://patch.msgid.link/20261130074502.98224-5-zhiqizhangg@gmail.com
- `patches/1520-ASoC-aw88166-fix-RE-value-accumulating-bits-across-p.patch`
  source: https://git.kernel.org/next/linux-next/c/3b65a2449b442a5441b827d2336c5d2e522396ed
  upstream: https://patch.msgid.link/SN6PR19MB2303BE99A9E0E7C4F64B516CFC422@SN6PR19MB2303.namprd19.prod.outlook.com
- `patches/1521-ASoC-aw88166-fix-error-checks-in-aw_dev_fw_crc_check.patch`
  source: https://git.kernel.org/next/linux-next/c/76c9887bd94278b2dbd919f4d777af5cb8c9508e
  upstream: https://patch.msgid.link/SN6PR19MB23031FC6AE5B062E752CDAC0FC422@SN6PR19MB2303.namprd19.prod.outlook.com
- `patches/1522-ASoC-aw88166-check-chip-ID-at-probe.patch`
  source: https://git.kernel.org/next/linux-next/c/68d4a9000082fb4350843b8227ab84333cd48e52
  upstream: https://patch.msgid.link/SN6PR19MB2303BB00EC52FABBC01318C5FC422@SN6PR19MB2303.namprd19.prod.outlook.com
- `patches/1523-ASoC-aw88166-fix-the-expected-value-printed-in-aw_de.patch`
  source: https://git.kernel.org/next/linux-next/c/eaf40249449c89b47a2e28a3ece94378a8f72d50
  upstream: https://patch.msgid.link/SN6PR19MB2303E13C47AD89DDFF4F7192FC422@SN6PR19MB2303.namprd19.prod.outlook.com
- `patches/1524-power-supply-qcom_battmgr-complete-ack-on-callback-p.patch`
  source: https://git.kernel.org/next/linux-next/c/cfbb37e60332cc8e47f13f0c63de4c0243874540
  upstream: https://patch.msgid.link/20261119-upstream-qcom-battmgr-fixes-v1-v1-2-ca83700c08c1@gmail.com
- `patches/1525-power-supply-qcom_battmgr-fix-negative-temperature-v.patch`
  source: https://git.kernel.org/next/linux-next/c/1deea85dbbee9604bb17297178832399c43530b8
  upstream: https://patch.msgid.link/20261119-upstream-qcom-battmgr-fixes-v1-v1-3-ca83700c08c1@gmail.com
- `patches/1526-mailbox-qcom-ipcc-Remove-IRQ-domain-via-devm-to-avoi.patch`
  source: https://git.kernel.org/next/linux-next/c/fa59fd7d2997272d380e5332860f5add37bbaa68
  upstream: https://git.kernel.org/next/linux-next/c/fa59fd7d2997272d380e5332860f5add37bbaa68
- `patches/1527-usb-dwc3-Notify-the-glue-of-role-changes-from-the-mo.patch`
  source: https://git.kernel.org/next/linux-next/c/71854c6951d96e06ec4d53e774164adbda6df688
  upstream: https://patch.msgid.link/20261111090122.134-1-tvlad744@gmail.com
- `patches/1528-usb-dwc3-qcom-Restore-DP-DM-wake-IRQ-trigger-types-o.patch`
  source: https://git.kernel.org/next/linux-next/c/32ed6aeb8644071d3db438d4bcc1c3732fbc9773
  upstream: https://patch.msgid.link/20261127050938.2150497-1-felipe.infante.de.castro@gmail.com
- `patches/1529-usb-typec-ucsi-reject-GET_PDOS-responses-longer-than.patch`
  source: https://git.kernel.org/next/linux-next/c/be38ce1045b8a22d11055e1120f7b3a0493ac939
  upstream: https://patch.msgid.link/20261002202102.599998-1-eeodqql09@gmail.com
- `patches/1530-usb-typec-ucsi-Retry-if-notification-enable-timesout.patch`
  source: https://git.kernel.org/next/linux-next/c/4b8dca8805f97556608ec768c3a2be775b8677d4
  upstream: https://patch.msgid.link/20261104205654.3518943-1-mpearson-lenovo@squebb.ca
- `patches/1531-usb-typec-ucsi-Ignore-PD-capabilities-not-starting-w.patch`
  source: https://git.kernel.org/next/linux-next/c/4a1287033d19f995a8ad3693a40daede5717e4b6
  upstream: https://patch.msgid.link/20261201210400.229743-2-pmenzel@molgen.mpg.de
- `patches/1532-usb-dwc3-skip-extcon-lookup-for-fixed-role-mode.patch`
  source: https://git.kernel.org/next/linux-next/c/9b3e92b6f92c4a77101d1279ab61e357eed2a4da
  upstream: https://patch.msgid.link/20261201171731.730281-1-radhey.shyam.pandey@amd.com
- `patches/1533-serial-qcom-geni-Set-UPSTAT_AUTOCTS-for-hardware-flo.patch`
  source: https://git.kernel.org/next/linux-next/c/a3f7d42467fc93b33719060fbbdb659c26535c64
  upstream: https://patch.msgid.link/179269779969.81501.3877980314174207182.geni-autocts-v2@michaelmcallister.org
- `patches/1534-spmi-pmic-arb-bound-id-before-using-it-as-the-IRQ-ID.patch`
  source: https://git.kernel.org/next/linux-next/c/2851500a1d37446a531835102b6ab247c4d0d375
  upstream: https://lore.kernel.org/r/20261103-spmi-pmic-arb-fieldprep-fix-v1-1-405bc58b5565@oss.qualcomm.com
- `patches/1535-spmi-pmic-arb-Fix-the-driver-data-used-by-non-data-c.patch`
  source: https://git.kernel.org/next/linux-next/c/f54909131762cf1ba95b595c99654bd9da75d165
  upstream: https://lore.kernel.org/r/20261210-spmi-pmic-arb-cmd-drvdata-v2-1-5aacb99d9713@oss.qualcomm.com
- `patches/1536-scsi-ufs-core-Remove-debugfs-before-removing-SCSI-ho.patch`
  source: https://git.kernel.org/next/linux-next/c/cfab50c1f935a674be8afb107332ebd8261c5550
  upstream: https://patch.msgid.link/20261125113435.1426680-2-powenkao@google.com
- `patches/1537-remoteproc-core-Fix-integer-overflow-in-rproc_check_.patch`
  source: https://git.kernel.org/next/linux-next/c/1964e7d304affd3bdf14f9215f400c484859f25c
  upstream: https://lore.kernel.org/r/20261123172140.3547896-2-lee@kernel.org
- `patches/1538-remoteproc-elf_loader-Fix-overflow-in-rproc_elf_load.patch`
  source: https://git.kernel.org/next/linux-next/c/05966e0227b4a2bceb8a9ecb55831fda2dd3b19b
  upstream: https://lore.kernel.org/r/20261123172140.3547896-5-lee@kernel.org
- `patches/1539-remoteproc-elf_loader-Bound-the-program-header-table.patch`
  source: https://git.kernel.org/next/linux-next/c/f0b8b552134c31c5db25adcbf92d3f4b6f6aec3e
  upstream: https://lore.kernel.org/r/20261111-c3-n021-v1-1-17c9151d0245@illinois.edu
- `patches/1540-power-supply-qcom_battmgr-Fix-pmic_glink-client-use-.patch`
  source: https://git.kernel.org/next/linux-next/c/4f9bf356cbfb8aa6e73b1d05e182445723a4bb49
  upstream: https://patch.msgid.link/20261102-battmgr-client-teardown-uaf-v1-1-972fc5a5e0c9@oss.qualcomm.com
- `patches/1541-power-supply-qcom_battmgr-Hold-battmgr-lock-in-qcom_.patch`
  source: https://git.kernel.org/next/linux-next/c/82d5c85ec288d23ea382644348e9d263b93cdc5a
  upstream: https://patch.msgid.link/20261203161316.319090-10-lee@kernel.org
- `patches/1542-drm-msm-dpu-reject-undersized-gamma-LUT-blobs.patch`
  source: https://git.kernel.org/next/linux-next/c/85ed774d54ab85382f8dae2d9193d3c53fcf15ff
  upstream: https://lore.kernel.org/r/20261013020425.408928-1-xiaqinghuan@mail.ustc.edu.cn
- `patches/1543-misc-fastrpc-fix-NULL-rpdev-dereference-when-session.patch`
  source: https://git.kernel.org/torvalds/c/85f055e32e9fdb2059a281d2898666c442f839b7
  upstream: https://patch.msgid.link/20261127104354.8452-2-srini@kernel.org
- `patches/1544-misc-fastrpc-fix-init-ordering-race-in-rpmsg-probe.patch`
  source: https://git.kernel.org/torvalds/c/3679721130657e2efd060b459e939cb070c375d3
  upstream: https://patch.msgid.link/20261127104354.8452-3-srini@kernel.org
- `patches/1545-misc-fastrpc-remove-dead-context-drain-in-fastrpc_us.patch`
  source: https://git.kernel.org/torvalds/c/e8ac43ce9e5e4e700ae6ecb627c631ae44a0f0e2
  upstream: https://patch.msgid.link/20261127104354.8452-4-srini@kernel.org
- `patches/1546-misc-fastrpc-drop-the-DSP-response-reference-on-chan.patch`
  source: https://git.kernel.org/torvalds/c/5cb8f2410bee3fe47bb152d0878cfce0ed716930
  upstream: https://patch.msgid.link/20261127104354.8452-5-srini@kernel.org
- `patches/1547-misc-fastrpc-fix-context-leak-and-hang-on-signal-int.patch`
  source: https://git.kernel.org/torvalds/c/28b1f55cba430c0a73e57bcff71cf1dabd511332
  upstream: https://patch.msgid.link/20261127104354.8452-6-srini@kernel.org
- `patches/1548-misc-fastrpc-make-put_work-scheduling-lock-free.patch`
  source: https://git.kernel.org/torvalds/c/d2aa638ce2187b0bf32a7027316b3c1701885d53
  upstream: https://patch.msgid.link/20261201232434.537327-2-srini@kernel.org

- `dts/cq8725s-ayn-odin3portal.dts`
  source: Armada; includes the shared `cq8725s-ayn-common.dtsi` base derived from Teguh Sobirin's Odin 3 work.
  upstream: local
  notes: Speaker playback reuses the Odin 3 topology and amplifier firmware. The Portal stock ACF has identical DSP firmware and tuning, differing only in I2SCTRL1 framing and checksums; Odin 3's 16-bit settings match the current Linux MI2S stream.

- `patches/1304-drm-panel-vtdr6130-add-odin3portal.patch`
  source: Armada
  upstream: local

- `patches/1305-drm-panel-vtdr6130-allow-calibrating-the-odin3portal-frame-length.patch`
  source: https://github.com/ROCKNIX/distribution/blob/abfdcfb57ff42180a50fca60a2a150641608d57e/projects/ROCKNIX/devices/SM8550/patches/linux/0508-ROCKNIX-rp6-panel-frame-length-calibration.patch
  upstream: local
  notes: Armada reimplements the RP6 interface for the Odin 3 Portal, whose init sequence reaches B1 through offset writes.

- `patches/1308-drm-panel-vtdr6130-add-odin2portal.patch`
  source: https://github.com/Eterst/armada/blob/4cb4a03b19f630e4f39ca666f153a1d0aeb0760b/packages/kernel/patches/1308-drm-panel-vtdr6130-add-odin2portal.patch
  upstream: local
  notes: Removes a redundant comment from the panel descriptor patch.
