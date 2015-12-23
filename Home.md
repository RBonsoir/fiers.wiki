Welcome to the fiers wiki!

## Ajouter un template

### Settings

Ajouter le template dans le fichier `config/settings.yml`. Le rajouter dans la liste: `articles.templates.list`.

Exemple avec un template nommé `holidays` :

```yaml
articles:
  templates:
    default: orchid
    list:
      orchid:
        selections_count: 3
      holidays:
        selections_count: 2
```

### Locales (i18n)

Ajouter la traduction du nouveau template dans `config/locales/enumerize.fr.yml`.

Exemple :

```yaml
fr:
  enumerize:
    article:
      template_name:
        orchid: Orchidée
        holidays: Vacances
```

### Partial

Rajouter un partial dans le répertoire `app/views/articles/templates`.

Par exemple, `app/views/articles/templates/_holidays.html.erb`