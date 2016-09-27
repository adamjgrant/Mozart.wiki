The moment you initialize a component, an api and router is automatically created.

    <div data-component="number_collector">
      <input type="tel" />
      <button id="send">Send</button>
    </div>

    m$.number_collector.events = function(_$) {
      _$("#send").click(function() {
        _$.api.create({ number: _$("input").val(); })
          .done(function() {})
          .fail(function() {});
      });
    }

The API is meant to store business logic and naming conventions as well as make the ajax calls.
The router serves to store the url and method pattern.

In the case above, `number_collector` uses the defaults for `_$.api.create` and thus `_$.router.create`. They don't need to be declared by the user.

If we made it ourselves, it would look like this:

**m$.number_collector.config.router.routes.create**

    {
      url: "#{base_url}#{name}/",
      method: "POST"
    }

The api then calls

**m$.number_collector.config.api.create**

    function(_$, options) {
      params = _$.router.create();
      params.data = options;

      return $.post(params);
    }

You can also edit the `base_name` and `name` to something more specific to your implementation

**config.js**

    m$.number_collector.config.router = {
      base_url: "/admin/numbers/",
      name: "number",
      routes: {
        create: {
          url: "#{base_url}#{name}/",
          method: "POST"
        },
        // ...
      }
    }