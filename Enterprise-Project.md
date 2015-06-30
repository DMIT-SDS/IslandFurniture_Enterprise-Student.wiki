### This Enterprise Project consists of 

* Web application - Contains all the web pages and servlets for Admin Management Console and E-Commerce Console
* Enterprise java application - Contains all the back-end method interfaces and entities

_Note: The web application runs best in **Google Chrome** browser_

1. Locate the `beans.xml` file under `relative-path\IS3102_Project\lib` folder and place it inside `relative-path\NetBeans 8.0.2\enterprise\modules\ext\jersey2\ext\guava-14.0.1.jar\META-INF`folder
2. In NetBeans, expand the web application project, right-click to navigate `Libraries -> Add Library -> Jersey 2.5.1 (JAX-RS RI)` and add the library into the project

_~You will need to use WinRar program to access the `guava-14.0.1.jar` file in order to put the `beans.xml` file in the META-INF folder._

### Running the application:

1. To start running the project, start the `GlassFish Server`
2. Once the web server has started, right-click on the EAR project (triangle icon) and deploy it
3. Go to the WAR project, under `Web Pages`, right-click and run `A1/staffLogin.jsp` and `B/selectCountry.jsp` files to start the admin console and e-commerce console respectively
4. Login credentials are as follows:
    * Admin Management Console - `E-mail Address`:`admin@if.com` and `Password`:`admin`
    * E-Commerce Console - `E-mail Address`:`superman@hotmail.com` and `Password`:`12345678`
