# Has Many Relationships in Table View

If you are showing a record in a table view in the resource admin which has a `has_many` relationship to another model which you want to display, you have the following options.

Let's assume that you have a `has_many` relationship between `Author` and `Book`, where one author could have written any number of books.

## Add column with `proc`/`&block`

```
Trestle::resource(:author) do 

  table do
    column :name # Author's name
    column :number_of_books, ->(author) { author.books.count }
  end
end
``` 

Note: This will cause N+1 queries, since for each author `books.count` is called.