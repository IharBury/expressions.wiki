# Including lamdba expressions into each other

## Problem

When writing regular methods and delegates via .NET it's easy to (re)use them from each other. Expressions however are not so easy. Lambda syntax doesn't allow you using one expression inside another one out of the box. If you use Compile method inside an expression to get a delegate that you may then call, such an expression will not be supported by most LINQ providers.

## Solution

Mindbox.Expressions library allows you to include lambda expressions into each other and transform the result into a plain expression translatable to LINQ-to-SQL, Entity Framework or whatever you need.

### First Step

Use Evaluate method to include expressions into each other:

```c#
Expression<Func<int, int>> squareExpression = x => x * x;
Expression<Func<int, int, int>> squareSumExpression = (x, y) => 
    squareExpression.Evaluate(x) + squareExpression.Evaluate(y);
```

Alternatively you can use `Compile()` method instead:
```c#
Expression<Func<int, int, int>> squareSumExpression = (x, y) =>
    squareExpression.Compile()(x) + squareExpression.Compile()(y);
```

Or even:
```c#
Expression<Func<int, int, int>> squareSumExpression = (x, y) => 
    squareExpression.Compile().Invoke(x) + 
    squareExpression.Compile().Invoke(y);
```
