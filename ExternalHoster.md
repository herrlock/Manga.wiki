# External Hosters

Hosters can be loaded from external source. There are two ways to configure that.


## MangaExt.jar
Create a jar-file with the name `MangaExt.jar` and put it into the folder `lib`
- The jar must contain all hosters
- The jar must contain the file `META-INF/services/de.herrlock.manga.host.ChapterList`
	- That file can be generated; eg. by *auto-service* (com.google.auto.service:auto-service:1.0-rc2)
		- Annotate the hoster-classes with `@com.google.auto.service.AutoService ( de.herrlock.manga.host.ChapterList.class )`
	- Characters after a `#` are ignored 

Example:
> net.droggelbecher.ExampleCom # ExampleCom<br/>
> com.example.foo.MyNiceHoster<br/>

## additionalHosters.txt
Other resources can be placed inside the file `additionalHosters.txt`. 
- lines starting with `[` and ending with `]` are treated as locations to lookup the classes
- lines starting with `#` and empty lines are ignored
- other lines are looked as classes
- the order of the lines is not important, the resources (with `[]`) are filtered first, the classes are loaded after that
	
Example:
> \# myjar.jar in the folder ext<br/>
> [ext/myjar.jar]<br/>
> \# the folder "folder" in ext (no jar used)<br/>
> [ext/folder]<br/>
> \# two classes to load<br/>
> net.droggelbecher.ExampleCom<br/>
> com.example.foo.MyNiceHoster<br/>
