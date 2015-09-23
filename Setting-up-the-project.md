**Setting up of the Island Furniture Enterprise Resource Planning (ERP) System**

1. First you need to have the following:
    * `NetBeans IDE` with `GlassFish 4.1` installed on your machine, if not you can get it [here](https://netbeans.org/downloads/index.html).
    * `MySQL Server` and `MySQL Workbench` installed on your machine with `JDBC Driver for MySQL (Connector/J)`, if not you can get the `MySQL Installer` [here](https://dev.mysql.com/downloads/windows/installer/).
    * The application runs best in `Google Chrome` so if you don't have it, get it [here](https://www.google.com/chrome/browser/desktop/).

2. Afer you have installed the necessary software, you will need to copy the `MySQL Connector/J` jar file that looks like this `mysql-connector-java-5.1.34-bin` into GlassFish library `~installation directory~/glassfish-4.1\glassfish\domains\domain1\lib`

3. Open up `NetBeans IDE` then right-click to start `Glassfish 4.1 server`, then right-click again to `View Domain Admin Console` then follow the instructions [here](http://dev.mysql.com/doc/connector-j/en/connector-j-usagenotes-glassfish-config.html) to create a new `Connection Pool` and `JDBC Resource` for NetBeans to connect to MySQL database. ***In the creation of the connection pool, input Database Name: islandfurniture-it07***

Once everything is done, proceed to [Database Creation](https://github.com/DMIT-SDS/IslandFurniture_Enterprise-Student/wiki/Database-Creation)
