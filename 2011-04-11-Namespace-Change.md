Published on April 11th, 2011 at 12:48

# Namespace Change

Today’s blog-post is about the [recent namespace change in re-linq](https://re-motion.atlassian.net/browse/RM-3791).

About a month ago, we restructured re-motion’s folders and namespaces to make re-linq a top-level project within re-motion. This move had been a long time coming but the time was never right until now. It is also the first step towards pushing the re-linq source code into the CodePlex repository entirely. This second move will happen some time in the future.

What does this mean for re-linq’s…

* …users?
New namespaces and assemblies (Remotion.Linq instead of Remotion.Data.Linq). This is going to be the last foreseeable change in the namespace and assembly structure that will affect re-linq’s frontend (Remotion.Linq.dll).
* …developers?
The source code is now better isolated from the rest of re-motion, making it easier to work with.

We also dropped the continuous upload to our own build share, only pushing the builds to CodePlex instead.

\- Michael