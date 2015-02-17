The concept of passive assertions is that there is no need for a specific library to throw `Error`s on comparison: instead, the fact that the example runs without throwing errors due to problems in the code is a test in itself. Of course, asserting result values is desirable in many occasions, but that can be achieved with simpler strategies than adding extra dependencies.

Washington provides several strategies for doing assertions without overhead:

### 1. Return/run the callback with `false`

If the return value of the example is `false`, the example will be assumed to have failed. 

```javascript
example("2 + 2 should be 3", function () {
  return 2 + 2 === 3;
});

example("2 + 2 should be 3", function (check) {
  check( 2 + 2 === 3 );
});
```

Note that there is no need for using the callback only on asynchronous examples. Always using the callback its actually encouraged since by doing that you achieve further consistency.

### 2. Return/run the callback with a string value

If the return value is a string, the example will be assumed to have failed, and the string will be used as the message of the `AssertionError`.

This is more effective when combined with an assertion on the same line. The resulting expression is quite easy to follow and the error logged by the reporter will have meaning.

```javascript
example("2 + 2 should be 3", function () {
  return 2 + 2 === 3 || "The result of the sum was unexpected";
});

example("2 + 2 should be 3", function (check) {
  check( 2 + 2 === 3 || "The result of the sum was unexpected" );
});
```

### 5. Return/run the callback with a proper `Error` object

For extra clarity, you may return an Error of your own making instead of just a string message. 

```javascript
example("2 + 2 should be 3", function () {
  return 2 + 2 === 3 || 
         new ImpossibleExpectationsError("The result of the sum was unexpected");
});

example("2 + 2 should be 3", function (check) {
  check( 2 + 2 === 3 || 
         new ImpossibleExpectationsError("The result of the sum was unexpected") );
});
```