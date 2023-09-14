# Overview
Chunks are loaded through the ChunkWorker class which makes use of the ChunkFactory class.
Here is the diagram of how these classes interact and how they create chunks.

![ChunkWorker](https://github.com/Non-Euclidean-World/Hyper/assets/95054664/5a4408e0-2964-4897-b8db-45f11890ae02)

Chunk worker launches 2 threads: LoadChunks and SaveChunks which are responsible for creating and saving voxels of a chunk.
The main thread orders these 2 threads which chunks to create and which ones to save. It also creates the creates chunks from voxels. This is done on the main thread because OpenGL does not support multithreading.

# Important collections
* Chunks - The list of existing chunks that are being rendered.
* ExistingChunks - Hash set of the positions of all chunks that exist or will exist in the supposed to be loaded.
* ChunksToLoad - Queue of positions of chunks that have to be loaded.
* LoadedChunks - Queue of chunks that have been loaded.
* ChunksToSaveQueue - Queue of positions of chunks that have to be saved.
* ChunksToSaveDictionary - Dictionary of chunk positions and chunk pool indexes that have to be saved.
* SavedChunks - Hash set of all the chunks that have been saved to the disk.
* ChunkFactory.VoxelPool - Array of Voxel fields. Instead of creating new voxel fields the voxel fields from this array are edited.
* ChunkFactory.FreeVoxels - Queue of all indexes of VoxelPool that are not being used. (are not referenced in Chunks, LoadedChunks or ChunksToSave)

# Lifetime of a chunk
1. Main thread checks ExistingChunks list for a chunks at a given position that is close enough to the player. 
- EnqueueLoadingChunks()

2. Main thread adds the position to ExistingChunks list and to ChunksToLoad queue. (We add the position to existing chunks to make sure that we don't add the same position multiple times). 
- EnqueueLoadingChunks()

3. LoadChunks thread takes the position from the queue. It checks SavedChunks HashSet for the position. If the position is in the HashSet we go to step 4a. Else we go to step 4b. 
- EnqueueLoadingChunks()

4a. LoadChunks thread calls ChunkFactory which loads a voxel field from a disk. 
- EnqueueLoadingChunks()

4b. LoadChunks thread calls ChunkFactory which creates a new voxel field. 
- EnqueueLoadingChunks()

5. ChunkFactory takes an index from FreeVoxels queue. The chunk is loaded into VoxelPool[index]. 
- ChunkFactory.LoadChunk() or ChunkFactory.GenerateChunk()

6. The index is returned to ChunkWorker which then creates a new Chunk (without VAO) and saves it into LoadedChunks queue. 
- LoadChunks()

7. Main thread takes the chunks from LoadedChunks and creates the VAO. It the saves it into Chunks (the list of chunks from Scene class). 
- ResolveLoadedChunks()

8. Main thread checks ExistingChunks for all chunks that are further away from the player than RenderDistance. It then removes these chunks from Chunks and from ExistingChunks. It then adds the chunk position to ChunksToSaveQueue and adds (chunks position, chunk voxel pool index) to ChunksToSaveDictionary. If the chunk was already in ChunksToSaveDictionary it replaces the old index with the new one and adds the old index to ChunkFactory.FreeVoxels. 
- DeleteChunks()

9. SaveChunks thread takes a chunk position from ChunksToSaveQueue. It then takes the matching record from ChunksToSaveDictionary and calls ChunkFactory.SaveChunkData with the index and the chunk position. 
- SaveChunks()

10. ChunkFactory saves the chunk to disk. If the chunk is already saved the save is overwritten. What is saved is the Voxel Field in the file and the positing in the file name. 
- ChunkFactory.SaveChunkData()


