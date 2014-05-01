The master implementation of Tupl has code that can both follow splits and repair splits in place.

In order to speed up implementation of the Tupl-unsafe, I've proposed only implementing code that repairs splits before following them.

The proposed implementation would:

1. Check to see if the child had split before the releasing the parent latch
2. If the child has split the parent will update itself holding both parent and child latches

The problem with this approach is that is makes designing load using shared latches impossible, since this requires all operations to potentially write to nodes. The fast load is not planned for initial release of Tupl-unsafe, therefore this issue can be dealt with later. There are many ways to work around that restriction that do not require traversal code to follow splits. I will document some of those thoughts later.

Secondly, in-order to prevent this from introducing long delays during traversals, as in Tupl-master when splits happen they are required to rebuild the split node eagerly -- the new node must be created and populated as soon as the split occurs. At the end of an insert the only action that remains should be updating the parent. Updating the parent may cause more splits.

After the split completes we can either start a optimistic traversal upwards to propagate the split all the way to the root or we can just depend on lazy repair. This can be decided later.