Instructions to Setup the and Test the Application.

  1. Git clone the repository and cd into the directory containing the repository.
  2. Since SLIMPHP 4 does not have migrations, I have included a DB script `database.sql` that will create a database named `restapi` with a table `users` and some users to test against.
  3. Open `settings.ini` and set your database configuration. Typically I would store these in a `.env` file, but this is the most secure method I could think of without using an extra package.
  4. Run `composer install` to install dependencies.
  5. Run `composer start` to start a local PHP server using port 8888 so all your REST API tests can be started.
  6. Run `composer test` to run the test cases.
