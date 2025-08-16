|[[UVAtlas]]|
|---|

Calculate per-triangle IMT's from per-vertex data, to be used as input to [[UVAtlasCreate]] or [[UVAtlasPartition]]. This function allows you to calculate the IMT based off of any value in a mesh (color, normal, etc.).

```cpp
HRESULT UVAtlasComputeIMTFromPerVertexSignal(
    const XMFLOAT3* positions, size_t nVerts,
    const void* indices, DXGI_FORMAT indexFormat, size_t nFaces,
    const float *pVertexSignal,
    size_t signalDimension, size_t signalStride,
    std::function<HRESULT(float percentComplete)> statusCallBack,
    float* pIMTArray);
```

# Parameters

_pVertexSignal_: A float array of size signalStride * nVerts.

_signalDimension_: How many floats per vertex to use in calculating the IMT.

_signalStride_: The number of bytes per vertex in the vertex signal array. This must be a multiple of sizeof(float).

_pIMTArray_: The resulting IMT data which is passed to [[UVAtlasCreate]] or [[UVAtlasPack]] which is an array of 3 float values per face.

# Returns

These functions will succeed with an `S_OK` or will return an HRESULT error code (``E_INVALIDARG``, ``E_OUTOFMEMORY``, ``E_FAIL``, ``E_POINTER``, ``E_UNEXPECTED``, or ``HRESULT_FROM_WIN32(ERROR_ARITHMETIC_OVERFLOW)``).

If *statusCallBack* returns false, this function will return `E_ABORT`.

# Exceptions

These functions do not throw C++ exceptions, but are not marked `noexcept` because *statusCallBack* could generate one.
