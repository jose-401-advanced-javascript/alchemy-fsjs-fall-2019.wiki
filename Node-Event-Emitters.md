All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object.

When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously. All values returned by the called listeners are ignored and will be discarded.

By default, all listeners attached to a particular event object are called by the EventListener object synchronously in the order in which they are registered or attached to the event object.

If we want to break that flow and switch to asynchronous mode then we can use setImmediate() or process.nextTick() methods.

**Handling event calls in Node.js**

The listener can be invoked only once using eventEmitter.once() method while every time the event is emitted using eventEmitter.on() method.