# Qbs Patch Log

- Keep Qbs compatible with older MSVC runtimes by disabling the constexpr mutex constructor.
- Allow CMake packages to configure a separate Qt library directory for runtime lookup.
- Use an existing Qbs plugin directory directly during plugin lookup.
- Link exported object files into dependent products and select modern C++ modes with MSVC.
- Set C++ standard flags in generated Visual Studio projects and omit filter files and solution dependency entries.
- Include generated Qt meta-object sources when building Qbs.
- Skip CppLibrary groups that have no files.
- Build and package Qbs for multiple Qt versions with a GitHub Actions workflow.
- Remove unused state from the Qbs process wrapper.
- Allow generated Qt meta-object includes in clang-tidy's include checks.
- Test that consumers link object files from exported object products.
- Download Qt Creator from the Qt release archive for CI builds.
- Use the selected build configuration's Qbs executable and build-tree modules to generate QML type descriptions.
- Install the official universal ccache binary for macOS CI builds so Intel runners can skip building ccache and its dependencies from source. The macOS test jobs skip the unused ccache dependency.
