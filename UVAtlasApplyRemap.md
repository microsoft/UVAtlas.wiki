|[[UVAtlas]]|
|---|

This function applies a vertex remap from [[UVAtlasCreate]] or [[UVAtlasPartition]] to a vertex buffer if data beyond the content of ``UVAtlasVertex`` is used.

The data from the uv texture coordinates in _vMeshOutVertexBuffer_ must be merged into the final VB after applying the remap.

```cpp
HRESULT UVAtlasApplyRemap(
    const void* vbin, size_t stride, size_t nVerts,
    size_t nNewVerts, const uint32_t* vertexRemap, void* vbout );
```

# Returns

These functions will succeed with an `S_OK` or will return an HRESULT error code (``E_INVALIDARG``, ``E_OUTOFMEMORY``, ``E_FAIL``, ``E_POINTER``, ``E_UNEXPECTED``, ``HRESULT_FROM_WIN32(ERROR_ARITHMETIC_OVERFLOW)``, or ``HRESULT_FROM_WIN32(ERROR_NOT_SUPPORTED)``).

# Exceptions

These functions are marked `noexcept`, and do not throw C++ exceptions.

# Remark

This is the pseudo-code for applying the UVAtlas vertex remap to a vertex buffer:

```
    for each j in nTotalVerts
       oldIndex = vertexRemap[ j ];
       if (oldIndex != -1)
           assert( oldIndex < nVerts );
           memcpy( newVB + j * stride,
                   oldVB + oldIndex * stride,
                   stride )
```
