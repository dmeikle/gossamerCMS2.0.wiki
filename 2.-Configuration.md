# Configuration
The majority of the Gossamer CMS framework is configuration based behaviors. This means the code is the 'what to do' and the configuration files are the 'when to do it'. It is designed with the concept that behaviors should not be programmed into the software itself.
The framework configuration files are located in the /app/config folder. The first file is to look at is the config.yml file. By default it is designed like this:
```

#used to determine whether we are using a DB server
#or an HTML/JSON/API server
#choices:
#  database
#  standard
server_context: standard



logger:
    #class: Monolog\Logger
    class: Gossamer\Neith\Logging\MonologLogger
    handler:
        #use this one to make a log that never rotates
        #class: Monolog\Handler\StreamHandler

        #use this one to rotate the logs every day
        class: Monolog\Handler\RotatingFileHandler
        #use this for RotatingFileHandler only. Comment out if using standard StreamHandler
        maxfiles: 14

        logfile: monolog.log
        loglevel: 200
#        100 => 'DEBUG',
#        200 => 'INFO',
#        250 => 'NOTICE',
#        300 => 'WARNING',
#        400 => 'ERROR',
#        500 => 'CRITICAL',
#        550 => 'ALERT',
#        600 => 'EMERGENCY'


#used for salting anything that uses simple encryption, not really
#intended for security - eg: caching filenames based on uri
system:
    salt:
      this!zm3y3$@ltY0u$h01dCh@ng3It
    cache:
        directory: sessions
routing_slugs:
    - siteadmin

cookies:
    secure: true
    salt: th!zi&@n0therL0n&saltv!s?Y0u$h01dCh@ng3It
    name: nameofcookiehere

DEBUG_MODE: true

#this is for HTML templates located in src/themes/<name of theme>
theme:
    default: gossamer
    public: gossamer
    admin: name-of-theme-here

upload_directory:
    root: uploads

shoppingcart:
    slug: products

locale: en_US

security:
    variables:
        secure: true
        paranoid: true
```
## Logger
This is the logging object to be used throughout the system. By default it comes with a Monolog based logging class but a custom logger can also be created by extending Monolog\Logger and implementing Gossamer\Neith\Logging\LoggingInterface.
Once this is created, it can be used to replace the [logger][class] which by default is 'Gossamer\Neith\Logging\MonologLogger'
eg:
create the class:
namespace MyNamepace;


use Monolog\Logger;

class MyLogger extends Logger implements LoggingInterface
{
    /**
     * @param string $message
     * @param array $context
     * @return mixed
     */
    public function addDebug($message, array $context = array()) {
        // TODO: Implement addDebug() method.
    }

    /**
     * @param string $message
     * @param array $context
     * @return mixed
     */
    public function addInfo($message, array $context = array()) {
        // TODO: Implement addInfo() method.
    }

    /**
     * @param string $message
     * @param array $context
     * @return mixed
     */
    public function addNotice($message, array $context = array()) {
        // TODO: Implement addNotice() method.
    }

    /**
     * @param string $message
     * @param array $context
     * @return mixed
     */
    public function addWarning($message, array $context = array()) {
        // TODO: Implement addWarning() method.
    }

    /**
     * @param string $message
     * @param array $context
     * @return mixed
     */
    public function addError($message, array $context = array()) {
        // TODO: Implement addError() method.
    }

    /**
     * @param string $message
     * @param array $context
     * @return mixed
     */
    public function addCritical($message, array $context = array()) {
        // TODO: Implement addCritical() method.
    }

    /**
     * @param string $message
     * @param array $context
     * @return mixed
     */
    public function addAlert($message, array $context = array()) {
        // TODO: Implement addAlert() method.
    }

    /**
     * @param string $message
     * @param array $context
     * @return mixed
     */
    public function addEmergency($message, array $context = array()) {
        // TODO: Implement addEmergency() method.
    }

}
change the config file:
```
logger:
    #class: Monolog\Logger
    class: MyNamespace\MyLogger
```
## Salts
PLEASE CHANGE YOUR SALTS! I can't believe how many projects I've worked on in the past where a production site has 'ThisIsYourSaltPleaseChangeIt' as the salt that came with a default download of a given framework.

## Routing Slugs
Routing slugs are uri segments to be ignored by the routing methods.
The following URI:
```
/members/0/20 will map to the members component
```
the URI:
/siteadministration/members/0/20 will also map to the members component in the site administration area. 
By adding:
```
- siteadministration
```
to the routing slugs configuration the routing methods will ignore this and look for the next URI segment to determine which component should be mapped to.

## Cookies
NAME YOUR COOKIES! You can create a custom cookie name that is unique and identifiable to your website here. Do not create cookie names in your code - that's just poor coding standards and this is not a homework assignment.

## Debug Mode
Debug mode is used for overriding specific values in the system and can be used to turn on debug logging.
Debug mode is a simple true/false setting.

## Theme
Themes are for standard HTML output (basic web server) and are not necessary for mobile/JSON servers. 
By default the 'gossamer' them is used but should be changed after installation if HTML templates will be used.
The 'public' setting is the name of the uploaded templates directory to be used for all public and client facing web pages (including logged in member areas).
The 'admin' setting is the name of the uploaded templates directory to be used for all site administration web pages.

```
theme:
    default: gossamer
    public: gossamer
    admin: name-of-theme-here
```
New theme keys can be added as required.
eg:
```
theme:
    default: gossamer
    public: gossamer
    admin: name-of-theme-here
    # portal could be a logged in 'members only' section of the website
    portal: name-of-alternate-theme-here
```
## Upload Directory
This is where you can specify the name of a directory for uploading files that will NOT be public facing. It will look for these directories inside of the site root (eg: /var/www/mywebsite/name-of-upload-directory) and NOT inside the /web directory
```
upload_directory:
    root: upload-directory-name-here
```

## Shopping Cart
Some versions of Gossamer CMS have been released with a built in shopping cart for demonstration. For SEO purposes you can rename the first URI segment that will map to the shoppingcart directory inside of the /src directory. By default, the routing would expect the URI segment 'shoppingcart' to map to the shoppingcart directory. This override would allow for a custom URI to be used.
eg:
```
shoppingcart:
    slug: super-widgets
```
This would allow the custom URI of /super-widgets/red-widget-123 to map to the shopping cart directory, making it easier for search engines to crawl and recognize your website as a place to find an array of products that are 'super widgets'.

## Locate
This is a default locale setting for multi-locale responses. If the system cannot recognize the user's default locale it will revert to the locale specified here for finding its language specific strings
locale: en_US

security:
    variables:
        secure: true
        paranoid: true

