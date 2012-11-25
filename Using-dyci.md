At first, please, look to example, that goes with the main project. Really:)

#Adding sources
There's plenty ways to add dyci to your project, but these two are the most preferable

##As CocoaPod
Just add this line in your [PodFile](http://cocoapods.org/)  
`pod 'dyci', :git => 'https://github.com/DyCI/dyci-main.git'`  
FYI, CocoaPods are great! :)  

##As subproject
Just grab dyci project to your workspace
Add it as dependecy in your project
![Adding as static library](https://raw.github.com/DyCI/dyci.github.com/master/img/dyci-adding-as-static-library.png)

#Enabling Dyci
In your applocation entry point (AppDelegate), write next line  
`[SFDynamicCodeInjection enable];`  
Done. You successfully enabled dyci.

##First-time recompilation.
At the same first time you need clean your project and recompile. In other case, you won't be able to use dyci, since, it wont be able to compile your file correctly

#Using!

##Recompile and Inject
If you successfully installed dyci, you have additional menu item in "Product" menu in Xcode, with "Recompile and Inject ^X" name.  
Note that, you need your application to be running, to use this tool :)  
Each time, you pressing '^X', your class is being injected to your running application.  
If you have errors in your code, then Xcode will fail and show alert with notification that code cannot be compiled.  
If all went good, you see alot of information about injection in Console. Read it carefully. At least first time.  
```
================================================= 
Found new DCI ... Loading
objc[4334]: Class DYCIViewController is implemented in both ... One of the two will be used. Which one is undefined.
DCI was successfully loaded
Searching classes to inject
Injecting  class : DYCIViewController
Injecting meta class : DYCIViewController
Class (DYCIViewController) and their subclasses instances would be notified with
 - (void)updateOnClassInjection 
Class was successfully injected
  
```

##Update on class injection
Sometimes, default code injection doesn't allow you to correctly update objects that was already created.  
It's because they already passed "initialization phase", i.e. view was already loaded to ViewController, controller had already called `initWithNibName:` method  
For this case, you need to implement `-(void)updateOnClassInjection` in class, that you're going to inject.  
This method will be called on each class injection on all instances of this class, and instances of this class subclasses.  
For example, in dyci example, you could see this kind of code:  
```
- (void)viewDidLoad {
   [super viewDidLoad];
   [self createGUI];

}

- (void)updateOnClassInjection {
   // "Emulating" viewDidLoad method  
   // Cleaning up all views and  
   NSArray * subviews = [[self view] subviews];
   for (UIView * v in subviews) {
      [v removeFromSuperview];
   }
   [self createGUI];
}
```

Note, that `-(void)updateOnClassInjection` is optional method. You do not need to place it in each class you want ot be updated. But in case, if you need to "reconfigure" your class, or "emulate" recreation, use it :)
There's [some thoughts](https://github.com/DyCI/dyci-main/wiki/Injection-Guidelines) about what you should and what you shouldn't write in `-(void)updateOnInjectionClass` method.

##Update on resource injection
Dyci allows you not only to inject code. But, to inject resources also. At current moment you can inject only **.png** and **.jpg** files. These files shouldn't be localizible (_We're working on localizable files support_)  
So, in case if you need to peform some additional logic on resources injection (flush buffers, re-read data), you just need to override next method  
`- (void)updateOnResourceInjection:(NSString *)resourcePath`  