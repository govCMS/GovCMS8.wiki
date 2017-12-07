For situations where you just want to get a dev version of govCMS8 up and running quickly.

**Check your PHP settings:**
* A higher memory limit, for example 1024MB, may be required for PHP command line interface (CLI) to create the project successfully: ```php -i | grep "memory_limit"```
* Please be sure the web server and composer use the same PHP version to avoid issues when installing the website:  ```php -v```

**Ensure your local environment has the following:**
* MySQL listening on `localhost`
* MySQL username and password _both_ set to `root`
* Site is configured to `govcms8.local`
* If you have a DB called `govcms8` **IT WILL BE DROPPED**

**If you have confirmed the above you can simply run:**

    composer install && ./bin/phing site:install

and then, just visit <http://govcms8.local/>.