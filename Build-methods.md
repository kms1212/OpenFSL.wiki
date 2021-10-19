# For Windows platforms (MSVC)
## Dependencies
- CMake >=3.4 (not tested, latest recommended)
- NASM latest
- Visual Studio >=2013 (not tested, latest recommended)
- jq
- 7zip (optional, for testing library)
- NSIS (optional, for generating package binary)
- Doxygen, graphviz (optional, for generating documents)

To install with chocolatey:<br/>
<pre><code>choco install nasm cmake 7zip jq nsis doxygen.install graphviz</code></pre>

> **_Currently Chocolatey package doxygen.install has a problem, you have to manually specify the path of Doxygen folder to PATH._**

## Build
### Clone repository
Clone the source code of OpenFSL using
<pre><code>git clone https://github.com/kms1212/OpenFSL.git</code></pre>

### Configure CMake
<pre><code>cd path/to/repo # Repository path
cmake -S. -B{Build Directory} \ # Source and build directory
      -G “Visual Studio 2019” \ # Project generator.
      -A x64 \ # Target architecture
      -Doptions=value # Options
</code></pre>
#### Options
|Option|Description|Type|Default|
|------|---|---|---|
|CMAKE_BUILD_TYPE|Project build type(Debug, Release)|String|Not Set|
|NO_BUILD|Do not build library|Bool|false|
|BUILD_TESTING|Build and run the test suite for this project|Bool|true|
|BUILD_APP|Build the test application project for this project|Bool|false|
|BUILD_FAT32|Build FAT32 module|Bool|true|
|BUILD_NTFS|Build NTFS module|Bool|true|
|LIBRARY_TYPE|Library type(SHARED, STATIC)|String|SHARED|
|DOXYGEN_GENERATE|Generate Doxygen documents|Bool|false|
|PACKAGE_TYPE|Set package type(NIGHTLY, BETA, RELEASE)|String|NIGHTLY|
|PACKAGE_GENERATE|Generate package|Bool|false|
|PACKAGE_GENERATOR|Set package generator(TGZ, STGZ, TBZ2, ZIP, NSIS[64])|String|ZIP|

### Run build methods
On CMake with Visual Studio, you have to specify build type once more with `--config` argument in build time.<br/>
**For example:**
If you specified CMAKE_BUILD_TYPE to Release in configuration time
<pre><code>cmake --build {Build Directory} --config Release --target all_build</code></pre>
If you specified CMAKE_BUILD_TYPE to Debug in configuration time
<pre><code>cmake --build {Build Directory} --config Debug --target all_build</code></pre>

### Run test
<pre><code>ctest --test-dir {Build Directory} --build-config {Build Type}</code></pre>

### Create package
<pre><code>cmake --build {Build Directory} --target package</code></pre>

### Run build, test, package at once
<pre><code>cmake --build {Build Directory} --config {Build Config} --target all_build run_tests package</code></pre>

# For Windows platforms (MinGW)
## Dependencies
- CMake >=3.4 (not tested, latest recommended)
- NASM latest
- MinGW GCC latest
- jq
- 7zip (optional, for testing library)
- NSIS (optional, for generating package binary)
- Doxygen, graphviz (optional, for generating documents)

To install with chocolatey:<br/>
<pre><code>choco install nasm cmake 7zip jq nsis doxygen.install graphviz</code></pre>

> **_Currently Chocolatey package doxygen.install has a problem, you have to manually specify the path of Doxygen folder to PATH._**

## Build
### Clone repository
Clone the source code of OpenFSL using
<pre><code>git clone https://github.com/kms1212/OpenFSL.git</code></pre>

### Configure CMake
<pre><code>cd path/to/repo # Repository path
cmake -S. -B{Build Directory} \ # Source and build directory
      -Doptions=value # Options
</code></pre>

#### Options
|Option|Description|Type|Default|
|------|---|---|---|
|CMAKE_BUILD_TYPE|Project build type(Debug, Release)|String|Not Set|
|NO_BUILD|Do not build library|Bool|false|
|TARGET_ARCHITECTURE|Target architecture for gcc|String|native|
|BUILD_TESTING|Build and run the test suite for this project|Bool|true|
|BUILD_APP|Build the test application project for this project|Bool|false|
|BUILD_FAT32|Build FAT32 module|Bool|true|
|BUILD_NTFS|Build NTFS module|Bool|true|
|LIBRARY_TYPE|Library type(SHARED, STATIC)|String|SHARED|
|DOXYGEN_GENERATE|Generate Doxygen documents|Bool|false|
|PACKAGE_TYPE|Set package type(NIGHTLY, BETA, RELEASE)|String|NIGHTLY|
|PACKAGE_GENERATE|Generate package|Bool|false|
|PACKAGE_GENERATOR|Set package generator(TGZ, STGZ, TBZ2, ZIP, NSIS[64])|String|ZIP|

