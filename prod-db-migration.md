Mark-Sage's-MacBook-Pro:OdeToFood marksage$ pwd
/Users/marksage/idaho-guy/OdeToFood
### Publish
```
Mark-Sage's-MacBook-Pro:OdeToFood marksage$ dotnet publish -o ./tmp/odetofood

Mark-Sage's-MacBook-Pro:odetofood marksage$ pwd
/Users/marksage/idaho-guy/OdeToFood/tmp/odetofood
Mark-Sage's-MacBook-Pro:odetofood marksage$ ls -al 
total 9328
drwxr-xr-x  40 marksage  staff     1280 Feb 24 11:18 .
drwxr-xr-x   3 marksage  staff       96 Feb 24 11:18 ..
-rwxr--r--   1 marksage  staff    14920 Nov 15 08:38 Microsoft.Bcl.AsyncInterfaces.dll
-rwxr--r--   1 marksage  staff    14440 Nov 15 08:38 Microsoft.Bcl.HashCode.dll
-rwxr--r--   1 marksage  staff    20864 Jan 18 04:44 Microsoft.EntityFrameworkCore.Abstractions.dll
-rwxr--r--   1 marksage  staff   857984 Jan 18 04:44 Microsoft.EntityFrameworkCore.Relational.dll
-rwxr--r--   1 marksage  staff  1554304 Jan 18 04:44 Microsoft.EntityFrameworkCore.dll
-rwxr--r--   1 marksage  staff    26496 Jan 18 03:30 Microsoft.Extensions.Caching.Abstractions.dll
-rwxr--r--   1 marksage  staff    32640 Jan 18 03:30 Microsoft.Extensions.Caching.Memory.dll
-rwxr--r--   1 marksage  staff    21376 Jan 18 03:31 Microsoft.Extensions.Configuration.Abstractions.dll
-rwxr--r--   1 marksage  staff    25472 Jan 18 03:31 Microsoft.Extensions.Configuration.Binder.dll
-rwxr--r--   1 marksage  staff    27512 Jan 18 03:31 Microsoft.Extensions.Configuration.dll
-rwxr--r--   1 marksage  staff    37760 Jan 18 03:31 Microsoft.Extensions.DependencyInjection.Abstractions.dll
-rwxr--r--   1 marksage  staff    72576 Jan 18 03:31 Microsoft.Extensions.DependencyInjection.dll
-rwxr--r--   1 marksage  staff    48512 Jan 18 03:32 Microsoft.Extensions.Logging.Abstractions.dll
-rwxr--r--   1 marksage  staff    34176 Jan 18 03:32 Microsoft.Extensions.Logging.dll
-rwxr--r--   1 marksage  staff    50552 Jan 18 03:31 Microsoft.Extensions.Options.dll
-rwxr--r--   1 marksage  staff    38784 Jan 18 03:31 Microsoft.Extensions.Primitives.dll
-rwxr--r--   1 marksage  staff   483840 Nov  5 12:58 MySqlConnector.dll
-rwxr--r--   1 marksage  staff   656384 Mar 24  2018 Newtonsoft.Json.dll
-rwxr-xr-x   1 marksage  staff    80868 Feb 24 11:18 OdeToFood
-rw-r--r--   1 marksage  staff      412 Feb 24 11:18 OdeToFood.Core.deps.json
-rw-r--r--   1 marksage  staff     5120 Feb 24 11:18 OdeToFood.Core.dll
-rw-r--r--   1 marksage  staff      964 Feb 24 11:18 OdeToFood.Core.pdb
-rw-r--r--   1 marksage  staff    17857 Feb 24 11:18 OdeToFood.Data.deps.json
-rw-r--r--   1 marksage  staff    15360 Feb 24 11:18 OdeToFood.Data.dll
-rw-r--r--   1 marksage  staff     3464 Feb 24 11:18 OdeToFood.Data.pdb
-rw-r--r--   1 marksage  staff      146 Feb 24 11:18 OdeToFood.Data.runtimeconfig.json
-rw-r--r--   1 marksage  staff   114176 Feb 24 11:18 OdeToFood.Views.dll
-rw-r--r--   1 marksage  staff    12440 Feb 24 11:18 OdeToFood.Views.pdb
-rw-r--r--   1 marksage  staff   119158 Feb 24 11:18 OdeToFood.deps.json
-rw-r--r--   1 marksage  staff    24064 Feb 24 11:18 OdeToFood.dll
-rw-r--r--   1 marksage  staff     5976 Feb 24 11:18 OdeToFood.pdb
-rw-r--r--   1 marksage  staff      213 Feb 24 11:18 OdeToFood.runtimeconfig.json
-rwxr--r--   1 marksage  staff   258048 Jan 29 12:02 Pomelo.EntityFrameworkCore.MySql.dll
-rwxr--r--   1 marksage  staff     8704 Nov 20 11:56 Pomelo.JsonObject.dll
-rw-r--r--   1 marksage  staff      159 Feb 20 10:42 appsettings.Development.json
-rw-r--r--   1 marksage  staff      333 Feb 21 11:22 appsettings.json
-rw-r--r--   1 marksage  staff      485 Feb 24 11:18 web.config
drwxr-xr-x   5 marksage  staff      160 Feb 24 11:18 wwwroot
Mark-Sage's-MacBook-Pro:odetofood marksage$ 
```

### Publish with runtime
```
dotnet publish -o ./tmp/odetofood --self-contained -r [win-x64](https://docs.microsoft.com/en-us/dotnet/core/rid-catalog)
```

### web.config file is created as part of publish and webServer command is dependent on runtime specified
```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <location path="." inheritInChildApplications="false">
    <system.webServer>
      <handlers>
        <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
      </handlers>
      <aspNetCore processPath="dotnet" arguments=".\OdeToFood.dll" stdoutLogEnabled="false" stdoutLogFile=".\logs\stdout" hostingModel="inprocess" />
    </system.webServer>
  </location>
</configuration>
```

### Generate script for migration
```
Mark-Sage's-MacBook-Pro:OdeToFood marksage$ dotnet ef migrations script -s ./OdeToFood/OdeToFood.csproj 
Build started...
Build succeeded.
The EF Core tools version '3.1.1' is older than that of the runtime '3.1.2'. Update the tools for the latest features and bug fixes.
CREATE TABLE IF NOT EXISTS `__EFMigrationsHistory` (
    `MigrationId` varchar(95) NOT NULL,
    `ProductVersion` varchar(32) NOT NULL,
    CONSTRAINT `PK___EFMigrationsHistory` PRIMARY KEY (`MigrationId`)
);

CREATE TABLE `Restaurants` (
    `Id` int NOT NULL AUTO_INCREMENT,
    `Name` varchar(80) CHARACTER SET utf8mb4 NOT NULL,
    `Location` varchar(255) CHARACTER SET utf8mb4 NOT NULL,
    `Cusine` int NOT NULL,
    CONSTRAINT `PK_Restaurants` PRIMARY KEY (`Id`)
);

INSERT INTO `__EFMigrationsHistory` (`MigrationId`, `ProductVersion`)
VALUES ('20200221174518_initialcreate', '3.1.2');
```

