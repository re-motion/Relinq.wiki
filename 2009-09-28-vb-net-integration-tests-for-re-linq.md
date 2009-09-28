Published on September 28th, 2009 at 10:07
# Recent changes in re-linq

[Michael Ketting](http://www.ohloh.net/accounts/michael_ketting) has added a VB.NET integration test project to re-linq and [announced it at the re-motion developers group](http://groups.google.com/group/re-motion-dev/browse_thread/thread/d77be9c10c9732b1). As I’ve noted in [my response to a recent comment](2009-09-03-recent-changes-in-re-linq), we’re confident that re-linq’s architecture can handle all kinds of expression trees the same way.

But being confident is not enough,  of course, we also need to test that assumption; and that’s why Michael created the [project](https://github.com/re-motion/Relinq-SqlBackend/tree/v2.0.0/IntegrationTests.VisualBasic). Read his [announcement](http://groups.google.com/group/re-motion-dev/browse_thread/thread/d77be9c10c9732b1) for more information.

Oh, and if you happen to notice that the project only contains two tests so far – that’s right. With Michael’s words:

> \[…\] since re-motion (and thus re-linq) is an open source  
> project, anyone willing to send us patches with integration tests  
> would be welcome.

So, go ahead and write some! :)

\- Fabian