### Run build methods
On CMake with Visual Studio, you have to specify build type once more with `--config` argument in build time.<br/>
**For example:**
If you specified CMAKE_BUILD_TYPE to Release in configuration time
<pre><code>cmake --build {Build Directory} --config Release --target all_build</code></pre>
If you specified CMAKE_BUILD_TYPE to Debug in configuration time
<pre><code>cmake --build {Build Directory} --config Debug --target all_build</code></pre>

### Run test
<pre><code>ctest --test-dir {Build Directory} --build-config {Build Type}</code></pre>

### Create package
<pre><code>cmake --build {Build Directory} --target package</code></pre>

### Run build, test, package at once
<pre><code>cmake --build {Build Directory} --config {Build Config} --target all_build run_tests package</code></pre>

# For Unix-like platforms
## Dependencies
- CMake >=3.4 (not tested, latest recommended)
- NASM latest
- GCC / Clang latest
- GNU binutils / LLVM latest
- GNU make / BSD make
- jq
- zip (optional, for testing library)
- Doxygen, graphviz (optional, for generating documents)

To install with apt(Debian-family):<br/>
<pre><code>sudo apt install nasm cmake (gcc binutils/clang llvm) zip jq doxygen graphviz</code></pre>

To install with yum(RHEL-family):<br/>
<pre><code>sudo yum install nasm cmake (gcc binutils/clang llvm) zip jq doxygen graphviz</code></pre>

To install with pacman(Arch-family):<br/>
<pre><code>sudo pacman install nasm cmake (gcc binutils/clang llvm) zip jq doxygen graphviz</code></pre>

To install with pkg(FreeBSD):<br/>
<pre><code>sudo pkg install nasm cmake (gcc binutils/clang llvm) zip jq doxygen graphviz</code></pre>

To install with brew(macOS):<br/>
<pre><code>brew install nasm cmake (gcc binutils/clang llvm) zip jq doxygen graphviz</code></pre>

## Build
### Clone repository
Clone the source code of OpenFSL using
<pre><code>git clone https://github.com/kms1212/OpenFSL.git</code></pre>

### Configure CMake
<pre><code>cd path/to/repo # Repository path
cmake -S. -B{Build Directory} \ # Source and build directory
      -Doptions=value # Options
</code></pre>

#### Options
|Option|Description|Type|Default|
|------|---|---|---|
|CMAKE_BUILD_TYPE|Project build type(Debug, Release)|String|Not Set|
|TARGET_ARCHITECTURE|Target architecture for gcc(Depends on compiler)|String|native|
|TARGET_TRIPLET|Target system triplet for clang(def. x86_64-unknown-linux-gnu)|String|x86_64-unknown-linux-gnu|
|NO_BUILD|Do not build library|Bool|false|
|BUILD_TESTING|Build and run the test suite for this project|Bool|true|
|BUILD_APP|Build the test application project for this project|Bool|false|
|BUILD_FAT32|Build FAT32 module|Bool|true|
|BUILD_NTFS|Build NTFS module|Bool|true|
|LIBRARY_TYPE|Library type(SHARED, STATIC)|String|SHARED|
|DOXYGEN_GENERATE|Generate Doxygen documents|Bool|false|
|PACKAGE_TYPE|Set package type(NIGHTLY, BETA, RELEASE)|String|NIGHTLY|
|PACKAGE_GENERATE|Generate package|Bool|false|
|PACKAGE_GENERATOR|Set package generator(TGZ, STGZ, TBZ2, ZIP, DEB, RPM)|String|ZIP|

### Run build methods
<pre><code>cmake --build {Build Directory} --target all</code></pre>

### Run test
<pre><code>ctest --test-dir {Build Directory}</code></pre>

### Create package
<pre><code>cmake --build {Build Directory} --target package</code></pre>

### Run build, test, package at once
<pre><code>cmake --build {Build Directory} --target all test package</code></pre>

## Build automatically
Shell script for the automatic build is available.
OpenFSL supports RHEL, Alpine, Arch, SuSE, Debian and FreeBSD.
Tested with Debian and FreeBSD.
<pre><code>sudo bash autobuild.sh</code></pre>