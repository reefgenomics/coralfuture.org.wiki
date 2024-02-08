# Data Model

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