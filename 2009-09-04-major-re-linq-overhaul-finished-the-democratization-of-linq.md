Published on September 4th, 2009 at 13:27

# Major re-linq overhaul finished: the democratization of LINQ

As Fabian recently [posted](2009-07-31-re-linq-end-of-refactoring-ndash-at-least-for-now), [re-linq](2009-04-23-introducing-re-linq-a-general-purpose-linq-provider-infrastructure) just got its body parts reassembled. This is good news for everyone who wants to create a capable LINQ provider. Fabian has the details, but let me phrase it for mere mortals like myself.

Creating LINQ providers used to be a pain. It looked easy from a distance, since LINQ is similar to most query languages in many ways (including SQL, NHibernate’s HQL, Entity Framework’s Entity SQL or even the querying part of XQuery). How hard can it be to transform a LINQ abstract syntax tree (AST) to any of those? The problem is, LINQ won’t give you such a tree, but something entirely different that is really hard to translate to anything.

The main trick of re-linq is that it gives you exactly what you’d have expected in the first place: an AST that resembles the LINQ statement you wrote. Plus some infrastructure to make your transformations (including visitors and a few stock transformations you’re likely going to need) and other stuff (like creating additional queries for eager fetching).

Now finally creating a LINQ provider is as simple as you would think. You don’t know what the hack transparent identifiers are and how they make your live harder? Now you don’t have to. We believe it’s perfectly possible to create a very powerful LINQ provider in a few weeks. If you want to support every conceivable LINQ query, it’s going to be a bit more, depending on how different your target language is from LINQ. But still, there’s a lot in re-linq that helps you achieve even that.

Fabian explains how to use re-linq [here](2009-09-02-how-to-write-a-linq-provider-the-simple-way-again), and Markus Giegl has a nice [sample on CodeProject](https://www.codeproject.com/Articles/42059/re-linq-ishing-the-Pain-Using-re-linq-to-Implement) that shows how to do this. We’ll keep you updated. For the brave, here’s our [latest build](https://www.nuget.org/packages/Remotion.Linq/1.13.23).

This probably matters most for the NHibernate team. They just [released](http://nhforge.org/blogs/nhibernate/archive/2009/07/26/nhibernate-linq-1-0-ga-released.aspx) a LINQ provider that supports basic query scenarios, but they plan to switch to a [new one](http://nhforge.org/blogs/nhibernate/archive/2009/06/11/linq-to-nhibernate-update.aspx) that uses their new HQL AST model. Using re-linq, they will hopefully be able to quickly create a provider that surpasses the old one’s capabilities by far. [Steve Strong](http://blogs.imeta.co.uk/sstrong) is already working on it.

\- Stefan

## Comments 
### Steve Strong - September 4th, 2009 at 15:36
Great to hear the progress being made! I’m running on a version about a week old, so will be upgrading to the latest in the next few days. So far, re-linq is definitely proving valuable with the Linq to NHibernate work – the vast majority of what I’m doing is working out how to map the Linq (or should I say re-linq) expression to HQL – there’s almost no messing about with Linq itself (and the joys of things like transparent identifiers!). I’m making good progress, and will hopefully be able to write a post about the details in the next couple of weeks.

### Stefan Wenig - September 4th, 2009 at 15:51
That’s what we were hoping! I will follow your progress under the September sun in Italy though, and Fabian is OOF too. Mathias might be able to help you over the next two weeks.

### Paul - October 15th, 2009 at 17:18
I receive the following error when the Max() or Min() linq methods are used like the example below shows
var highestBidder = (from b in bidders
select b).Max(b => b.Price);

Do you know how I can fix this?

> Message: Error binding to target method.
> 
> Type: System.ArgumentException
> Source: mscorlib
> ParamName: null
> TargetSite: System.Delegate CreateDelegate(System.Type, System.Object, System.Reflection.MethodInfo, Boolean)
> HelpLink: null
> Stack: at System.Delegate.CreateDelegate(Type type, Object firstArgument, MethodInfo method, Boolean throwOnBindFailure)
> at System.Delegate.CreateDelegate(Type type, Object firstArgument, MethodInfo method)
> at Remotion.Data.Linq.Clauses.StreamedData.StreamedSingleValueInfo.ExecuteQueryModel(QueryModel queryModel, IQueryExecutor executor)
> at Remotion.Data.Linq.QueryModel.Execute(IQueryExecutor executor)
> at Remotion.Data.Linq.QueryProviderBase.Execute[TResult](Expression expression)
> at System.Linq.Queryable.Min[TSource,TResult](IQueryable`1 source, Expression`1 selector)
> at LinqToExcel.Tests.Convention_IntegrationTests.min() in C:WorkingReLinqToExcelsrcLinqToExcel.TestsConvention_IntegrationTests.cs:line 212

### Fabian Schmied - October 15th, 2009 at 07:18
Paul,

this is a bug in re-linq that should be fixed in build 1.13.23; the one that is available for download above. It’s definitely fixed on the trunk, I’ve just tried it out. What build are you using?

BTW, we have a discussion group for developers using re-motion now so that discussions won’t get hidden in the comments of our blogs any longer. I’ve copied your question there: http://groups.google.com/group/re-motion-users/browse_thread/thread/a9ac0c43a677d378

Cheers,
Fabian

### Question - December 5th, 2009 at 10:41
I am a Chinese, my English very bad . I have a question.

there is a table:
```
create table Test(
ID int primary key identity(1,1) not null,
Name nvarchar(50) not null,
Recommend tinyint not null)
```

data:
```
ID Name Recommend
1  aa   3
```
in linq to sql,we can use:
`XXDataContext.Test.Where(o=>(o.Recommend&1)==1).ToList();`
there is nothing problem ,
but in linq to nhibernate:
`session.Query<Test>().Where(o=>(o.Recommend&1)==1).ToList();`
or
`session.Linq<Test>().Where(o=>(o.Recommend&1)==1).ToList();`
there is a exception (not supported).

must we use `session.CreateQuery("from Test o where (o.Recommend&1)=1").List<Test>();` ?

thanks!

### Stefan Wenig - December 6th, 2009 at 20:29
Looks like you’re using bitwise operations. It’s very likely that those are not supported in either NH provider, because they would not be high priority – and the providers are not complete (yet).

re-linq only passing this part of the expression on to the actual provider, so you should talk to the people responsible for LINQ to NH: http://groups.google.com/group/nhusers.

BTW, they’ll want to know whether you’re using the old LINQ provider from nhcontrib or the new one from the trunk (only the new one is based on re-linq). The old one is hardly maintained, but I guess the new one will eventually support it.