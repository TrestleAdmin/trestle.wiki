# Remove Add/Delete buttons
You can remove default actions (e.g. `create`, `destroy`) from a resource like so:
```ruby
Trestle.resource(:articles) do
  remove_action :destroy
```
This will result in the delete button no longer being present on the index or show pages.

Note that if you want to remove the "New resource" button to prevent resources from being created, you should remove both `:new` and `:create`:
```ruby
Trestle.resource(:articles) do
  remove_action :new, :create
```