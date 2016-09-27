Setting up a component is easy. If desired, write some markup for your component:

    <div data-component="hello_world"></div>

Add a script file for Mozart itself and to initialize your own code

    <div data-component="hello_world"></div>
    <script src="mozart.js"></script>
    <script>
      Mozart.init(['hello_world']);
    </script>

This is all you need, but it doesn't really do much without working in the `m$.hello_world` component namespace.
Implementation should go between including mozart.js and the initialization from Mozart.

    <div data-component="hello_world"></div>
    <script src="mozart.js"></script>
    <script>
      m$.hello_world = {};
      m$.hello_world.events = function(_$) {

      };
      Mozart.init(['hello_world']);
    </script>

Now we can throw in some jQuery events just for the scope of hello world's markup.
We don't have any other DOM elements in it, so let's just use `_$(this)` to bind to the component itself.

    <div data-component="hello_world"></div>
    <script src="mozart.js"></script>
    <script>
      m$.hello_world = {};
      m$.hello_world.events = function(_$) {
        _$(this).click(function() {
          $(this).html("Hello world");
        });
      };
      Mozart.init(['hello_world']);
    </script>