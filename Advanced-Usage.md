Sometimes the basic usage described in the [tutorial](The-Mittens-Tutorial) is not flexible enough.  
Let's review some advanced features that Mittens supports

#### Dependent Return Values
In all the examples we have seen until now, a single return is associated with each exception type. However, there may be situations where we might want to return different values based on some custom logic.  

If the custom action (e.g. lambda) has:   

1. a non-void return type; and 
2. the return value type is the *same* as the type passed to `generic_handler<>` as the first (default) argument

then, the default value is ignored and the returned value will be whatever the custom action returned.

```cpp
int DEFAULT_RETURN_VALUE  = 0;
int EXPECTED_RETURN_VALUE = 1;
auto handler = all_catcher(DEFAULT_RETURN_VALUE, [&](){ return EXPECTED_RETURN_VALUE; });
try
{
   throw -1;
}
catch (...)
{
   assert(EXPECTED_RETURN_VALUE == handler());
}
```
#### Rethrowing Exceptions
What happens if an action throws an exception?!

In most situations may be a *very* serious problem.  
By default, Mittens always suppresses any exception thrown by an action call by wrapping it with an internal `try-catch(...)` block. 

However, there are situations where this might be valid behavior. This is when the custom action re-throws the same exception or converting it for extra handling by an outer scope handler.  

`generic_handler` has an extra argument `supressExceptionsInAction` defaulting to `true`. When set to `false` the handler will allow the exception to propagate outwards to external handlers.

```cpp
void f() try
{
   throw -1;
}
catch (...)
{
   all_catcher(0xBad, []()
   {
      // Log exception
      std::cout << "LOG: Caught exception!" << std::endl;
      // Convert (...) exception to std::runtime_error
      throw std::runtime_error("Unknown exception converted to std::runtime_error()!");
   },
   false)(); // <<< Prevent (default) custom-action exception-suppression. Allow std::runtime_error to propogate outside.
}

int main() try
{
   f();
   return EXIT_SUCCESS;
}
catch (...)
{
   return std_exception_handler(-2, [](auto& e) { std::cout << "Caught unhandled std::exception: " << e.what() << std::endl; })();
}
```
The output is:
```
LOG: Caught exception!
Caught unhandled std::exception: Unknown exception converted to std::runtime_error()!
```

The `throw` in `f()` is intercepted by `f()`'s logging handler which logs the event and throws a different exception instead (`std::runtime_error`). The second handler, in `main()`, intercepts the new exception, prints out the `what()` string and returns `-2`. 

#### Platform Specific Examples

##### Windows MFC Exceptions
On Windows, the MFC framework uses [exceptions derived from `CException`](https://msdn.microsoft.com/en-us/library/t078xe4f.aspx). [However](https://msdn.microsoft.com/en-us/library/0e5twxsh.aspx):
> *Your exception handlers must delete exception objects they handle, because failure to delete the exception causes a memory leak whenever that code catches an exception.*  

No problem!
```cpp
// potentially throwing code
catch (...)
{
   using namespace mittens;
   return   all_catcher(                       -1, 
            std_exception_handler(             -2, 
            generic_handler<CException*>(      -3, [](CException* e) { e->Delete(); },      // Release CException object to prevent a leak            
            bad_alloc_handler(                 -4, 
            generic_handler<CMemoryException*>(-5, [](CMemoryException* e) { e->Delete(); } // Release CException object to prevent a leak
            ))))).handleException(); 
}
```
We could also use the rethrowing technique described above to convert a `CException*` into a more standard conforming exception from the `std::exception` family.

##### JNI - Java Native Interface
On Android (or any Java really), the JNI is basically a DLL. However, JNI also provides access to the JVM itself.  
If our native C++ code throws an exception inside a JNI function, instead of just intercepting it to prevent it from crossing the module boundary, we can convert it into a *Java* exception injected into the JVM!

First, we define the exception injection function:  
```cpp
#include <jni.h>

inline void throw_JavaException( JNIEnv* translateExceptionEnv, const char* what)
{
   if (!translateExceptionEnv)
      return; // if env not provided don't do anything

   jclass je;
   if (je = translateExceptionEnv->FindClass("java/lang/Exception"))
      translateExceptionEnv->ThrowNew(je, (what ? what : "WARNING: No exception string passed."));       
}
```
Given a non-null JVM pointer, `throw_JavaException()` will use the `ThrowNew()` method to create a new Java `Exception` object and throw it with the JVM (on the Java side). Naturally, you may want to choose from more exception types that Java so richly [provides](https://developer.android.com/reference/java/lang/Throwable.html).  

Now we just need to define our Mittens handler:
```cpp
// potentially throwing JNI code
// JNIEnv* jvm is an arg in scope  
catch (...)
{
   // (1) Log exceptions to Android console; and 
   // (2) Convert the exception to a Java exception on the Java side:
   using namespace mittens;
   return all_catcher(false, [jvm]()
          { 
             __android_log_print(ANDROID_LOG_ERROR,"MY_JNI","Unknown exception"); 
             throw_JavaException(jvm, "Unknown exception");
          },
          std_exception_handler(false, [jvm](auto &e) 
          { 
             __android_log_print(ANDROID_LOG_ERROR,"MY_JNI","std::exception exception caught: '%s'",e.what());
             throw_JavaException(jvm, e.what());
          }
          )).handleException(); 
}
```
We are translating the C++ exception to a Java exception.

The keen reader will have noticed that since the handler lambdas need to capture the `JNI*` pointer we had to define our handler within the `catch` block and cannot define it once externally for use  with all JNI functions uniformly. 

Fortunately, it *is* possible to define the handler once for uniform handling while having access to a valid scope variable. We do this by creating the handler in a function:
```cpp
// define a function to create the handler at the point of usage, 
// passing a valid JNIEnv* as a captured argument
auto getHandler(JNIEnv* jvm)
{
   using namespace mittens;
   return all_catcher(false, [jvm]() // capture valid `jvm`
          { 
             __android_log_print(ANDROID_LOG_ERROR,"MY_JNI","Unknown exception"); 
             throw_JavaException(jvm, "Unknown exception");
          },
          std_exception_handler(false, [jvm](auto &e) // capture valid `jvm`
          { 
             __android_log_print(ANDROID_LOG_ERROR,"MY_JNI","std::exception exception caught: '%s'",e.what());
             throw_JavaException(jvm, e.what());
          }));
};

bool f(JNIEnv* jvm) try
{
   throw_int();
   return true;
}
catch (...)
{
   return getHandler(jvm).handleException(); 
}

bool g(JNIEnv* jvm) try
{
   throw_std_exception();
   return true;
}
catch (...)
{
   return getHandler(jvm).handleException();
}
```


