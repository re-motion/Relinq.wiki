Published on December 23rd, 2010 at 15:27
# Support for SelectMany without result selector

While this has been missing from the start, [different](http://groups.google.com/group/re-motion-users/browse_thread/thread/e66840e08be8e7a6?hl=en) [people](http://groups.google.com/group/nhusers/browse_thread/thread/64f09ca6066647e2/b333694782591cd6?) reported it at about the same time a few weeks ago: [support for the SelectMany overload without a result selector](https://re-motion.atlassian.net/browse/RM-3551).

What does that mean?

Consider the following C# LINQ query:
```
from c in Cooks
from k in Kitchens
select c.Name + " at " + k.Name
```
This is equivalent to this query, which makes the query operators being used explicit:
```
Cooks.SelectMany (c => Kitchens, (c, k) => c.Name + " at " + k.Name)
```
`SelectMany` is a query operator that combines each item from an input sequence with each item from a _second_ input sequence. The latter is calculated by means of a _collection selector –_ the first argument to the `SelectMany` method in the example above. The collection selector returns the `Kitchens` sequence for each _call_; but it could potentially return a separate sequence for each `c`.

So, the purpose of `SelectMany` is to _combine_ items from the sequences. But _how_ does it combine them? This is where the second argument comes into play: the _result selector_. In the example, it builds a combined string from the cook’s and kitchen’s names.

Okay, now this is LINQ 101, where is the point?

There are cases where you don’t really want to combine the items of two sequences; you just want to “flatten” a nested sequence. Here’s an example:
```
var allAssistants = Cooks.SelectMany (c => c.Assistants);
```
This code simply takes all assistants of all cooks and returns them as a flattened sequence.

While the `SelectMany` overload is convenient, it will never be used when you write a LINQ query using the C# syntactic sugar form (`from … select …`). That’s why re-linq hasn’t included any default support for it – until now. Starting with [build 1.13.88](https://www.nuget.org/packages/Remotion.Linq) (released today), re-linq can now parse this query out of the box.

About the technical details: when encountering a query using the simpler overload, such as the one above, re-linq just pretends there is a trivial result selector:
```
var allAssistants = Cooks.SelectMany (c => c.Assistants, (c, a) => a);
```
That way, the parsing code didn’t need to be changed at all. The `QueryModel` also doesn’t care about which overload you used – it will always represent `SelectMany` as an `AdditionalFromClause`. This means that LINQ providers using re-linq _don’t have to change anything_ to make this work.

Which is certainly a good thing.

\- Fabian