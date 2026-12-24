---
'@lexical/yjs': patch
---

[fix] Keep an element selection point inside its element when a remote delete leaves its offset out of bounds

Verify: in a collaborative editor with no local awareness state, put the caret after the last of several line breaks or decorators, delete them from another client, and check that the caret stays in that block.
