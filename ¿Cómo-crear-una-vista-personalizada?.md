# Vista personalizada
Digamos que tenemos el siguiente recurso:  
`app/admin/articles_admin.rb`

Queremos crear un formulario personalizado. Vamos a crear una carpeta en `app/views/admin/articles` luego si queremos editar nuestro **index** creamos un archivo index.haml o de la extensión que estés usando.  

```haml
  %h4 Numero de Artículos
  %p= @articles.count
```

En nuestro `articles_admin.rb` redefinimos nuestra acción index.

```ruby
  controller do
    def index
      @articles = Article.where(status: 'published')
    end
  end
``` 

Ahora vamos a `/admin/articles` y verás los cambios.