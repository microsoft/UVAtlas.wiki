|[[UVAtlas]]|
|---|

Calculates per-triangle IMT's from a custom application-specified signal that varies over the surface of the mesh (generally at a higher frequency than vertex data), to be used as input to [[UVAtlasCreate]] or [[UVAtlasPartition]]. The signal is evaluated via a user-specified callback function.

```cpp
HRESULT UVAtlasComputeIMTFromSignal(
    const XMFLOAT3* positions, const XMFLOAT2* texcoords, size_t nVerts,
    const void* indices, DXGI_FORMAT indexFormat, size_t nFaces,
    size_t signalDimension, float maxUVDistance,
    std::function <HRESULT(const DirectX::XMFLOAT2 *uv, size_t primitiveID,
        size_t signalDimension, void* userData, float* signalOut)> signalCallback,
    void *userData,
    std::function<HRESULT(float percentComplete)> statusCallBack,
    float* pIMTArray);
```

# Parameters

_signalDimension_: How many floats per vertex to use in calculating the IMT.

_maxUVDistance_: The subdivision will continue until the distance between all vertices is at most this value.

_signalCallback_: Callback to use to get the signal. It is given the uv coordinates of a vertex, a face id, the number of floats to generate, and an optional _userData_ pointer.

_pIMTArray_: The resulting IMT data which is passed to [[UVAtlasCreate]] or [[UVAtlasPack]] which is an array of 3 float values per face.

# Returns

These functions will succeed with an `S_OK` or will return an HRESULT error code (``E_INVALIDARG``, ``E_OUTOFMEMORY``, ``E_FAIL``, ``E_POINTER``, ``E_UNEXPECTED``, or ``HRESULT_FROM_WIN32(ERROR_ARITHMETIC_OVERFLOW)``).

If *statusCallBack* returns false, this function will return `E_ABORT`.

# Exceptions

These functions do not throw C++ exceptions, but are not marked `noexcept` because *statusCallBack* could generate one.

# Remarks

This function requires that the input mesh contain a signal-to-mesh texture mapping (i.e.. texture coordinates). It allows the user to define a signal arbitrarily over the surface of the mesh.
