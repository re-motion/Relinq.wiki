Published on September 10th, 2009 at 13:44

# re-linq on CodePlex

Fabian had the news [first](2009-11-09-re-linq-now-on-codeplex), but here it is: We wanted to take re-motion to CodePlex already, but LGPL v3 is not a valid license there. We modified the license headers of re-motion from LGPL v3 to “LGPL v2.1 or later”, so we should be cool with CodePlex.

Here’s the link: http://relinq.codeplex.com

All the stuff, including the Subversion repository, is still here on re-motion.org, and CodePlex has only a few links and downloads. That’s a first step, and we believe that some people will learn about re-linq only through its presence on CodePlex.

Later, we plan to decouple re-linq from the rest of re-motion, since there is not a lot of shared code: re-linq uses almost nothing from re-motion, and it should therefore be a separate project, with a separate release cycle.

re-store (re-motion’s ORM) uses re-linq and will continue to do so. In upcoming releases, re-store will be treated just like [any other downstream project](http://nhforge.org/) from re-linq’s perspective.

\- Stefan

## Comments 
### Marcus Ewald - March 09th, 2011 at 22:22
CodePlex does make exemptions for Open Source licenses not normally selectable. For example, I have a project on CodePlex (http://nuclexframework.codeplex.com) that uses the IBM CPL 1.0.

### Stefan Wenig - March 10th, 2011 at 08:57
That’s what we were hoping! I will follow your progress under the September sun in Italy though, and Fabian is OOF too. Mathias might be able to help you over the next two weeks.