## Are you looking to create a Thread Safe JSP?

https://stackoverflow.com/questions/3572712/how-can-i-create-thread-safe-jsp-page/3572819#3572819

Variables available to the JSP are request-scoped. So they are thread-safe. Do not create variables in the JSP.
But if you do make them request scoped as follows:

```xml
<c:set var="amount" value="120" scope="request" />
```