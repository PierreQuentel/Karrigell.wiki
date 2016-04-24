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
  * [Users management and authentication](UserManagement)
  * [Localisation (translations)](LocaLize)
  * [HTMLTags (generate HTML from Python code)](WriteHtml)
  * [Karrigell templating engine] (KarrigellTemplate)
  * [Running with Apache - CGI mode](CgiMode)
  * [Running with Apache - WSGI mode](WsgiMode)
  * [Built-in web server options](BuiltinServer)
* [HowTos HOWTOs]
  * [Pronounce Karrigell](PronounceKarrigell)
  * [Install the package](InstallIt)
  * [Run the "Hello World" script](RunHelloWorld)
  * [Upload files](UploadFiles)
  * [Manage encoding](ManageEncoding)
  * [Set, read and erase cookies](ManageCookies)
  * [Use an application filter to control access to files/directories](ControlAccess)
  * [Manage "smart urls" with an application filter](SmartUrl)