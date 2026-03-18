# read me

This folder has a collection of shellscripts where I can test whether ````chmod```` 
can be applied to a single folder.

Update: 
You can't use  ````chmod```` against a single folder, but you can  ````chmod```` against file types in a folder. 
The command used was

This works. Use the wildcard * to apply permission against .sh file types.
````
chmod +x ./grouped/*.sh
````

This does NOT work
````
chmod +x ./grouped
chmod +x ./grouped/
````