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
