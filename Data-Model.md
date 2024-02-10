# Data Model

Check out the [schema](https://github.com/greenjune-ship-it/coral-future/blob/main/django_app/models.pdf) based on the data model.

## Graph models

Generate graph model with `django-extensions`

```
python manage.py graph_models -a -o models.dot
```

Convert to pdf

```
dot -Tpdf models.dot -o models.pdf
```

Note, that you may need to install the `graphviz` command line tool to run visualization.