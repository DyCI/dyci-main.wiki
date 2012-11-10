# dyci
Dynamic code injection tool.
Allows you to inject your code into running iOS application, whithout restarting it.

## Reasons, why do you need this tool? 
* It's good for applying small logic changes 
* It's good for quick small fixes on big projects.
* It's good for debugging purposes. Remember, you can inject any code at runtime. Logging is the code also.

## Differences from other tools
* You need minimum moves to enable dyci
* You aren't writing some kind of script, you are writing your code!
* You don't need to prepare/modify/lock your code for dyci 
* Your changes are always saved (They will not be discarded on next run)

## How it works
There's three main parts in DYCI
### Clang-proxy compiler
At installation phase, your clang compiler will be switched to the "fake" one.
Main purpose of this clang-proxy compiler is to save parameters for each file that was compiled.
After save, it calls real clang. 

_(**Note**: This part is about to change, because we don't think that proxying clang is the best idea. In next version we are going to perform this task without clang-proxy)_

### Dynamic Library Compiler

When you are executing "Recompile and Inject" from Xcode, dyci working in this way:

1. Recompiles your selected file **class X**, with parameters that was saved earlier by clang-proxy.
2. After successful compilation, object file that was received after compilation, is wrapped to dynamic library (dylib)
3. This dylib file is placed to user home directory (~/.dyci)

###iOS Dyci Library
1. On iOS Simulator side, iOS dyci Library are watching for changes in (~/.dyci)
2. When new file appeared, it loads new dylib with dlopen function
3. If all went OK, then at current moment we have 2 (or more) instances of **class X**. 
4. dicy Library changing all methods of your current class with the new implementations
Additionaly, if instances of **class X** has declared `-(void)updateOnClassInjection` method, then this method called for each instance

When all three parts succeded, you save some amount of time.

##Some points of view
1. Dyci is not a tool for loading new code in application.
2. Dyci is about speeding up development.
3. Each time, you are using dyci, it saves your time.


##WARNING
Please, do not use this tool in your real applications, that you about to publish in App Store. Dyci won't work on devices by default. It was made for purpose. Dynamic code injection is good for development, but it will leave huge security hole if you put it in your application. Please, do not :) I warned you.




