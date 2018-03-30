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

Add the following two lines to your `config/initializers/trestle.rb` file:

```Ruby
Trestle.configure do |config|
  # ...
  require 'trestle-devise/controller_methods'
  Trestle::ApplicationController.send(:include, Trestle::Auth::ControllerMethods)
end
```

Restart your server.