![qfMerde](https://user-images.githubusercontent.com/11962703/75649295-ca810100-5ca6-11ea-8dfb-20f73b67cd67.png)

This command rebuilds all queries in your solution. That is to say it behaves as if you opened each .sql file and saved it. Parameters are discovered (but should all be declared already), the query is test run for schema discovery and the .gen.cs file is regenerated.

If any query no longer runs, the error and stack trace will be appended to the bottom of its .gen.cs. This will break the build. If a query runs, but its result schema has changed, you will likely get build errors in your code.