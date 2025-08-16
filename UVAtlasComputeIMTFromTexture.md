|[[UVAtlas]]|
|---|

Calculates per-triangle IMT's from a texture mapped onto a mesh, to be used as input to [[UVAtlasCreate]] or [[UVAtlasPartition]].

```cpp
HRESULT UVAtlasComputeIMTFromTexture(
    const XMFLOAT3* positions, const XMFLOAT2* texcoords, size_t nVerts,
    const void* indices, DXGI_FORMAT indexFormat, size_t nFaces,
    const float* pTexture, size_t width, size_t height,
    DWORD options,
    std::function<HRESULT(float percentComplete)> statusCallBack,
    float* pIMTArray);
```

# Parameters

_pTexture_: A float array of _width_ * _height_ * 4 in size. This data should be in ``DXGI_FORMAT_R32G32B32A32_FLOAT`` format. You can use DirectXTex functions to convert arbitrary format textures to this form.

_options_: A combination of ``UVATLAS_IMT`` flags
* ``UVATLAS_IMT_DEFAULT`` - The default is no wrapping in either U or V.
* ``UVATLAS_IMT_WRAP_U`` - Wrap in the U dimension
* ``UVATLAS_IMT_WRAP_V`` - Wrap in the V dimension
* ``UVATLAS_IMT_WRAP_UV`` - Wrap in both the U and V dimensions.
_pIMTArray_: The resulting IMT data which is passed to [[UVAtlasCreate]] or [[UVAtlasPack]] which is an array of 3 float values per face.

# Returns

These functions will succeed with an `S_OK` or will return an HRESULT error code (``E_INVALIDARG``, ``E_OUTOFMEMORY``, ``E_FAIL``, ``E_POINTER``, ``E_UNEXPECTED``, ``HRESULT_FROM_WIN32(ERROR_ARITHMETIC_OVERFLOW)``, or ``HRESULT_FROM_WIN32(ERROR_NOT_SUPPORTED)``).

If *statusCallBack* returns false, this function will return `E_ABORT`.

# Exceptions

These functions do not throw C++ exceptions, but are not marked `noexcept` because *statusCallBack* could generate one.

# Remarks

Given a texture that maps over the surface of the mesh, the algorithm computes the IMT for each face. This will cause triangles containing lower-frequency signal data to take up less space in the final texture atlas when parameterized with the UVAtlas functions. The texture is assumed to be interpolated over the mesh bi-linearly.
