### **Namespace:** Mulligan
### **Assemblies:** Mulligan.dll

Allows retrying of a delegate and can use delegates to determine if the retry was succesful.

```
public static class Retry
```

## Remarks
Contains all the various methods for allowing retrying of `Func<T>` or `Action`. The methods that take `Predicate<T>` allow the code to be retried based on the success or failure of that `Predicate<T>`. Exceptions are handled in each of the retries and are stored in the `RetryResults<T>` so that the user can handle or re-throw them as they see fit.

## Methods
While(Action, TimeSpan, TimeSpan?)
***
While<TResult>(Func<TResult>, TimeSpan, TimeSpan?)
***
While<TResult>(Predicate<TResult>, Func<TResult>, TimeSpan, TimeSpan?)