It is very likely that across different versions of OpenEventSourcing.EntityFrameworkCore that the database schema will change to accommodate new and changing features.

We do not provide any support for creating your database or migrating your data from one version to another. You are expected to manage the database creation, schema changes, and data migration in any way your project sees fit.

Using EntityFrameworkCore migrations is one possible approach to this. If you do wish to use migrations, then see the Microsoft documentation on [EntityFrameworkCore migrations](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/index).