Normally, you can set api functions as such

    m$.mycomponent = {};
    m$.mycomponent.config = {
      api: {
        some_function: function(_$, options) {}
      }
    }

This is automatically made an executable function on `m$.mycomponent.api.some_function` (no `config`) after init.

But if you need to add to the api after initialization, just call `_$.set_api` and pass an object to extend into the existing api.

    m$.mycomponent.events = function(_$) {
      _$("p").click(function() {
        _$.set_api({
          another_function: function(_$, options) {}
        });
      });
    }

Now you can call both

    _$.api.some_function({});
    _$.api.another_function({});