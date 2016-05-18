#### Advanced Mittens Usage ![](https://raw.githubusercontent.com/adishavit/mittens/master/mittens_icon.png) 

Sometimes the basic usage described in the [tutorial](The-Mittens-Tutorial) is not flexible enough.  
Let's review some advanced features that Mittens supports

#### Dependent Return Values
In all the examples we have seen until now, a single return is associated with each exception type. However, there may be situations where we might want to return different values based on some custom logic.  

If the custom action (e.g. lambda) has:   
1. a non-void return type and 
2. the return value type is the *same* as the type passed to `generic_handler<>` as the first (default) argument

Then, the default value is ignored and the returned value will be whatever the custom action returned.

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

In most situations this is be a *very* serious problem.  
By default, Mittens always suppresses any exception thrown by an action call by wrapping it with an internal try-catch(...). 

However, there are situations where this might be valid behavior. This is when the custom action re-throws the same exception of converting it for extra handling by an outer scope handler.  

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

#### Advanced Usage Examples
```
/* ... to-be-described ...
- Platform specific examples ...
- Exception mechanism conversions (JVM JNI) ...  
*/
```

