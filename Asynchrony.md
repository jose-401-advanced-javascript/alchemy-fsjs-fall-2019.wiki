Asynchrony
The book makes a distinction between what happens now and what happens later in a JS application. The relationship between the now and later, and managing the gap between the two, is the basis of asynchronous programming.

Callbacks
The callback is a way for the event queue to “call back into” the program whenever an item in the queue is processed. Callbacks are by far the most common way that asynchrony in JS programs is expressed and managed. However, they have their shortcomings, because you have to check for their response you have to include them in the functions that interact with them.

Promises
The Promise object represents the eventual completion (or failure) of an asynchronous operation, and its resulting value. is a proxy for a value not necessarily known when the promise is created. It allows you to associate handlers with an asynchronous action's eventual success value or failure reason. This lets asynchronous methods return values like synchronous methods: instead of immediately returning the final value, the asynchronous method returns a promise to supply the value at some point in the future.