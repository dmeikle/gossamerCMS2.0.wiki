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

