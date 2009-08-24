Published on August 24th, 2009 at 10:54
# Parsing properties as if they were query methods

Last week, [Steve Strong](http://blogs.imeta.co.uk/sstrong/archive/2009/06/11/708.aspx) mailed me about something that’s currently not pre-implemented in re-linq. Consider the following LINQ statements:
```
from o in ... select new { o.ID, Count = o.OrderItems.Count() };
from o in ... select new { o.ID, o.OrderItems.Count };
```
Semantically, these two queries should do the same thing: for each order, select the order’s ID together with the number of order items associated with it. No big problem, is it?

It isn’t. But there is a little inconsistency in how re-linq handles those queries. In the first statement, we use `Enumerable.Count()`. This is a _query method_ detected by re-linq, and – because it’s a query method – represented as a sub-query in the select clause’s selector.

In the second statement, however, we use the `IList<OrderItem>.Count` (or some similar) property, which is not a query method. And therefore, re-linq just represents it as an ordinary `MemberExpression`. Similar to how it would represent `o.Customer.FirstName`.

That’s not really a problem, since you can easily check that this `MemberExpression` represents a `special` property (as Steve called it in his mail) and handle it accordingly. But he wondered, and rightly so, whether this shouldn’t be handled by re-linq itself. Should it?

Now, from re-linq’s perspective, we have three possibilities:

1. Have re-linq detect that it is a _special_ property access, which is actually a `query property`, and parse it into a `CountResultOperator`. This would lead to the same re-linq `QueryModel` generated for calls to the `Count()` query method.
2. Ignore it and have the user manually parse it. After all, it’s no query method, so what? This would require the concrete LINQ provider to handle `Count` properties differently than `Count()` method calls.
3. Preprocess the expression tree to convert all `Count` property accesses into `Count()` method calls. Then parse the converted tree.

Currently, we’ve implemented number 2. In my opinion, variant 1 is the “correct” one – after all, `Count` is semantically the same as `Count()`, so re-linq should really represent them the same way.

However, why not just do it the simple way and follow option 3? This would have the same effect as option 1, while having minimal impact on re-linq’s code base. In fact, the current (restricted) LINQ provider provided for NHibernate does it that way, if I’m not mistaken. And in fact 2, you could even implement this _right now_ by hand, by overriding `QueryProviderBase’s` `GenerateQueryModel` method.

It has, however, also at least two caveats. First, it requires an additional processing step of the LINQ expression tree, which is bad for performance. Second, it’s very specific to the `Count` property, for which there happens to be a corresponding query method. It can’t be easily reused for other kinds of properties.

Therefore, I’ll go for solution number 1 and implement support for property parsing on the top level, hopefully some time soon. I’ll borrow from solution number 3, though. You see, re-linq’s parsing syntax is now very specific to query _methods_, supporting query _properties_ might require quite a few changes if attempted in a naive way. However, isn’t any property (read) access actually a method call? And no, I don’t mean that `Count` can be mapped to `Count()`, but that it’s actually a call to `get_Count()`!

So, all I need to do is adjust our structural parsing process to recognize `MemberExpression`s whose getter methods have a parser registered, and then parse them as if they were calls to the getter methods. Which they are.

I think, this should work well, and it won’t take long to implement it. Now I just have to try to schedule the task for this week or the next one…
