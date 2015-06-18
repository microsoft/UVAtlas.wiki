This function applies a vertex remap from [[UVAtlasCreate]] or [[UVAtlasPartition]] to a vertex buffer if data beyond the content of ``UVAtlasVertex`` is used.

The data from the uv texture coordinates in _vMeshOutVertexBuffer_ must be merged into the final VB after applying the remap.

**Note:** This is the reverse definition of DirectXMesh's vertex remap arrays so this is not the same function as _FinializeVB_.

    HRESULT UVAtlasApplyRemap(
        const void* vbin, size_t stride, size_t nVerts,
        size_t nNewVerts, const uint32_t* vertexRemap, void* vbout );

# Remark

This is the pseudo-code for applying the UVAtlas vertex remap to a vertex buffer:

    for each j in nTotalVerts
       oldIndex = vertexRemap[ j ];
       if (oldIndex != -1)
           assert( oldIndex < nVerts );
           memcpy( newVB + j * stride,
                   oldVB + oldIndex * stride,
                   stride )
