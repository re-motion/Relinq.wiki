Published on December 30th, 2009 at 16:32
# re-linq and partial trust"

[Paul Wideman](http://paulwideman.com/softwareartist) has asked on the [re-motion users group](http://groups.google.com/group/re-motion-users/browse_thread/thread/9c50181663ceaf6d?pli=1) whether there was any reason of why re-linq and the re-motion assemblies it depends on don't have the [`AllowPartiallyTrustedCallersAttribute`](http://msdn.microsoft.com/en-us/library/system.security.allowpartiallytrustedcallersattribute.aspx) set.

You can read my full answer on the [group](http://groups.google.com/group/re-motion-users/browse_thread/thread/9c50181663ceaf6d?pli=1), but in a nutshell, I believe that re-linq will be able to function in partially trusted scenarios soon. In the meantime, there's nothing that prevents you from adding the attribute and compiling re-linq yourself.

Paul has written a [blog post](http://paulwideman.com/softwareartist/2009/12/30/using-nhibernate-linq-in-medium-trust/) about doing exactly that in order to make use of the new NHibernate LINQ provider in partial trust scenarios.
