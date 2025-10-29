https://go.microsoft.com/fwlink/?LinkID=512686

:warning: *This library is in maintenance mode and is provided as-is. New feature development has ceased, but critical bug fixes and updates to support new toolchains and dependencies may still be made.*

[![GitHub All Releases](https://img.shields.io/github/downloads/Microsoft/UVAtlas/total?style=for-the-badge) ![GitHub Release Date](https://img.shields.io/github/release-date/Microsoft/UVAtlas?style=for-the-badge)](https://github.com/microsoft/UVAtlas/releases/latest)

[![Nuget Win32](https://img.shields.io/nuget/dt/uvatlas_desktop_2019?label=NuGet%20%28Win32%29&style=for-the-badge)](https://www.nuget.org/packages/uvatlas_desktop_2019/)

![GitHub last commit](https://img.shields.io/github/last-commit/Microsoft/UVAtlas?style=for-the-badge) ![Code size](https://img.shields.io/github/languages/code-size/Microsoft/UVAtlas?style=for-the-badge)

![Azure DevOps VS 2019](https://img.shields.io/azure-devops/build/mscodehub/c083e54b-cdc7-4b8b-8bf6-0d874500b610/2219?label=BUILD%20%28VS%202019%29&style=for-the-badge)
![Azure DevOps VS 2022](https://img.shields.io/azure-devops/build/mscodehub/c083e54b-cdc7-4b8b-8bf6-0d874500b610/2220?label=BUILD%20%28VS%202022%29&style=for-the-badge)

![Azure DevOps CMake](https://img.shields.io/azure-devops/build/mscodehub/c083e54b-cdc7-4b8b-8bf6-0d874500b610/2221?label=BUILD%20%28CMake%29&style=for-the-badge)
![Azure DevOps CMake Latest](https://img.shields.io/azure-devops/build/mscodehub/c083e54b-cdc7-4b8b-8bf6-0d874500b610/2222?label=BUILD%20%28CMake%20VS%202022%29&style=for-the-badge)

![Azure DevOps WSL](https://img.shields.io/azure-devops/build/mscodehub/c083e54b-cdc7-4b8b-8bf6-0d874500b610/2224?label=BUILD%20%28WSL%20GCC%2011%29&style=for-the-badge)
![Azure DevOps WSL](https://img.shields.io/azure-devops/build/mscodehub/c083e54b-cdc7-4b8b-8bf6-0d874500b610/3451?label=BUILD%20%28WSL%20GCC%2013%29&style=for-the-badge)
![Azure DevOps MinGW](https://img.shields.io/azure-devops/build/mscodehub/c083e54b-cdc7-4b8b-8bf6-0d874500b610/2225?label=BUILD%20%28MinGW%29&style=for-the-badge)

![Azure DevOps test suite build](https://img.shields.io/azure-devops/build/mscodehub/c083e54b-cdc7-4b8b-8bf6-0d874500b610/2226?label=BUILD%20%28TEST%20SUITE%29&style=for-the-badge)
![Azure DevOps test suite build VS 2022](https://img.shields.io/azure-devops/build/mscodehub/c083e54b-cdc7-4b8b-8bf6-0d874500b610/2227?label=BUILD%20%28TEST%20SUITE%20VS%202022%29&style=for-the-badge)

![DirectX Logo](https://github.com/Microsoft/UVAtlas/wiki/Dx_logo.GIF) **UVAtlas**, a shared source library for creating and packing an isochart texture atlas. For some recent changes, see [this blog post](https://walbourn.github.io/github-project-updates-2025/).

![Isochart](https://github.com/Microsoft/UVAtlas/wiki/isochart.jpg)

See this [blog post](https://walbourn.github.io/uvatlas-return-of-the-isochart/) and [Microsoft Docs](https://docs.microsoft.com/windows/win32/direct3d9/using-uvatlas) for an overview.

[[UVAtlas]] library

[[UVAtlasTool]]

[[Resources]]

# NuGet
UVAtlas is also available from the NuGet Gallery:
* [Windows desktop app using VS 2019 or VS 2022](https://www.nuget.org/packages/uvatlas_desktop_2019)

# vcpkg C++ Package Manager

UVAtlas has a vcpkg installation [port](https://github.com/microsoft/vcpkg/tree/master/ports/uvatlas) as well.

# Porting from D3DX

See [this post](https://aka.ms/Kfsdiu) for a complete listing of D3DX equivalents.

# Support

For bug reports and feature requests, please use GitHub [issues](https://github.com/microsoft/UVAtlas/issues) for this project.

# Security

The UVAtlas library functions are invoked by client code. While effort is made to validate parameters and arguments in code, the client code is responsible for validating any relevant user-input.

This project is subject to Microsoft's Open Source [Security Policy](https://github.com/microsoft/UVAtlas/blob/main/SECURITY.md).

For a list of known vulnerabilities, see [GitHub](https://github.com/microsoft/UVAtlas/security/advisories).

A [minisign](https://jedisct1.github.io/minisign/) signature file is attached to the GitHub release. To verify the signature, download the `.minisig` file and `.zip` and run:

```
minisign -Vm UVAtlas-???.zip -P RWTzwEYN1MsFqkM7jZSD40qno+B4scRpbEYkiAvP6fpEE1D+r/IA9Dqc
```

The pre-built binaries attached to the release are Authenticode signed with the *Microsoft 3rd Party Application Component* certificate.

## Contributing

This project welcomes contributions and suggestions. Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need to provide a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions provided by the bot. You will only need to do this once across all repos using our CLA.

Tests for new features should also be submitted as a PR to the [Test Suite](https://github.com/walbourn/uvatlastest/wiki) repository.

## Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos are subject to those third-party's policies.

# Credits

The UVAtlas library is the work of Xin Huang and Chuck Walbourn, with contributions from Chris Messer, Steve Schroeder, Microsoft Research China, and Team Bungie.

Thanks to Andrew Farrier and Scott Matloff for their on-going help with code reviews.

