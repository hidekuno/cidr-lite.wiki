```
pip3 install hacking flake8-import-order flake8-pep257
```

```
$ pyflakes cidr_create_easy.py
cidr_create_easy.py:7:1 'sys' imported but unused
cidr_create_easy.py:35:5 local variable 'e' is assigned to but never used
cidr_create_easy.py:36:9 undefined name 'traceback'
$
```