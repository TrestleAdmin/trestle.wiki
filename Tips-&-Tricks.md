# Remove Add/Delete buttons
You can remove default actions (e.g. `create`, `destroy`) from a resource like so:
```ruby
Trestle.resource(:articles) do
  remove_action :destroy
```
This will result in the delete button no longer being present on the index or show pages.