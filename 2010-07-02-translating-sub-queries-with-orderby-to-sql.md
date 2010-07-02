Published on July 2nd, 2010 at 19:31
# Translating sub-queries with OrderBy to SQL

Recently, [Andreas](http://www.ohloh.net/accounts/obi111) and I have been working hard on a new SQL backend for re-linq. We’re creating a set of visitors and transformers that translate the `QueryModel`s provided by the re-linq frontend for any given LINQ query into a SQL statement. This post is about one particular issue we’ve recently solved: `OrderBy` in sub-queries.

Consider a user writing the following LINQ query:
```
from o in Orders
from product in  
  o.OrderItems.OrderByDescending (oi => oi.Quantity).Select (oi => oi.Product)
select new { Order = o, Product = product }
```
This effectively returns a flattened list of Order/Product combinations, where products are sorted descending by quantity per Order. The second `from` clause contains a sub-query; it could also be written like this:
```
from o in Orders
from product in (from oi in o.OrderItems
                 orderby oi.Quantity descending
                 select oi.Product)
select new { Order = o, Product = product }
```
A feature that we’ve recently implemented in the backend is automatic `OrderBy` extraction. You see, a straight-forward SQL translation of the queries above might be the following:
```
SELECT [t0].*, [q1].[value]
FROM [Order] [t0]
CROSS APPLY (
  SELECT [t2].[Product]  
  FROM [OrderItem] [t2]
  WHERE [t2].[OrderID] = [t0].[ID]
  ORDER BY [t2].[Quantity] DESC) [q1]
```
However, SQL Server (starting from 2005) will not accept this query and give an exception: _The ORDER BY clause is invalid in views, inline functions, derived tables, subqueries, and common table expressions, unless TOP or FOR XML is also specified_.

The source of this error is an impedance mismatch between LINQ and SQL queries. In LINQ, the order of items returned by a subquery will be retained when they are combined with the items from the outer query; in the query above, the Order/Product tuples are sorted by quantity within each Order. In SQL, the order of items returned by a subquery _[is not guaranteed](http://msdn.microsoft.com/en-us/library/ms188385.aspx)_ to have any effect on the surrounding query. That’s why it is forbidden to include an _ORDER BY_ clause in the sub-query unless you have a sub-query where it actually makes a difference. Oh, you can force the database to accept your ORDER BY clause by [including a TOP 100 Percent clause](http://stackoverflow.com/questions/985921/sql-error-with-order-by-in-subquery/985953#985953), and it will most likely achieve the result you want – unless an optimization kicks in that causes reordering of the sub-query result set. The point is that SQL [does not guarantee](http://stackoverflow.com/questions/985921/sql-error-with-order-by-in-subquery/2437298#2437298) any ordering of items coming from a sub-query.

So, what could we do? Of course, we could have thrown an exception (“Cannot translate sub-queries with OrderBy clauses to SQL because SQL does not allow sub-query results to be ordered.”) – after all, the user could rewrite the query. However, we didn’t really want to place the burden of rewriting on the user, especially since there were some situations where our SQL backend would itself move parts of the query to sub-queries – and the exception wouldn’t be very helpful in those cases at all.

So, we decided to find a better way: we implemented an automatic transformation that moves the `OrderBy` clauses from sub-queries to the outer query in the SQL backend.

Here is what the backend transforms queries such as the ones above to:
```
from o in Orders
from product in (  
  from oi in o.OrderItems
  select new KeyValuePair<string, int> (oi.Product, oi.Quantity))
orderby product.Value descending
select new { Order = o, Product = product.Key }
```
We remove the `OrderBy` clause from the sub-query and replace the inner projection with a tuple containing both the original projection and the `OrderBy` expressions. Then we perform the ordering in the outer query and replace all usages of the range variable (`products`) with a member access to the original projection (`products.Key`).

Here’s the corresponding SQL:
```
SELECT [t0].*, [q1].[Key]
FROM [Order] [t0]
CROSS JOIN (
  SELECT [t2].[Product] AS [Key], [t2].[Quantity] AS [Value]
  FROM [OrderItem] [t2]
  WHERE [t2].[OrderID] = [t0].[ID]) [q1]
ORDER BY [q1].[Value] DESC
```
With that solution, the backend is able to support arbitrary `OrderBy` clauses in sub-queries, be they added by the user or because re-linq decided to move part of a statement to a sub-query. Another impedance mismatch solved – but certainly not the only one.

\- Fabian

## Comments 
### Stefan Wenig - July 5th, 2010 at 8:36
Cool! Is the transformed LINQ query (the one with KeyValuePair) an actual intermediate result that is then used to generate SQL from? If so, when do you apply that transformation?

### Fabian Schmied - July 5th, 2010 at 11:21
No, the LINQ query above is only a logical representation of what we do. We actually perform this transformation right as we’re transforming the QueryModel into a SqlStatement object, whenever we encounter a user-written sub-statement or have to move part of the query into a sub-statement ourselves.

Because of the latter, we can’t really perform that modification up-front. Besides, it also has better performance that way because we can avoid one full traversal of the QueryModel.
