##### What are plugins?
Plugins are simply extensions of the search feature. Instead of searching only for apps, the user can search for just about anytihng. Just needs a plugin for it. It could be search results from online services, or from local media files, or anything else. As the plugin returns some html code, powerfull web languages(javascript,etc..) can be used to create interaction with the user. 
##### How does a plugin work?
The search plugin is activated when the user types `#<plugin-name> <query>` and presses enter. Then the plugin's `Search()` function is called, this function should return some html code.

##### What's in a plugin?
Plugins are stored in `~/.duck-plugins` (`~` stands for the home directory), each plugin is in a folder which should have the name that you chose for your plugin (`<plugin-name>` in the example above). In that folder, only one file is needed: `plugin.py` is the script that contains the functions that will be called by Duck Launcher, but that folder can contain template html files, and static files, or anything the plugin needs.

###### plugin.py
    
    def Search(query, color=None, font=None):         
             #'query' is search query _= string__kjj_
             #'color' is the launcher's main color _= (r,g,b)_   
             #'font' id the font used by the launcher _= string_

             ###Do whatever you like 
             #######################
             ###like templating, etc..
             return "<html><h1>You searched for: {}</h1></html>".format(query)

    #JS function events
    def onFormSubmit(elements):
            for e in elements:
                    if e.has_key("name") and e["name"]=="username":
	                print e["value"]
    def onDataSent(object, value):
            print "object: "+object +" value: "+value

##### In details:
 * **Search(query,color=None,font=None)**        
       This function is very simple, it just returns the html code that will be displayed on the launcher.
 * **onFormSubmit(elements)**      
       This is a function that can be called by Javascript inside the html, it's called with:`Duck.submitForm()`. 
       The `elements` value is a list of elements objects(they are dicts). which give the element's `id`,`name`,`value`,etc...
       It enables to call a python function, via javascript, when an html form is submitted. 
 * **onDataSent(object, value)**        
       It's also a function that can be used by javascript like so: `Duck.sendData(object, value)`. This function is very flexible, the idea is that the `object` is what defines that data (an id), and the `value` is..well..the value. 

##### Debugging
The only way to debug a plugin is to run Duck Launcher from the terminal and check if there are any errors.
##### Publishing
Currently there is no way to install or publish plugins other than manually, but possibly the next release of Duck Launcher will have some kind of 'plugin market'.