##### What are plugins?
A plugin is simply an extension of the search feature. Instead of searching only for apps, the user can search for just about anytihng. He/She just needs a plugin for it. It could be search results from online services, or from local media files, or anything else. It does not limit itself in search results, though. As the plugin returns some html code, it can use the powerfull web languages(javascript,etc..) to create interaction with the user. 
##### How does a plugin work?
The search plugin will be queried when the user types `#<plugin-name> <query>` and presses enter. Then the plugin's `Search()` function is called, this function should return some html code. The plugin is in python 2.

##### What's in a plugin?
Plugins are stored in `~/.duck-plugins` (`~` stands for the home directory), each plugin is in a folder which should have the name that you chose for your plugin (`<plugin-name>` in the example above). In that folder, only one file is needed: `plugin.py` is the script that contains the functions that will be called by Duck Launcher, but that folder can contain template html files, and static files.

###### plugin.py
    
    def Search(query, color=None, font=None):         
             #'query' is search query    
             #'color' is the launcher's main color     
             #'font' id the font used by the launcher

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
       It enables to call a python function via javascript, just as the next function.
 * **onDataSent(object, value)**        
       It's also a function that can be used by javascript like so: `Duck.sendData(object, value)`. This function is very flexible, the idea is that the `object` is what defines that data (an id), and the `value` is..well..the value. 