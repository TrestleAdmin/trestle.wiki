# Text Field
```ruby
text_field :caption
```

# Select Field
(With bonus enum handling)
```ruby
resource_states = Resource.states.keys.map { |state| [state.humanize, state] }
select :state, resource_states
```

# Static Field
```ruby
static_field :updated_at, resource.updated_at
```