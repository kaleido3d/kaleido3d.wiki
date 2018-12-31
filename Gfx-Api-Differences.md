
# Differences between Vk, D3D & MTL

| GFX Object\API | Vulkan | Direct3D12 | Metal |
|:-:|:-:|:-:|:-:|
|CommandBuffer|Secondary|Bundle|ParallelCommandEncoder|
|PipelineState|Pipeline|PipelineState|PipelineState|
|BindingLayout|PipelineLayout|RootSignature|-|
|BindingGroup|DescriptorSet|DescriptorHeap|-|
|RenderPass|RenderPass|-|RenderPassDesc|
|SwapChain|SwapChain|SwapChain|MTLLayer|
|RenderTarget|Framebuffer & ImageView|Resource & RTV|MTLLayer|
|Barrier|MemoryBarrier|ResourceBarrier|textureBarrier|
|Buffer|Buffer|Resource|MTLBuffer|
|Texture|Image|Resource|MTLTexture|
|BufferView|BufferView|DSV/UAV/SRV/RTV|-|
|TextureView|ImageView|DSV/UAV/SRV/RTV|-|
|MemoryAllocator|||MTLHeap|

# Debug Utility

| API | Vulkan | Direct3D12 | Metal |
|:-:|:-:|:-:|:-:|
|Object Name| DebugMarkerSetObjectName | SetName | label |
|Command| DebugMarkerInsert | PIXSetMarker | insertDebugSignpost |
|| DebugMarkerBegin | PIXBeginEvent | pushDebugGroup |
|| DebugMarkerEnd | PIXEndEvent | popDebugGroup |

# Shader Resource Binding

```cpp
m_commandList->SetGraphicsRootSignature(m_rootSignature.Get()); // Bind Pipeline Layout
ID3D12DescriptorHeap* ppHeaps[] = { m_cbvHeap.Get() };
m_commandList->SetDescriptorHeaps(_countof(ppHeaps), ppHeaps); // Bind Resources

CD3DX12_GPU_DESCRIPTOR_HANDLE gpuHandle(
	m_cbvHeap->GetGPUDescriptorHandleForHeapStart(), 
	m_deviceResources->GetCurrentFrameIndex(), 
	m_cbvDescriptorSize);
m_commandList->SetGraphicsRootDescriptorTable(0, gpuHandle); // Bind Resource Location
```

```cpp
vkUpdateDescriptorSets..

// for vulkan
vkCmdBindDescriptorSets(drawCmdBuffer, VK_PIPELINE_BIND_POINT_GRAPHICS, pipelineLayout, 0, 1, &descriptorSet, 0, NULL);
```