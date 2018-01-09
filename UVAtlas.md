UVAtlas implements the same isochart atlas algorithm as was present in the deprecated D3DX9 utility library. For an overview of this technology, see the Direct3D 9 documentation on [MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/bb206321.aspx).

# Headers
The majority of the header files here are intended for internal implementation of the library only. Only the **Inc** folder is meant as a 'public' header for the library.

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

> Note: This is the reverse definition of DirectXMesh's vertex remap arrays so this is not the same function as ``FinializeVB``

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

* **callbackFrequency**: This lets you specify how often the callback will be invoked. You can use the default value of ``UVATLAS_DEFAULT_CALLBACK_FREQUENCY``.

# Adding to a VS solution
In your application's solution, right-click on the Solution and use "Add \ Existing Project..." to add the appropriate ``.vcxproj`` file to your solution.

<table>
 <tr>
  <td>UVAtlas_2017_Win10</td>
  <td>Windows desktop applications for Windows Vista SP2 or later building with VS 2017 Community, Professional or higher with the Windows 10 SDK (16299).</td>
 </tr>
 <tr>
  <td>UVAtlas_Windows10</td>
  <td>Universal Windows Platform (UWP) apps building with VS 2017 with the Windows 10 SDK (16299).<br /><I>The Windows SDK (14393) is also required unless you modify the minimum supported OS setting</I>.</td>
 </tr>
 <tr>
  <td>UVAtlas_XboxOneXDK_2017</td>
  <td>Xbox One exclusive apps building with VS 2017 using the Xbox One XDK (<I>June 2017 QFE 4 or later recommended</I>).</td>
 </tr>
</table>

> For VS 2017, use of the [15.3 update](https://blogs.msdn.microsoft.com/chuckw/2017/08/14/visual-studio-2017-15-3-update/) or later is recommended.

<table>
 <tr>
  <td>UVAtlas_2015</td>
  <td>Windows desktop applications for Windows Vista SP2 or later building with VS 2015 Express for Desktop, VS 2015 Community, VS 2015 Professional or higher.</td>
 </tr>
 <tr>
  <td>UVAtlas_2015_Win10</td>
  <td>Windows desktop applications for Windows Vista SP2 or later building with VS 2015 Express for Desktop, VS 2015 Community, VS 2015 Professional or higher with Windows SDK (14393).</td>
 </tr>
 <tr>
  <td>UVAtlas_Windows10_2015</td>
  <td>Universal Windows Platform (UWP) apps building with VS 2015 with the Windows 10 SDK (14393).<br /></td>
 </tr>
 <tr>
  <td>UVAtlas_XboxOneXDK_2015</td>
  <td>Xbox One exclusive apps building with VS 2015 using the Xbox One XDK.</td>
 </tr>
</table>

> For VS 2015, use of the [Update 3](https://blogs.msdn.microsoft.com/chuckw/2016/06/27/visual-studio-2015-update-3/) is recommended.

<table>
 <tr>
  <td>UVAtlas_2013</td>
  <td>Windows desktop applications for Windows Vista SP2 or later building with VS 2013 Express for Desktop, VS 2013 Community, VS 2013 Professional or higher.</td>
 </tr>
 <tr>
  <td>UVAtlas_Windows81</td>
  <td>Windows Store apps building with VS 2013 targeting Windows 8.1.</td>
 </tr>
</table>

> For VS 2013, use of the [Update 5](https://blogs.msdn.microsoft.com/chuckw/2015/07/20/visual-studio-2013-update-5/) is recommended.

In your application's project, right-click on the **Project** and use "References...", then "Add New Reference...", and then check the UVAtlas project name and click OK. For a universal Windows app, Windows Store app or Xbox One solution, you need to set _Reference Assembly Output_ to false since UVAtlas is a static C++ library and not a WinRT component.

 In your application's project settings, on the "C++ / General" page set Configuration to "All Configurations", set Platform to "All Platforms", and then add the relative path to `UVAtlas\Inc;`--assuming you have the UVAtlas folder in the same directory as your ``sln`` file, it should be `$(SolutionDir$)\UVAtlas\Inc;`--to the _Additional Include Directories_ properties. Click Apply.

See also the [Visual C++ Team Blog](http://blogs.msdn.com/b/vcblog/archive/2010/05/03/flexible-project-to-project-references.aspx)

> You'll likely want to add both [DirectXTex](http://go.microsoft.com/fwlink/?LinkId=248926) and [DirectXMesh](http://go.microsoft.com/fwlink/?LinkID=324981) to your solution as well, although it's not strictly required.

# Reference
Zhou et al, "Iso-charts: Stretch-driven Mesh Parameterization using Spectral Analysis", Eurographics Symposium on Geometry Processing (2004) [link](http://research.microsoft.com/en-us/um/people/johnsny/papers/isochart.pdf)

Sander et al. "Signal-Specialized Parametrization" Europgraphics 2002 [link](http://research.microsoft.com/en-us/um/people/johnsny/papers/ssp.pdf)
