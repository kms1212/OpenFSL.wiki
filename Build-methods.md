# For Windows platforms
## Dependencies
- CMake >=3.4
- Visual Studio >=2019
- 7zip (optional, for testing library)
- nsis (optional, for generating package binary)
- Doxygen, graphviz (optional, for generating documents)

To install with chocolatey:<br/>
<pre><code>choco install cmake 7zip nsis doxygen.install graphviz</code></pre>

> **_Currently Chocolatey package doxygen.install has a problem, you have to manually specify the path of doxygen folder to PATH._**

## Configure CMake
This project uses MSBuild to create binary files.<br/>
<pre><code>cd path/to/repo # Repository path
cmake -S. -Bbuild \ # Source and build directory
      -G “Visual Studio 2019” \ # Project generator. Only Visual Studio has been tested.
      -A x64 \ # Target architecture
      -Doptions # Options
</code></pre>
|Option|Description|Type|Default|
|------|---|---|---|
|NO_BUILD|Do not build library|Bool|false|
|BUILD_TESTING|Build and run the test suite for this project|Bool|true|
|BUILD_FAT32|Build FAT32 module|Bool|true|
|DOXYGEN_GENERATE|Generate Doxygen documents|Bool|false|
|PACKAGE_TYPE|Set package type(NIGHTLY, BETA, RELEASE)|String|NIGHTLY|
|PACKAGE_GENERATE|Generate package|Bool|false|
|PACKAGE_GENERATOR|Set package generator(TGZ, STGZ, TBZ2, ZIP, NSIS[64], DEB, RPM)|String|ZIP|


# For Unix-like platforms