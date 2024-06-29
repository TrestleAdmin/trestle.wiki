# Reference

## Table

The [table DSL](https://github.com/TrestleAdmin/trestle/blob/master/lib/trestle/table/builder.rb) accepts the following methods:

```
column(field, proc=nil, options={}, &block) # Adds a column with the given field name to the table.
actions(options={}, &block)                 # Appends default actions and additional actions for table entries (e.g. delete)
row(options={}, &block)                     # Unclear what this does
selectable_column(options={})               # Adds a column by which table rows can be selected
```

### Column

If no proc/block are given, then the field name is used as the database field name.

If a `proc` or `block` is given, this is passed the instance to return the value to show. Please note that if you perform any database access here, these are going to be executed for each instance (row) which is currently visible in the table. This is also the reason why sorting is not available when you use `proc` or `block` (it would have to evaluate the result for each database entry).

If both a `proc` and `block` are given, the `proc` takes precedence.

Options:
* `align`
* `link`
* `sort`

TODO

## Forms

### Text Field
```ruby
text_field :caption
```

### Select Field
(With bonus enum handling)
```ruby
resource_states = Resource.states.keys.map { |state| [state.humanize, state] }
select :state, resource_states
```
with selected value
```ruby
resource_states = Resource.states.keys.map { |state| [state.humanize, state] }
select :state, resource_states, { selected: resource.state }
```
### Static Field
```ruby
static_field :updated_at, resource.updated_at
```

### CheckBox Field
```ruby
check_box :is_true?
```
### Email Field
```ruby
email_field :email
```

### Telephone Field
```ruby
telephone_field :mobile
```

### Collection CheckBoxes
```ruby
collection_check_boxes :resource_ids, Resource.all, :id, :name
```

### Collection Radio Buttons
```ruby
collection_radio_buttons :resource_id, Resource.all, :id, :name
```

### Collection Select
```ruby
collection_select :resource_id, Resource.all, :id, :name
```
optional 
```ruby
{ multiple: true }
```

### Color Field
```ruby
color_field :paint_color
```

### Date Field
```ruby
date_field :date_from
```

### Date Select
```ruby
date_select :date_to
```
### DateTime Field
```ruby
datetime_field :game_start
```

### DateTime Select
```ruby
datetime_select :game_start
```

### File Field
```ruby
file_field :image
```

To allow multiple files to be uploaded:

```ruby
file_field :attachments, multiple: true
```

The file_field helper works the same as the [corresponding Rails form helper](https://api.rubyonrails.org/v6.0.2.1/classes/ActionView/Helpers/FormHelper.html###method-i-file_field) (Source: [Issue 272](https://github.com/TrestleAdmin/trestle/issues/272)).

### Month Field
```ruby
month_field :season_start
```

### Number Field
```ruby
number_field :group_size
```

### Password Field
```ruby
password_field :password
```

### Tag Select
```ruby
 tag_select :post_tags
```

### Text Area
```ruby
 text_area :content
```

### Time Field
```ruby
 time_field :start_at
```

### Time Select
```ruby
 time_select :start_at
```

### Time Zone Select
```ruby
 time_zone_select :current_time_zone
```

### URL Field
```ruby
 url_field :site_url
```

### Week Field
```ruby
 week_field :during_week
```