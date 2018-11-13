We're using Kaminari for pagination.

Customize items per page by adding `paginates_per 20` to your model.

```ruby
class Foo < ApplicationRecord
  belongs_to :bar

  paginates_per 20
end
```