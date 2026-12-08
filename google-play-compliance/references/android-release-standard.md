# Android release verification

Discover modules, variants, flavors, build tools and intended release artifact. Verify current target API, device exceptions, new vs existing app deadlines, AAB and signing rules, 64-bit and 16 KB applicability from official sources. Min/compile SDK and toolchain versions are compatibility checks, not universal Play thresholds.

Inspect Gradle/build configuration, application ID, version code/name, signing setup without exposing secrets, production endpoints, debug flags, mock data, dependencies, native libraries, source and merged manifest. Inspect actual AAB/APKs when available; framework version alone does not establish 16 KB compatibility. Follow official ELF alignment, packaging and runtime checks for applicable native libraries.

After approval, select project-specific commands: Flutter analyze/test/build appbundle --release; native Gradle lint/test/bundle tasks; equivalent framework tasks. Resolve exact flavor/module names from project. Builds may write generated files or fetch dependencies; do not run during read-only audit if they change protected state without approval. Use safe environments. Report exit status and evidence, missing signing keys/devices and untested variants. Never rotate keys or change application identity without explicit approval.
