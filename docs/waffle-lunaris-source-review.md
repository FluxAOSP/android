# OnePlus 12 — Lunaris maintainer source review

**Source candidate, not a supported build or flashing guide.** This supersedes the generic LineageOS reference as our preferred device-source research path, pending resolution below. No ROM has been built, signed or booted.

The supplied [aosp-for-giulia organization](https://github.com/aosp-for-giulia) has a device-specific [waffle_manifest, lunaris branch](https://github.com/aosp-for-giulia/waffle_manifest/tree/lunaris) for the same [Lunaris 16.2 platform](https://github.com/Lunaris-AOSP/android). The upstream local manifest was inspected at [f14efdb](https://github.com/aosp-for-giulia/waffle_manifest/commit/f14efdbde9804f89bd7154fc4d611898a1ea77b2). Use its coherent branches rather than the organization's default Android 17 / Lineage 24 branches.

## Resolved device inputs

The [optional pinned manifest](../device-manifests/waffle-lunaris16.2-candidate.xml) is intentionally **not** included in the global default manifest. It references the existing public repositories without copying proprietary files into FluxAOSP. The original branch name remains in each entry as an upstream hint; the checkout revision is an exact commit.

| Path | Upstream branch | Resolved revision |
|---|---|---|
| `device/oneplus/waffle` | `lunaris` | [ab2165c](https://github.com/aosp-for-giulia/android_device_oneplus_waffle/commit/ab2165cfbee5f00e9d41ad46b38be51899831420) |
| `device/oneplus/sm8650-common` | `lunaris` | [a582f42](https://github.com/aosp-for-giulia/android_device_oneplus_sm8650-common/commit/a582f4237af9404d4afcbc8a2fb7f0f79126a711) |
| `vendor/oneplus/waffle` | `16.2` | [0e0f071](https://github.com/aosp-for-giulia/proprietary_vendor_oneplus_waffle/commit/0e0f0714a6fbb6b36104c63d7ecbb35557058cca) |
| `vendor/oneplus/sm8650-common` | `16.2` | [04ee4d9](https://github.com/aosp-for-giulia/proprietary_vendor_oneplus_sm8650-common/commit/04ee4d978111f7c434f08c4c65958a3082a1237e) |
| `kernel/oneplus/sm8650` | `lineage-23.2` | [311084c](https://github.com/aosp-for-giulia/android_kernel_oneplus_sm8650/commit/311084c0cf6df5ff8f391532aae1f1b076ac2245) |
| `kernel/oneplus/sm8650-devicetrees` | `lineage-23.2` | [ac4deaf](https://github.com/aosp-for-giulia/android_kernel_oneplus_sm8650-devicetrees/commit/ac4deaf4f4e02fd17360be0acd6d5aa834736b5c) |
| `kernel/oneplus/sm8650-modules` | `lineage-23.2` | [ddaac3e](https://github.com/aosp-for-giulia/android_kernel_oneplus_sm8650-modules/commit/ddaac3ea905c2bb9bea7452779d9f4653b78d4b6) |
| `hardware/oplus` | `16.2` | [ee5ae7e](https://github.com/aosp-for-giulia/android_hardware_oplus/commit/ee5ae7ef068fc22b9167db8ffe1e6a36f8bc56da) |
| `vendor/qcom/opensource/vibrator` | `sixteen` | [756760e](https://github.com/yaap/vendor_qcom_opensource_vibrator/commit/756760e00085674cba662c6fe15a464ac1c53ddc) |
| `vendor/sony/dolby` | `16` | [8618a1c](https://github.com/aosp-for-giulia/proprietary_vendor_sony_dolby/commit/8618a1c5973aa68df760f7c4e7048ca32a935de8) |
| `packages/apps/LunarisDolby` | `16` | [b74a95a](https://github.com/aosp-for-giulia/android_packages_apps_LunarisDolby/commit/b74a95a50740b57d462880a096bf377b086737dc) |
| `vendor/oneplus/ir` | `16` | [198a430](https://github.com/aosp-for-giulia/vendor_oneplus_ir/commit/198a430a6f1012ebdd3c2d756d89de58d63e5613) |
| `packages/apps/GameBar` | `lineage-23.2` | [2ced480](https://github.com/kenway214/packages_apps_GameBar/commit/2ced480d8f8bae504963f851fad84f1d8bb32561) |
| `packages/apps/BypassCharge` | `sixteen` | [be55ea6](https://github.com/yaap/packages_apps_BypassCharge/commit/be55ea6d2b7101cf21bd5abf0dda016b8f74cc64) |

The supplied local manifest replaces LineageOS's vibrator project with the YAAP implementation at the same path. Our validation removed exactly one prior project and added 14 pinned projects. XML parsing across the base and three included snippets plus the optional overlay produced **1,206 unique checkout paths**, with no duplicate paths or unresolved revisions in the optional overlay. This is a structural check, not proof that the entire platform source will sync or compile.

The Lunaris-specific product is still `lineage_waffle`; it inherits the upstream `vendor/lineage/config/common_full_phone.mk` and uses `WITH_GMS := true`. The device has alert-slider, eSIM, fingerprint and refresh-rate configuration, plus an optional OPlus camera package. The common and device vendor generated makefiles (`BoardConfigVendor.mk`, `waffle-vendor.mk`, and `sm8650-common-vendor.mk`) all exist at the pinned revisions. They identify OnePlus 12 CPH2573_16.0.10.601(EX01) as the specified proprietary-files reference, not as a universal firmware requirement. The waffle vendor board config also adds firmware partitions to the OTA; never assume firmware/anti-rollback compatibility.

## Remaining gates

1. The original manifest requests `Lunaris-AOSP/vendor_lunaris-priv_keys` branch `test`, which is not accessible through the public source lookup. Omitted deliberately. FluxAOSP must use its own controlled development and eventual release signing configuration, not request or redistribute another maintainer's private signing keys. Do not flash test-key artifacts or claim verified boot on this source snapshot.
2. The original camera repository requests `A16`, which is absent from the observed branch list (`16`, `17`, `old`, `waffle`). The [waffle branch candidate at c684569](https://github.com/aosp-for-giulia/proprietary_vendor_oplus_camera/commit/c68456961e658999c293d2a9ce0acf659f229471) has the required `waffle/opluscamera.mk`, but compatibility with this Lunaris tree is not established. Its `vendorsetup.sh` sets `UNSAFE_DISABLE_HIDDENAPI_FLAGS=true`; do not enable this globally by default. The device's camera-app inherit is optional, so the branch is left out until the maintainer confirms the intended source and the camera/security changes are reviewed. This does not establish that a fallback camera will work.
3. The common device tree's pinned `vendorsetup.sh` invokes `lunaris-patches.sh`, but the available file in the same commit is `apply-lunaris-patches.sh`. The latter downloads a moving `lunaris` patch branch at envsetup time. The [observed bundle is pinned for review at e7ba24c](https://github.com/aosp-for-giulia/patches/commit/e7ba24cd431cc5bfd43cb4782b97dbeba90e6dd2). The patch list touches frameworks, camera, SELinux, telephony, Soong, display and power configuration. Before executing envsetup, audit and reconcile the filename and review each needed patch against our exact platform source; apply a pinned reviewed set explicitly in a controlled fork. Do not let a moving patch branch silently mutate the build.
4. The common BoardConfig has development AVB test keys and flags, and the original OTA includes low-level firmware. A separate signing/verified-boot and firmware review is mandatory before any install or public release. Review authorization/redistribution terms for vendor blobs, OEM camera/Dolby and GMS before packaging; do not claim third-party binaries can be redistributed just because their GitHub repositories are visible.
5. On a suitable Linux host, resolve the complete source manifest and validate the intended product configuration (first with Flux preinstalls disabled) using the configuration-only gate in [waffle-source-plan.md](waffle-source-plan.md). Keep baseline essential hardware/providers and security checks intact. Then integrate the separately verified Flux APKs, retain old firmware until model/region/rollback checks are complete, build and test.

## Host status

No full AOSP sync, automatic patch script, build, signing, flashing or paid cloud-resource provisioning was performed. The previous six-tree LineageOS reference remains separate. A Linux x86_64 workstation/server with the [AOSP build prerequisites](https://source.android.com/docs/setup/start/requirements), recommended 64 GB RAM and at least 400 GB free space, is still required. Do not spend cloud credits until the source gates have been reviewed.
