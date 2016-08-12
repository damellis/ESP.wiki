This guide assumes you have Visual Studio Community 2015 installed. If not, you may follow [this openFrameworks setup guide](http://openframeworks.cc/setup/vs/) to install VS2015 first.

Below is a step-by-step guide of setting up ESP project.

1. Use Git to clone this project. Remember to clone all the submodules (Github client will do a recursive clone automatically; if you are using other clients, please check that you have contents in the `third-party` folder).
2. Download [openFrameworks 0.9.3.zip](http://openframeworks.cc/versions/v0.9.3/of_v0.9.3_vs_release.zip) and unzip it into `third-party` folder. By default this will create an `of_v0.9.3_vs_release` folder. You need to rename it to `openFrameworks`.
3. Copy openFrameworks plugin dependencies (`third-party/ofxDatGui`, `third-party/ofxGrt`, `third-party/ofxParagraph`) into openFrameworks add-on folder (`third-party/openFrameworks/addons/`).
4. Download the pre-compiled GRT libraries for windows. Links [here](https://github.com/damellis/ESP/wiki/Windows-Setup-Guide#grt-binary-download-link). Put the binary inside ESP folder `Xcode/ESP` and rename it as `grt.lib`.
5. Navigate to `Xcode/ESP/` and open the project by double clicking on `ESP.sln`.
6. In Visual Studio, go to Debug &gt; ESP Properties. In the properties dialog, select "All Configurations" at the top. Then go to "Debugging" and change "Working Directory" from `$(ProjectDir)` to `$(TargetDir)`

You can then build the project and run it inside Visual Studio.

## GRT binary download link:

- [GRT Windows 64 Release (13.5 MB)](https://github.com/damellis/grt/releases/download/e1cd0b5/grt-release.lib)
- [GRT Windows 64 Debug (94.7 MB)](https://github.com/damellis/grt/releases/download/e1cd0b5/grt-debug.lib)
- ~~[Previous GRT Windows 64 Release (13.5 MB)](https://dl.dropboxusercontent.com/u/4388609/grt-release-win64.lib)~~
- ~~[Previous GRT Windows 64 Debug (94.7 MB)](https://dl.dropboxusercontent.com/u/4388609/grt-debug-win64.lib)~~

## Folder structure
```
third-party/
├── SpaceInvaders
├── googletest
├── grt
├── ofxDatGui
├── ofxGrt
├── ofxParagraph
└── openFrameworks
    ├── CHANGELOG.md
    ├── CODE_OF_CONDUCT.md
    ├── INSTALL.md
    ├── LICENSE.md
    ├── README.md
    ├── addons
    ├── apps
    ├── docs
    ├── examples
    ├── export
    ├── libs
    ├── other
    ├── projectGenerator-osx
    └── scripts
```

## Build GRT on your own

1. Download and install [CMake](https://cmake.org/download/)
2. Clone ESP repository recursively.
3. Use CMake to generate GRT VS project (remember to enable static library)
![CMake example](https://cloud.githubusercontent.com/assets/941519/17238401/301f5ee6-5510-11e6-8587-429cd9f9a41c.PNG)
4. Navigate to the generated project (in the above example image, it's under `third-party/grt/build/tmp`.
5. Click any project will open the whole GRT solution.
6. You can now build the project. This will build all GRT libraries, tools and examples.

Most importantly, we need `grt.lib` (`third-party\grt\build\tmp\Debug\grt.lib`). Copy this file over to `Xcode/ESP` folder.