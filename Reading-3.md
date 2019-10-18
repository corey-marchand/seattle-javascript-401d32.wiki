** ERROR-FIRST CALLBACK**

* The first argument of the callback is reserved for an error object. If an error occurred, it will be returned by 
  the first err argument.
* The second argument of the callback is reserved for any successful response data. If no error occurred, err will 
  be set to null and any successful data will be returned in the second argument.

**PROPAGATING YOUR ERRORS**

* When a function passes its errors to a callback it no longer has to make assumptions on how that error should be 
  handled. readFile() itself has no idea how severe a file read error is to your specific application. It could be 
  expected, or it could be catastrophic. Instead of having to decide itself, readFile() propagates it back for you 
  to handle.

* When you’re consistent with this pattern, errors can be propagated up as as many times as you’d like. Each 
  callback can choose to ignore, handle, or propagate the error based on the information and context that exist at 
  that level.
```
```if(err) {
  // Handle "Not Found" by responding with a custom error page
  if(err.fileNotFound) {
    return this.sendErrorMessage('File Does not Exist');
  }
  // Ignore "No Permission" errors, this controller knows that we don't care
  // Propagate all other errors (Express will catch them)
  if(!err.noPermission) {
    return next(err);
  }
```}
```

** Async Functions**

* An asynchronous function is a function which operates asynchronously via the event loop, using an implicit 
  Promise to return its result. But the syntax and structure of your code using async functions is much more like 
  using standard synchronous functions.**

function resolveAfter2Seconds() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve('resolved');
    }, 2000);
  });
}

async function asyncCall() {
  console.log('calling');
  var result = await resolveAfter2Seconds();
  console.log(result);
  // expected output: 'resolved'
}

asyncCall();
