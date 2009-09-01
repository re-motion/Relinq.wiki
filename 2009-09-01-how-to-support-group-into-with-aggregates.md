Published on September 1st, 2009 at 8:24
# How to support “group into” with aggregates

As I mentioned [some time ago](2009-07-31-end-of-refactoring-at-least-for-now), I have some ideas about the handling “SQL-compatible calls to `GroupBy`” in re-linq. But what did I mean by “SQL-compatible” calls?

Take a look at the following query:
```
var query = from x in QueryFactory.CreateLinqQuery<Order>()
            where x.OrderNumber > 10
            group x by x.OrderNumber into z
            where z.Count() > 0
            select new { z.Key, Count = z.Count() };
```
For a SQL-generating LINQ provider, this should ideally be translated into something like this:
```
SELECT [x].[OrderNumber], COUNT (*) AS Count  
FROM [Order] [x]  
WHERE [x].[OrderNumber] > 10  
GROUP BY [x].[OrderNumber]  
HAVING COUNT (*) > 0
```
That’s what I meant with “SQL-compatible” calls to `GroupBy`. And that’s what I’d like to simplify within re-linq.

I mean, don’t get me wrong, re-linq implements everything you need for this kind of queries. Here’s what re-linq makes of this query model:
```
from z in {  
    from x in DomainObjectQueryable<Order>  
    where ([x].OrderNumber > 10)  
    select [x]  
    GroupBy([x].OrderNumber, [x])  
}  
where ({  
    from <generated>_1 in [z]  
    select [<generated>_1]  
    Count()}  
    > 0)  
select new {  
    Key = [z].Key,  
    Count = {  
        from <generated>_1 in [z]  
        select [<generated>_1]  
        Count()}  
}
```
(This is the output of `QueryModel.ToString()`, by the way, simplified a little and with line breaks and spacing added.)

As you can see, the `group into` construct leads to a sub-query in the main from clause because that’s what the C# compiler makes of the `group into` clause.

The `Count()` expressions in the `where` predicate and the `select` expression go into sub-queries as well because they are query methods, and re-linq consistently makes sub-queries from query methods in predicates, selectors, and so on.

Now about my plans: it’s fairly easy to detect that this kind of expression tree can be translated into a SQL `GROUP BY` with aggregates and `HAVING` clauses, however it would be cumbersome if every LINQ provider based on re-linq had to re-implement this detection.

So, what I’d like to do in re-linq is the following: First, I would implement a special `GroupIntoFindingQueryModelVisitor` which detects this pattern:

- when a `MainFromClause` contains a `SubQueryExpression` as its `FromExpression,` and this sub-query ends with a `GroupResultOperator`, then replace it with a special `GroupMainFromClause`, remove the `GroupResultOperator` from the inner `QueryModel`, and put the remaining inner query into a new `SubQueryExpression` in the `GroupMainFromClause;`
- then, transform all expressions using a `GroupUsageFindingExpressionTreeVisitor`.

That expression tree visitor would do the following:

- when it finds a `MemberExpression` using `IGrouping.Key` on a `QuerySourceReference` that points to the `MainFromClause` we replaced earlier, replace that `MemberExpression` with a `GroupKeyReferenceExpression` which points back to the new `GroupMainFromClause;`
- when it finds a `SubQueryExpression` that has no body clauses, whose `MainFromClause` points to the `MainFromClause` we replaced earlier, and which ends with a result operator, replace that `SubQueryExpression` with a `GroupAggregateExpression` which points back to the new `GroupMainFromClause` and holds the result operator;
- when it finds any other reference to the `MainFromClause` we replaced earlier, replace it with a reference to the new `GroupMainFromClause`.

(Side note: This does not support aggregates taking a predicate, such as in `Count (item => item.OrderNumber == 12)`, but support for that could be added once required – it’s more a challenge to translate that to SQL than to support it in above visitors...)

Now, the `QueryModel` shown above would look as follows:
```
groupfrom z in {  
    from x in DomainObjectQueryable<Order>   
    where ([x].OrderNumber > 10)  
    select [x]},  
    Element = [x],  
    Key = [x].OrderNumber  
where (groupaggregate ([z], Count()) > 0)  
select new {  
    Key = groupkey ([z]),  
    Count = groupaggregate ([z], Count())   
}
```
And this should be quite simple to transform to SQL or similar query languages. Unfortunately, I also haven’t the time to implement it ATM, so if you happen to implement this in a reusable way (with unit-tests, of course), contact me, and we’ll start a [Remotion-Contrib](https://github.com/re-motion/) project with useful re-linq transformations.

**Update (2009-09-02): Reformatted textual `QueryModel` representations.**
