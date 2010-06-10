Published on June 10th, 2010 at 09:43
# re-linq now with partial trust support

I’m happy to announce that re-linq is going to support partial trust environments out of the box starting from build 1.13.63, which is due at the end of this week. Once it’s ready, you can get it here: https://www.nuget.org/packages/Remotion.Linq. The SVN trunk already includes the partial trust feature.

re-linq can also be used from ASP.NET medium trust, but some LINQ query features (such as anonymous types created by the C# compiler or access to local variables from a query) require reflection permissions not available in default medium trust. Note that the C# compiler often automatically uses anonymous types when you write a LINQ query with multiple from clauses or joins.

In order to be able to parse such queries using re-linq (or any other LINQ provider, I assume), the ReflectionPermission must explicitly be granted with the MemberAccess permission flag in addition to the default ASP.NET medium trust permissions.

_Copied from our [mailing list](http://groups.google.com/group/re-motion-users/browse_thread/thread/76eec25a0757bafd). Please post any questions about this feature to the list._

Actually, there wasn’t much work to do to enable partial trust support within re-linq, it was only a matter of [applying the AllowPartiallyTrustedCallersAttribute](http://groups.google.com/group/re-motion-users/browse_thread/thread/9c50181663ceaf6d/d2e8d667a2bf5e3d) to the relevant assemblies. However, before we published this feature, we wanted to be able to run our integration tests within a partially trusted sandbox in order to ensure that everything was really working. [Andreas Obkircher](http://www.ohloh.net/accounts/obi111) implemented this. He implemented [Sandbox utility classes](https://github.com/re-motion/Framework/tree/v3.0.0/Remotion/Development/Sandboxing.NUnit2/UnitTesting/Sandbox.cs) and even had to patch NUnit, which otherwise wouldn’t support partial trust in the version we are using.

So, I just want to say: Good job, Andreas!

\- Fabian