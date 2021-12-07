# Welcome to the Wiki for the Trestle Admin project!

Full documentation is coming soon.

# FAQ

* Q: How to set the Favicon? 
   * A: In `config/initializers/trestle.rb` set `config.favicon = "favicon.ico"`

* Q: How to rename the title of a resource view?
   * A: In `config/locales/en.yml` set `en.admin.<model>.titles.index` ([see issue](https://github.com/TrestleAdmin/trestle/issues/47#issuecomment-832743707)). For instance if you model is called `AuthorityCard`:

```yml
# config/locales/en.yml
en:
  admin:
     authority_cards:
        breadcrumbs:
          index: "Authority Cards"
        titles:
          index: "List of Authority cards"
```

    
