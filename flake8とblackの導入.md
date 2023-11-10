```
pip3 install hacking flake8-import-order flake8-docstrings
```

```
$ pyflakes cidr_create_easy.py
cidr_create_easy.py:7:1 'sys' imported but unused
cidr_create_easy.py:35:5 local variable 'e' is assigned to but never used
cidr_create_easy.py:36:9 undefined name 'traceback'
$
```

```
$ pycodestyle cidr_search.py
cidr_search.py:15:1: E302 expected 2 blank lines, found 1
cidr_search.py:22:1: E302 expected 2 blank lines, found 1
cidr_search.py:22:23: E231 missing whitespace after ','
cidr_search.py:22:30: E231 missing whitespace after ','
cidr_search.py:25:26: E712 comparison to True should be 'if cond is True:' or 'if cond:'
cidr_search.py:27:28: E712 comparison to True should be 'if cond is True:' or 'if cond:'
cidr_search.py:37:41: E231 missing whitespace after ','
cidr_search.py:37:80: E231 missing whitespace after ','
cidr_search.py:37:80: E501 line too long (86 > 79 characters)
cidr_search.py:44:80: E501 line too long (86 > 79 characters)
cidr_search.py:51:80: E501 line too long (83 > 79 characters)
cidr_search.py:60:80: E501 line too long (83 > 79 characters)
cidr_search.py:69:1: E302 expected 2 blank lines, found 1
cidr_search.py:69:26: E231 missing whitespace after ','
cidr_search.py:69:33: E231 missing whitespace after ','
cidr_search.py:71:36: E231 missing whitespace after ','
cidr_search.py:71:43: E231 missing whitespace after ','
cidr_search.py:76:1: E302 expected 2 blank lines, found 1
cidr_search.py:77:80: E501 line too long (99 > 79 characters)
cidr_search.py:80:1: E302 expected 2 blank lines, found 1
cidr_search.py:97:30: E231 missing whitespace after ','
cidr_search.py:97:37: E231 missing whitespace after ','
cidr_search.py:99:1: E305 expected 2 blank lines after class or function definition, found 1
cidr_search.py:112:39: E231 missing whitespace after ','
$
```
```
$ pip install black
$ black test.py
```