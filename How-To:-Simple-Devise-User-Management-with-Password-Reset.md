Use case: Let's assume you successfully configured Trestle and [secured it with Devise](https://github.com/TrestleAdmin/trestle/wiki/How-To:-Secure-Trestle-with-Devise) and would now like to:

* Create new and update existing users
* Reset the password

Create a Trestle resource `app/admin/users_admin.rb`:

```ruby
Trestle.resource(:users) do
  menu do
    group :user_management, priority: :first do
      item :users, icon: "fa fa-users"
    end
  end

  table do
    column :id
    column :email
    column :first_name
    column :last_name
    column :display_name
  end

  # show 2 tabs:
  # * Profile: Edit user/profile details
  # * Password Reset: Just update the password
  form do |resource|
    tab :profile do
      text_field :email
      text_field :first_name
      text_field :last_name
      text_field :display_name
      text_field :display_image
    end

    tab :password_reset do
      password_field :password
      password_field :password_confirmation
    end
  end

  controller do
    # If just the profile information (first name, last name, etc.) changes,
    # remove password from params. Otherwise update action throws an error,
    # because of a blank password.
    def update
      if params[:user][:password].blank? && params[:user][:password_confirmation].blank?
        params[:user].delete(:password)
        params[:user].delete(:password_confirmation)
      end

      super
    end
  end
end
```

By overwriting the `update` method, you're now able to update profile (user) information and/or resetting a password.

For creating a user, both tabs have to be filled out.