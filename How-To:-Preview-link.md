If you need to create a button that brings you to the resource in the "frontend" using the Rails routes you can use the follow (given location is your admin instance):

_`/app/admin/locations_admin.rb`_
```ruby
  unless location.new_record?
    concat content_tag(:hr)
    concat link_to("Preview", Rails.application.routes.url_helpers.location_path(location), class: "btn btn-primary", target: :_blank)
  end
```