# Mozart Guides

[Pass backend variables to components](m$.store)

    m$.store = {
      my_component: { users: @users }
    }

    m$.my_component.ready(function(_$) {
      _$.store.users.forEach(function(user) {
        // ...
      });
    });
