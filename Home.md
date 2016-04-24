Karrigell is a Pythonic web framework. The first version was published in 2002, many versions have been released, based on Python version 2. It is now switching to version 3. While the same choices remain, the Python3 version is not backwards-compatible with the previous ones.

The scripts in Karrigell use the usual Python syntax, with additional built-in names to manage web programming : there are names for cookie management, redirection, session handling, etc. 

The package also includes 

- the HTMLTags module, with a name for all valid HTML tags, so that HTML code can be built with Python code instead of string with raw HTML code
- a simple templating system with no programatic controls (logic and loops etc to be handled in the calling Python script) 

###Documentation

* [Getting Started](GettingStarted)
* [Tutorial](Tutorial)
* Reference
  * [Scripts namespace](ScriptsNamespace)
  * [Application settings](ApplicationSettings)
  * [Passing parameters to a script](PassingParameters)
  * [Importing a module](ImportModule)
  * [Session management](SessionManagement)
  * [UserManagement Users management and authentication]
  * [LocaLize Localisation (translations)]
  * [WriteHtml HTMLTags] (generate HTML from Python code)
  * [KarrigellTemplate Karrigell templating engine]  
  * [CgiMode Running with Apache - CGI mode]
  * [WsgiMode Running with Apache - WSGI mode]
  * [BuiltinServer Built-in web server options]
* [HowTos HOWTOs]
  * [PronounceKarrigell Pronounce Karrigell]
  * [InstallIt Install the package]
  * [RunHelloWorld Run the "Hello World" script]
  * [UploadFiles Upload files]
  * [ManageEncoding Manage encoding]
  * [ManageCookies Set, read and erase cookies]
  * [ControlAccess Use an application filter to control access to files/directories]
  * [SmartUrl Manage "smart urls" with an application filter]