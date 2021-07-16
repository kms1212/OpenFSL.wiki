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
<pre><code>cd OpenFSL # Repository path
cmake -S. -Bbuild \
    -G “Visual Studio 2019” -A x64 # Target architecture
    -DBUILD_TESTING
</code></pre>


# For Unix-like platforms