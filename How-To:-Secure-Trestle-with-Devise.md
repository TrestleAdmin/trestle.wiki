Create a `lib/trestle-devise/controller_methods.rb` file. Add the following contents, customizing the before_action(s) to suit your particular needs:

```Ruby
module Trestle
  module Auth
    module ControllerMethods
      extend ActiveSupport::Concern

      included do
        before_action :authenticate_user!
        before_action :require_admin!
      end

      protected

      def require_admin!
        redirect_to root_url, alert: "You must be an admin to access that area" unless current_user.roles?(:admin)
      end
    end
  end
end
```

Add the following to your `config/initializers/trestle.rb` file:

```Ruby
Trestle.configure do |config|
  # Optional, but it is always nice to give folks the option of
  # logging out:
  config.hook("view.header") do
    render "admin/header"
  end
  # ...
  require 'trestle-devise/controller_methods'
  Trestle::ApplicationController.send(:include, Trestle::Auth::ControllerMethods)
end
```

Optionally, add the custom header that allows folks to log out of devise `app/views/admin/_header.html.haml`:

```HAML
%p{style: 'padding-top:15px;'}
  = link_to destroy_session_path(:user), :method => :delete do
    %i.fa.fa-sign-out
    Logout
```

Restart your server.