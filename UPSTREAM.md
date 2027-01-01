# Upstream source lineage

Base: [Lunaris-AOSP/android branch 16.2](https://github.com/Lunaris-AOSP/android/tree/16.2) at commit `17f1ba1e95c95afab6a2b2482b3f917b9ecc2c91`.

`default.xml` and the Lunaris and Lineage snippets are derived from that exact public manifest snapshot. The default GitHub fetch URL is made explicit so repo initialization from FluxAOSP resolves the same upstream project names; a separate Flux snippet adds `vendor/flux`. No project source or vendor firmware is redistributed here. Upstream projects retain their individual licenses, notices and histories.

Branch references in the original snapshot are retained, not yet resolved to immutable per-project SHAs. Once the first complete checkout is verified, save a resolved manifest (`repo manifest -r`) and review deliberate upstream changes. Never mix arbitrary device, kernel and vendor revisions.
