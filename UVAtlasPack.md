|[[UVAtlas]]|
|---|

Pack mesh partitioning data into an atlas from the partition created by [[UVAtlasPartition]]

```cpp
HRESULT UVAtlasPack(
    std::vector<UVAtlasVertex>& vMeshVertexBuffer,
    std::vector<uint8_t>& vMeshIndexBuffer, DXGI_FORMAT indexFormat,
    size_t width, size_t height,
    float gutter,
    const std::vector<uint32_t>& vPartitionResultAdjacency,
    std::function<HRESULT(float percentComplete)> statusCallBack,
    float callbackFrequency);
```

# Parameters

_vMeshVertexBuffer_, _vMeshIndexBuffer_, _pPartitionResultAdjacency_: Mesh data returned from [[UVAtlasPartition]]

_width_, _height_: The width and height of the texture the atlas will be used on.

_gutter_: The minimum distance, in texels between two charts on the atlas. This gets scaled by the width, so if gutter is 2.5, and it is used on a 512x512 texture, then the minimum distance will be 2.5 / 512 in u-v space.

# Returns

These functions will succeed with an `S_OK` or will return an HRESULT error code (``E_INVALIDARG``, ``E_OUTOFMEMORY``, ``E_FAIL``, ``E_POINTER``, ``E_UNEXPECTED``, ``HRESULT_FROM_WIN32(ERROR_ARITHMETIC_OVERFLOW)``, or ``HRESULT_FROM_WIN32(ERROR_NOT_SUPPORTED)``).

If *statusCallBack* returns false, this function will return `E_ABORT`.

# Exceptions

These functions do not throw C++ exceptions, but are not marked `noexcept` because *statusCallBack* could generate one.
