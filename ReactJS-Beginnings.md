This is a page dedicated to notes I've learnt about React.

I came from an Angular background, so everything I'm learning about React I tend to compare to Angular.

# Uni-directional
For example data in Angular is bi-directional whereas React as uni-directional.  Bi-directional is good because it means you can update the UI (input text field) and the data  (value="some text") will be updated at the same time.  Similarly if you update the value in the model, the UI will be updated.

React is uni-directional which means data flows in one direction.  This is annoying at first, but it also means that it is more controlled and you don't get bubbling up events which can be hard to debug.  One thing you'll notice also is there is more code to write in React, because you'll need to write handlers for onChange events to update the input field's value. A common thing you'll see is that if you don't set up a handler, the input field text becomes frozen.

Babel
Webpack
