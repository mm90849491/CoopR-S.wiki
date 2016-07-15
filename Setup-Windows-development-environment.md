Essential Tools:

1. Rails
2. Ruby
3. Bundler
4. PostgreSQL
5. Node.js

Optional Tools:

1. Git
2. Heroku Toolbelt
3. GitHub Desktop

Procedure(order is important):

1. download following installers: [RailsInstaller(with Ruby version 2.2)](http://railsinstaller.org/en), [Node.js](https://nodejs.org/en/download/), [PostgreSQL](https://www.postgresql.org/download/windows/), [Git for Windows](https://git-scm.com/download/win), [Heroku Toolbelt](https://toolbelt.heroku.com/windows), [GitHub Desktop](https://desktop.github.com/)
2. install RailsInstaller, uncheck Git since it is not a full Git integration
3. install Heroku Toolbelt, uncheck Git since it is not a full Git integration
4. install PostgreSQL
5. install Git for Windows, better to set the path to RailsInstaller/Git
6. install Node.js
7. check your Windows environment variable has correct path(My Computer(right click)-> Advance Setting -> Environment Variables -> System EV -> Path) including: C:\RailsInstaller\Ruby2.2.0\bin; C:\Program Files (x86)\Heroku\bin;C:\RailsInstaller(if you changed the path to RailsInstaller/Git)\Git\cmd , make sure you do not have multiple Git pathes
8. open cmd.exe make sure you don't see any error message for following

`>rails`(just a test)

`>gem install rails`(not really necessary)

`>gem install bundler`

9. make sure C:\RailsInstaller\Ruby2.2.0\bin\bundler.bat has the right path on the line starting with @, should look like @"C:\RailsInstaller\Ruby2.2.0\bin\ruby.exe"
10. optional: `git config credential.helper store`
11. setup PSQL server by "pgAdmin III", roles(users), and database (order is important)
12. install GitHub Desktop