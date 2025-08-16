|[[UVAtlas]]|
|---|

Create a UV atlas for a mesh, which is then followed by a call to [[UVAtlasPack]].

```cpp
HRESULT UVAtlasPartition(
    const XMFLOAT3* positions, size_t nVerts,
    const void* indices, DXGI_FORMAT indexFormat, size_t nFaces,
    size_t maxChartNumber, float maxStretch,
    const uint32_t *adjacency, const uint32_t *falseEdgeAdjacency,
    const float *pIMTArray,
    std::function<HRESULT(float percentComplete)> statusCallBack,
    float callbackFrequency,
    UVATLAS options,
    std::vector<UVAtlasVertex>& vMeshOutVertexBuffer,
    std::vector<uint8_t>& vMeshOutIndexBuffer,
    std::vector<uint32_t>* pvFacePartitioning,
    std::vector<uint32_t>* pvVertexRemapArray,
    std::vector<uint32_t>& vPartitionResultAdjacency,
    float *maxStretchOut = nullptr, size_t *numChartsOut = nullptr);
```

# Parameters

See [[UVAtlasCreate]] which details the majority of the parameters to this function.

_vPartitionResultAdjacency_: Contains three values per face. This is used as input to the [[UVAtlasPack]].

# Returns

These functions will succeed with an `S_OK` or will return an HRESULT error code (``E_INVALIDARG``, ``E_OUTOFMEMORY``, ``E_FAIL``, ``E_POINTER``, ``E_UNEXPECTED``, ``HRESULT_FROM_WIN32(ERROR_ARITHMETIC_OVERFLOW)``, or ``HRESULT_FROM_WIN32(ERROR_NOT_SUPPORTED)``).

If *statusCallBack* returns false, this function will return `E_ABORT`.

# Exceptions

These functions do not throw C++ exceptions, but are not marked `noexcept` because *statusCallBack* could generate one.

# Remarks

UVAtlas can partition mesh geometry two ways:

* Based on the number of charts
* Based on the maximum allowed stretch. If the maximum allowed stretch is 0, each triangle will likely be in its own chart
