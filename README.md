# Reproduction step

`deno task componentize`

results in 

```bash
(jco componentize) BadResource: Bad resource ID
    at ext:deno_node/_fs/_fs_read.ts:75:39
    at Object.read (ext:deno_node/_fs/_fs_read.ts:88:5)
    at <computed> (ext:deno_node/internal/fs/streams.mjs:238:8)
    at new Promise (<anonymous>)
    at ReadStream._read (ext:deno_node/internal/fs/streams.mjs:236:9)
    at ReadStream.Readable.read (node:_stream_readable:617:12)
    at pollStateCheck (file:///project/node_modules/.deno/@bytecodealliance+preview2-shim@0.17.5/node_modules/@bytecodealliance/preview2-shim/lib/io/worker-thread.js:1016:28)
    at handle (file:///project/node_modules/.deno/@bytecodealliance+preview2-shim@0.17.5/node_modules/@bytecodealliance/preview2-shim/lib/io/worker-thread.js:631:9)
    at file:///project/node_modules/.deno/@bytecodealliance+preview2-shim@0.17.5/node_modules/@bytecodealliance/preview2-shim/lib/synckit/index.js:114:48
    at file:///project/node_modules/.deno/@bytecodealliance+preview2-shim@0.17.5/node_modules/@bytecodealliance/preview2-shim/lib/synckit/index.js:121:15 {
  code: undefined
}
```