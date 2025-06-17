UVAtlas implements the same isochart atlas algorithm as was present in the deprecated D3DX9 utility library. For an overview of this technology, see the Direct3D 9 documentation on [Microsoft Docs](https://docs.microsoft.com/windows/win32/direct3d9/using-uvatlas).

# Headers
The majority of the header files here are intended for internal implementation of the library only. Only the **Inc** folder is meant as a 'public' header for the library.

```cpp
#include "UVAtlas.h"
```

# Namespace
All the functions in the library are in the **DirectX** C++ namespace.

# Functions
* [[UVAtlasCreate]] - Create a UV atlas for a mesh. This function performs the same operation as  ``UVAtlasPartition`` then ``UVAtlasPack``.

* [[UVAtlasPartition]] - Create a UV atlas for a mesh, which is then followed by a call to ``UVAtlasPack``.
* [[UVAtlasPack]] - Pack mesh partitioning data into an atlas from the partition created by ``UVAtlasPartition``.

* [[UVAtlasComputeIMTFromPerVertexSignal]] - Calculate per-triangle IMT's from from per-vertex data, to be used as input to ``UVAtlasCreate`` or ``UVAtlasPartition``. This function allows you to calculate the IMT based off of any value in a mesh (color, normal, etc).

* [[UVAtlasComputeIMTFromSignal]] - Calculates per-triangle IMT's from a custom application-specified signal that varies over the surface of the mesh (generally at a higher frequency than vertex data), to be used as input to  ``UVAtlasCreate`` or ``UVAtlasPartition``. The signal is evaluated via a user-specified callback function.

* [[UVAtlasComputeIMTFromTexture]] - Calculates per-triangle IMT's from a texture mapped onto a mesh, to be used as input to ``UVAtlasCreate`` or ``UVAtlasPartition``.

* [[UVAtlasComputeIMTFromPerTexelSignal]] - Calculate per-triangle IMT's from per-texel data. This function is similar to ``UVAtlasComputeIMTFromTexture``, but can calculate higher dimensional values than 4.

* [[UVAtlasApplyRemap]] - This function applies a vertex remap from ``UVAtlasCreate`` or ``UVAtlasPartition`` to a vertex buffer if data beyond the content of ``UVAtlasVertex`` is used.

> This is the reverse definition of DirectXMesh's vertex remap arrays so this is not the same function as ``FinializeVB``

# Structures
``UVAtlasVertex`` is the result output from the atlas creation, partition, and pack operations. It contains a position (which is taken from the original input data possibly with vertex duplication) with unique uv data which is the result of the isochart atlasing.

# Parameters
The following standard parameters are used throughout the library:
* **indices**: A 16-bit or 32-bit indexed description of the triangles in a mesh. This must have ``3 * nFaces`` entries, and every group of 3 describes the vertices for a triangle face.
  * An entry of ``-1u`` is reserved as 'unused' (Direct3D interprets this special value as a strip restart). Any face containing one or more ``-1u`` entries is considered an 'unused' face.

* **indexFormat**: If using 16-bit indices, use ``DXGI_FORMAT_R16_UINT``. If using 32-bit indices, use ``DXGI_FORMAT_R32_UINT``. No other value is supported.

* **nFaces**: Number of faces in the mesh.

* **positions**: The vertex positions of the mesh as indexed by entries in _indices_. This must have _nVerts_ entries.

* **texcoords**: The UV texture coordinates of the mesh as indexed by entries in _indices_. This must have _nVerts_ entries.

* **nVerts**: Number of vertices in the mesh.

* **adjacency**: A 32-bit index array with ``nFaces * 3`` entries containing the  edge adjacencies for each face in a mesh.
  * Each triple describes the adjacent face triangles for a given face in the following edge order: ``(v1v2 / v2v3 / v3v1)``.
  * Should be set to ``-1u`` to indicate an unused entry (i.e. there is no adjacent triangle on that edge)
  * These are in the same face order as the _indices_ array.

> Note: This can be computed from mesh data using _DirectXMesh_.

* **statusCallback**: Since the atlas creation process can be very CPU intensive, this allows the programmer to specify a function to be called periodically to provide feedback status to the user. It should return ``S_OK`` to continue and ``E_ABORT`` to abort the current operation.

* **callbackFrequency**: This provides a scalar value between 0..1 to control approximately how often the callback is invoked. You can use the default value of ``UVATLAS_DEFAULT_CALLBACK_FREQUENCY`` which is `` 0.0001f``.

# Adding to a VS solution
In your application's solution, right-click on the Solution and use "Add \ Existing Project..." to add the appropriate ``.vcxproj`` file to your solution.

<table>
 <tr>
  <td>UVAtlas_2022_Win10</td>
  <td>Windows desktop applications for Windows 8.1 or later building with VS 2022 Community, Professional or higher with the latest installed Windows SDK.</td>
 </tr>
 <tr>
  <td>UVAtlas_Windows10_2022</td>
  <td>Universal Windows Platform (UWP) apps building with VS 2022 with the latest install Windows SDK.</td>
 </tr>
</table>

<table>
 <tr>
  <td>UVAtlas_2019_Win10</td>
  <td>Windows desktop applications for Windows 8.1 or later building with VS 2019 Community, Professional or higher with the latest installed Windows SDK.</td>
 </tr>
</table>

> For VS 2019, use of the [16.11](https://walbourn.github.io/vs-2019-update-11/) is required as all previous versions are no longer supported.

In your application's project, right-click on the **Project** and use "References...", then "Add New Reference...", and then check the UVAtlas project name and click OK. For a Universal Windows Platform (UWP) app or Xbox One solution, you need to set _Reference Assembly Output_ to false since UVAtlas is a static C++ library and not a WinRT component.

In your application's project settings, on the "C++ / General" page set Configuration to "All Configurations", set Platform to "All Platforms", and then add the relative path to `UVAtlas\Inc;`--assuming you have the UVAtlas folder in the same directory as your ``sln`` file, it should be `$(SolutionDir$)\UVAtlas\Inc;`--to the _Additional Include Directories_ properties. Click Apply.

See also the [Visual C++ Team Blog](https://devblogs.microsoft.com/cppblog/flexible-project-to-project-references/)

> You'll likely want to add both [DirectXTex](http://go.microsoft.com/fwlink/?LinkId=248926) and [DirectXMesh](http://go.microsoft.com/fwlink/?LinkID=324981) to your solution as well, although it's not strictly required.

## Using NuGet package manager
Alternatively you can use [NuGet](https://docs.microsoft.com/nuget/what-is-nuget) to install the UVatlas package. Use *Project / Manage NuGet Packages...* then select "Online" and search for "UVAtlas".

<table>
 <tr>
  <td><a href="https://www.nuget.org/packages/uvatlas_desktop_2019/">uvatlas_desktop_2019</a></td>
  <td>This NuGet is configured for Windows desktop C++ applications building with VS 2019 or VS 2022 Community/Professional or higher for Windows 8.1 or later.</td>
 </tr>
 <tr>
  <td><a href="https://www.nuget.org/packages/uvatlas_desktop_win10/">uvatlas_desktop_win10</a></td>
  <td>This NuGet is configured for Windows desktop C++ applications building with VS 2022 Community/Professional or higher for Windows 8.1 or later. <i>This packages includes ARM64 binaries.</i></td>
 </tr>
</table>

You should use the NuGet interface to check for updates if you have an older version installed.

### Archived
These packages are no longer supported:

* [Windows desktop app using VS 2017](https://www.nuget.org/packages/uvatlas_desktop_2017/)

## Using the vcpkg C++ library manager
The UVAtlas library is also available through the [vcpkg](https://github.com/microsoft/vcpkg) C++ Library Manager.

Using 'manifest-mode' is the recommended way to integrate VCPKG into your project.

For 'system-wide' access, use:

```
vcpkg install uvatlas
```

For the 64-bit version of the library, use:

```
vcpkg install uvatlas:x64-windows
```

For the Universal Windows Platform (UWP) versions, use:

```
vcpkg install uvatlas:x64-uwp
```

> ``arm``, ``arm64``, ``x86``, ``x64``, ``windows``, ``windows-static``, ``windows-static-md``, and ``uwp`` triplets are supported.

The **vcpkg** port supports three optional features:

* ``tools``: Installs uvatlastool.exe
* ``spectre``: Builds the library with Spectre-mitigation enabled
* ``eigen``: Uses Eigen and Spectra for the eigen-value computations.

For [Windows Subsystem for Linux](https://docs.microsoft.com/windows/wsl/install-win10), use:

```
./vcpkg install uvatlas:x64-linux
```

```
./vcpkg install uvatlas:arm64-linux
```

> Non-Win32 support requires a C++17 conformant compiler & library. GNUC 9 will work; GNUC 11.3 or later is recommended.

> If using vcpkg+MSBuild integration and the DLL versions of the libraries (i.e. not the *-static* triplets), you will need to manually define the preprocessor symbol `UVATLAS_IMPORT` or you will get link errors. This is automatically set for CMake integration when using CMake targets.

## CMake

You can reference the *UVAtlas* CMake package using:

```
find_package(uvatlas CONFIG REQUIRED)

target_link_libraries(foo Microsoft::UVAtlas)
```

If using ``CMakePresets.json`` set the environment variable ``VCPKG_ROOT`` and add:

```
"cacheVariables": {
  CMAKE_TOOLCHAIN_FILE": {
    value": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake",
    "type": "FILEPATH"
  }
},
```

If not using **vcpkg**, you have to provide a per-configuration path to the individual installed package in the ``uvatlas_DIR`` variable. Otherwise the ``find_package`` will fail.

With Visual Studio 2022 Update 6 or later, VCPKG is available via **Microsoft.VisualStudio.Component.Vcpkg**. Use of 'manifest-mode' is recommended.

# Mesh conditioning

The UVAtlas library will have problems partitioning a non-manifold mesh. It's recommended that you use the **DirectXMesh** [Clean](https://github.com/microsoft/DirectXMesh/wiki/DirectXMesh#mesh-cleanup-and-validation) on your mesh data before computing with UVAtlas.

# Reference
Zhou et al, "Iso-charts: Stretch-driven Mesh Parameterization using Spectral Analysis", Eurographics Symposium on Geometry Processing (2004) [link](http://research.microsoft.com/en-us/um/people/johnsny/papers/isochart.pdf)

Sander et al. "Signal-Specialized Parametrization" Europgraphics 2002 [link](http://research.microsoft.com/en-us/um/people/johnsny/papers/ssp.pdf)
