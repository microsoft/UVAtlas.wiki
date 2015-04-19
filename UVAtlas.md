UVAtlas implements the same isochart atlas algorithm as was present in the deprecated D3DX9 utility library. For an overview of this technology, see the Direct3D 9 documentation on [MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/bb206321.aspx).

# Headers
The majority of the header files here are intended for internal implementation of the library only. Only the **Inc** folder is meant as a 'public' header for the library.

# Namespace
All the functions in the library are in the **DirectX** C++ namespace.

# Adding to a VS solution
In your application's solution, right-click on the Solution and use "Add \ Existing Project..." to add the appropriate .vcxproj file to your solution.

* _UVAtlas_2015_ is for Windows desktop applications building with VS 2015 
* _UVAtlas_2013_ is for Windows desktop applications building with VS 2013 Express for Desktop, VS 2013 Community, VS 2013 Professional or higher 
* _UVAtlas_2012_ is for Windows desktop applications building with VS 2012 Express for Desktop, VS 2012 Professional or higher 
* _UVAtlas_2010_ is for Windows desktop applications building with VS 2010 using the Windows 8.1 SDK 
* _UVAtlas_Windows10_ is for universal Windows apps building with VS 2015 targeting Windows 10 
* _UVAtlas_Windows81_ is for Windows Store apps building with VS 2013 targeting Windows 8.1 
* _UVAtlas_XboxOneXDK_ is for Xbox One exclusive apps building with VS 2012 using the Xbox One XDK 
* _UVAtlas_XboxOneADK_ is for Xbox One hub apps building with VS 2012 using the Xbox One ADK

In your application's project, right-click on the Project and use "References...", then "Add New Reference...", and then check the UVAtlas project name and click OK. For a Windows Store app or Xbox One solution, you need to set Reference Assembly Output to false since UVAtlas is a static C++ library and not a WinRT component.

 In your application's project settings, on the "C++ / General" page set Configuration to "All Configurations", set Platform to "All Platforms", and then add the relative path to `UVAtlas\Inc;`--assuming you have the UVAtlas folder in the same directory as your sln file, it should be `$(SolutionDir$)\UVAtlas\Inc;`--to the Additional Include Directories properties. Click Apply.

When using VS 2010 with the [Windows 8.1 SDK](http://go.microsoft.com/fwlink/?LinkID=323507), you'll need to apply the [correct .props files](http://blogs.msdn.com/b/vcblog/archive/2012/11/23/using-the-windows-8-sdk-with-visual-studio-2010-configuring-multiple-projects.aspx) to your projects as well as use the correct UVAtlas project.  

_Note: You'll likely want to add both DirectXTex and DirectXMesh to your solution as well, although it's not strictly required._

# Reference
Zhou et al, "Iso-charts: Stretch-driven Mesh Parameterization using Spectral Analysis", Eurographics Symposium on Geometry Processing (2004) [link](http://research.microsoft.com/en-us/um/people/johnsny/papers/isochart.pdf)

Sander et al. "Signal-Specialized Parametrization" Europgraphics 2002 [link](http://research.microsoft.com/en-us/um/people/johnsny/papers/ssp.pdf)
