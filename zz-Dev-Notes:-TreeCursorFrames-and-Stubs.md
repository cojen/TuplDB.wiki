_From e-mail correspondence with @broneill:_

CursorFrames are owned by Cursors, and Cursors are owned by the user. When a Cursor is acted upon by the user or is reset, CursorFrames can be safely deleted. For thread safety when binding/unbinding, the Node latch is used.

Another thread which is altering the Tree might see CursorFrames in a Node, and it must fix the positions or rebind the CursorFrames. Rebinding is just pointer movement, hence the use of a dynamically allocated vector doesn't really make much sense. Recall too that Nodes cannot be evicted when it has any CursorFrames bound to it, further ensuring that CursorFrames are not left dangling. The relationship is similar to hazard references.

When the Tree height grows, all CursorFrames bound to the old root are given a new parent CursorFrame. Ownership of the new CursorFrame is effectively transferred to child, and indirectly to the user's Cursor instance.

When the Tree height shrinks, the thread performing this action cannot delete any CursorFrames. The way the code deals with this is through a node "stub", which I mentioned last night. A stub is an empty parent node of the Tree's root node, and stubs can be linked as the tree height shrinks even more. When the tree height grows again, it fills out the stubs and promotes them to be the new root. A CursorFrame which was bound to the stub might have never observed the sequence of: root -> stub -> root.

The Tree class has a special Stub class defined, and Stub instances are dynamically allocated. There's no requirement that Stub instances ever be freed. B-trees don't typically grow that high, and the memory overhead of a bunch of Stubs following a massive delete is pretty low. When a Tree is closed, the Stubs can be safely freed. A special sequence of operations is performed already to ensure that closing a Tree is safe.