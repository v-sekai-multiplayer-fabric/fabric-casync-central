# fabric-casync-central

Content-addressable chunk store (casync format) for multiplayer-fabric releases.

Chunks are pushed here by CI on each tagged release. The `.caibx` index files
ship as GitHub Release assets; this repo holds the chunk store that backs them.

## Layout

```
self/store/<4-char>/<chunk-id>.cacnk   — fabric-platform-central Burrito exe chunks
client/store/<4-char>/<chunk-id>.cacnk — godot-loop-slice client chunks (future)
server/store/<4-char>/<chunk-id>.cacnk — godot-loop-slice server chunks (future)
```

## Usage

Chunks are fetched by `fabric-platform-central` via `aria_storage` using the raw
GitHub URL as the store base:

```
https://raw.githubusercontent.com/v-sekai-multiplayer-fabric/fabric-casync-central/main/self/store
```

To inspect or extract manually with [desync](https://github.com/folbricht/desync):

```sh
desync extract \
  --store https://raw.githubusercontent.com/v-sekai-multiplayer-fabric/fabric-casync-central/main/self/store \
  fabric-platform-central.caibx \
  fabric-platform-central.exe
```
