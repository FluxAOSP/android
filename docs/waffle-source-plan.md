# OnePlus 12 source candidate — not build-ready

This is a research checkpoint for FluxAOSP, not a supported device manifest or flashing guide. We have not compiled, booted, or validated a OnePlus 12 build.

Lunaris 16.2's manifest uses LineageOS 23.2 for much of its base. Its vendor tree contains `vendor/lineage/config/common_full_phone.mk`, which the public OnePlus 12 LineageOS product inherits. The reference device and common trees' `lineage.dependencies` list precisely six source projects (waffle, sm8650-common, Oplus hardware, kernel, device-tree and module repositories). The [optional source manifest](../device-manifests/waffle-lineage23.2-candidate.xml) records the inspected public Git commits; it is deliberately not included by default. These are reference trees and not Omar's Lunaris-specific trees.

## What's known

- Device: OnePlus 12, `waffle`; Snapdragon SM8650.
- Reference source: [LineageOS waffle](https://github.com/LineageOS/android_device_oneplus_waffle/tree/bcaf432d36d97b2d42d131a34477966dd0f33b6d), [sm8650-common](https://github.com/LineageOS/android_device_oneplus_sm8650-common/tree/e84caeb25a6fc45a458558a23c1927b1c3c03c8c).
- The inspected proprietary-files lists identify the CPH2573_16.0.10.601(EX01) OnePlus 12 vendor reference unless separately pinned. This does **not** establish what firmware is appropriate for every device variant, including the user's device.
- The inspected common board config uses a 4 KiB kernel page size and A/B dynamic partitions. Its development AVB configuration and OTA signing must be reviewed before any public build.
- The generic FluxAOSP manifest already references the relevant Qualcomm source families and `tools/extract-utils`, but source compatibility with the six device commits is not proven.
- The upstream product is `lineage_waffle`. It is not yet a FluxAOSP product.

## Gating tasks

1. Confirm the actual target device model/region, current firmware and rollback state; never guess and never flash unknown firmware.
2. Choose a coherent device/common/kernel/vendor revision set compatible with Lunaris 16.2. If the maintainer's matching trees become available, review them alongside this public reference rather than blending branches.
3. Obtain an authorized matching source for proprietary blobs and generate the vendor makefiles using upstream extraction tooling. Do not commit vendor blobs here until the redistribution rights are understood. Review GMS redistribution separately.
4. Before starting a full build, verify the generated vendor makefiles `vendor/oneplus/waffle/BoardConfigVendor.mk`, `vendor/oneplus/waffle/waffle-vendor.mk`, `vendor/oneplus/sm8650-common/BoardConfigVendor.mk` and `vendor/oneplus/sm8650-common/sm8650-common-vendor.mk` exist and come from the matched input. Do not create empty placeholder vendor files.
5. Check full source resolution, missing modules and product configuration on a suitable Linux build host. First resolve upstream per-project SHAs using `repo manifest -r`, then lock the snapshot. With Flux imports disabled, select the verified upstream product and release configuration and run `m nothing` to validate the build structure before spending time compiling. This does not prove runtime compatibility.
6. Define a separate Flux product and inherit the verified Flux app imports. Preserve upstream stock providers and security policies until runtime tests pass.
7. Build an internal signed test image; audit AVB/signing, partitions, firmware and OTA. Test startup, storage/encryption, telephony, emergency calls, cameras, connectivity, fingerprint and update behavior. Only then consider publishing.

## Build host

The AOSP documentation recommends 64 GB RAM and at least 400 GB free. A trial cloud VM should only be provisioned after the device dependencies and vendor source are ready, within the trial's actual compute/disk quota. Do not convert to paid billing to obtain more quota without explicit approval.

No source or firmware was synced, and no VM or paid resource was created for this checkpoint.
