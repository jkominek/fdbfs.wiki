* ???
  * At some point I intend to switch from Protobufs to FlatBuffers or Cap'n Proto, or something.
* 2019-10-07 KV layout changed
  * fileblocks and dirents moved away from the inode records in KV-space. you could transform the old format into the new one programmatically if the filesystem was offline. no code exists for that. do a dump and restore.