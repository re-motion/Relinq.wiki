Published on August 28th, 2012 at 12:08
# Now on NuGet (with symbols)

In July 2011, [Henrik Feldt](https://www.nuget.org/profiles/henrik%20feldt) created a [NuGet package](http://nuget.org/packages/Remotion.Linq) for re-linq 1.13.111. Only one year later, we took notice of that, when [Chris Eldredge and Gordon Watts](https://groups.google.com/d/topic/re-motion-users/mJXj3ZKiqYc/discussion) gently asked us to update the outdated package.

Starting with re-linq 1.13.161, we’ve therefore decided to regularly publish NuGet packages in the course of our weekly build. The release policy is currently the same as for our CodePlex releases: whenever we have changes such as bugfixes or new features, we’ll release a new build of re-linq.

Note that the versioning of re-linq is still bound to that of [re-motion](http://www.re-motion.org) as, for now, the two projects are built together. This means that, at the moment, re-linq does not follow _semantic versioning –_ new releases may contain fixes, new features, or breaking changes, no matter how the version number changed. Also, strictly speaking, all 1.13 builds are internal builds without any support guarantees. On the other hand, these are also the builds we’re using at [rubicon](http://www.rubicon.eu), and we have confidence in their quality, so there isn’t much reason not to use them.

Also note that the _Remotion.Linq_ NuGet package only contains the re-linq front-end. If there is demand for a SQL Backend package, please [tell us so](https://groups.google.com/forum/?fromgroups#!forum/re-motion-users).

The packages we release to NuGet are _symbol packages_, which means that you can debug them and step into the code if you want to. You need to [configure Visual Studio](http://www.symbolsource.org/Public/Home/VisualStudio) to disable Just My Code, enable source server support, and add _SymbolSource.org_ as a symbol file location. And then…

![Debugging-re-linq-result.png](images/2021-08-28-image.png)

There is one caveat with debugging: The NuGet package contains the Release build of re-linq, so debugging might sometimes be bumpy, since the source code does not reflect the optimizations made by the C# compiler. But even so, when I tried it, it worked quite nicely.

\- Fabian