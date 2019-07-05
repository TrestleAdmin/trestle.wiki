```Ruby
Trestle.resource(:profile, singular: true, model: User) do

  instance { current_user } # To have a singleton model, use: User.first_or_create

  menu do
    item :profile, icon: "fa fa-star"
  end

  form do |user|
    text_field :name
    text_field :email
  end
end
```