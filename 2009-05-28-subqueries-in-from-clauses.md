Published on May 28th, 2009 at 7:31 
# Subqueries in \"from\" clauses

The other day, Stefan wrote about whether [re-linq's transformation model was powerful enough](2009-04-29-is-re-linqs-transformation-model-powerful-enough). re-linq is re-motion's generic LINQ provider foundation; its purpose is to make it much easier for people to write their own LINQ providers. I've written a [whitepaper](files/2009-09-22-re-linq-A-General-Purpose-LINQ-Foundation.pdf) about it, and Stefan has posted a short [introduction to re-linq](2009-04-23-introducing-re-linq-a-general-purpose-linq-provider-infrastructure).

In the post about re-linq's transformation model, Stefan discussed an example given by [Frans Bouma](http://weblogs.asp.net/fbouma/):
```
from c in md.Customer.Where(x=>x.Country=="Germany")
join o in md....
select c.Orders;
```
Frans asked whether re-linq's model was powerful enough to represent such a query, and Stefan suggested to represent it as the following:
```
from c in md.Customer
join o in md....
where x.Country=="Germany"
select c.Orders;
```
Now, Steve Strong, on whose [blog](http://blogs.imeta.co.uk/sstrong/archive/2009/04/27/688.aspx) the discussion was started, asked Stefan how to actually perform this transformation. And I'd like to answer that question.

The answer is: You don't.

Or rather: You don't need to.

You don't need to because the query given above is translated by the C# compiler into the following method call chain:
```
md.Customer  
  .Where (x => x.Country == "Germany")  
  .Join (...)  
  .Select (... => c.Orders);
```
And this, my friends, is equivalent to the call chain created for the following query:
```
from c in md.Customer
where c.Country=="Germany"
join o in md....
select c.Orders;
```
So, when re-linq analyzes the call chain, it will automatically represent it as the transformed query.

However, there is a catch: this nice auto-transformation only works when the subquery is in the _**first**_ `from` clause of the query. You see, LINQ represents the first `from` clause much different than any subsequent `from` clauses. Where the first `from` clause is usually simply a `ConstantExpression` with the source `IQueryable<T>` as its value (and with the expressions of the subquery directly chained to it), each additional `from` clause is translated into a method call to `SelectMany,` where a `LambdaExpression` combines the values streaming in with the new values produced by the `from` clause.

Therefore, the following query will not be as easy to transform:
```
from y in md....
from c in md.Customer.Where(x=>x.Country=="Germany")
join o in md....
select c.Orders;
```
The corresponding call chain:
```
md...
  .SelectMany (y => md.Customer.Where (x => x.Country == "Germany"),  
              (c, y) => new {c, y})
  .Join (...)
  .Select (... => ...c.Orders);
```
re-linq will detect this as a `SubSelectFromClause`, and it is up to the actual query generator attached to re-linq to either generate a subquery from that or to flatten it up.

We are currently working on re-architecting parts of re-linq, and as a result, it will be much easier to flatten up the `SubSelectFromClause` before starting to generate the final query in the future.

If you want to, you can check out re-linq as a part of re-motion; it's in the namespace `Remotion.Data.Linq`:

- get it from SVN or browse the sources here:  
    https://github.com/re-motion/relinq; or
- get the binaries here: https://www.nuget.org/packages/Remotion.Linq

Be aware, though, that since we are currently working on re-linq, it is in a state of [rapid](http://en.wiktionary.org/wiki/rabid) change.

Concluding, I have to repeat a sentence from the aforementioned whitepaper:

> Wouldn't it be much more intelligent, then, to implement that parsing logic only once in a generic way, and have all other LINQ providers reuse it?

I think it would.

## Comments 
### Stefan Wenig - May 28th, 2009 at 09:58
Cool. When re-linq is used to convert to a query language that does not support where clauses before join clauses, it can just reverse the order – semantically these arrangements should be equivalent.

So the bottom line is that for complete support of that query style, we’d have to implement this like I suggested, but until we do simple cases (.Where in first from clause) will still work, right?

### Fabian Schmied - May 28th, 2009 at 10:03
Exactly, the simple cases "just work". The more complex ones are also supported by re-linq but have to be hand-flattened at the moment. (Which will be easier in the future.)

### Frans Bouma - May 29th, 2009 at 18:49
There’s a problem: the:
```
md.Customer
.Where (x => x.Country == "Germany")
.Join (…)
.Select (… => c.Orders
query results in:
…
(select * from customers where country=@country)
INNER JOIN ()
…
```
so a derived table, otherwise you have to move the where clause. That’s why I mentioned that it has to be moved. It’s not a big deal if you add 1 derived table, but the less, the better, also because it’s not necessary, as the where works also after the JOIN statement. Moving the where gives an easier to interpret tree.

### Fabian Schmied - May 30th, 2009 at 17:58
Frans, I see what you’re saying, that’s a very good point. re-linq currently does not contain the transformations to detect and optimize this query (i.e. to move the Where clause out of the join). re-linq would "naively" represent the Where clause at the left side of the join.

But the thing is: re-linq doesn’t force you to accept this. You can analyze the QueryModel and move the Where clause to the right side of the join before generating SQL (or whatever). Currently, this is a little awkward, but the refactorings we are performing at the moment will make this much easier in the future.

In your post on Steve’s blog (http://blogs.imeta.co.uk/sstrong/archive/2009/04/27/688.aspx#1326) you suggest to simply create expression nodes such as SelectExpression, JoinExpression, etc. In a way, our clauses (SelectClause, JoinClause, etc.) are exactly that: interlinked nodes in a (transformable) graph that represent the semantics of the method call chain produced by the Queryable methods. We just don’t leave them hanging around in the expression tree (but instead hang them into a QueryModel), and we name them similar to the keywords the C# compiler uses. Apart from that, it’s not so different from your approach, I think.
