# Menu Item Priority

This will contribute to sorting of the group as well.

```ruby
menu do
  item :my_menu_item, icon: "fa fa-star", group: :my_group_name, priority: :first
end
```

# Menu Group Priority

You can use the block version of group to give priority to a group as well.

```ruby
menu do
  group :group_name, priority: :last do
    item :resource, icon: "fa fa-star", priority: :first
  end
end
```