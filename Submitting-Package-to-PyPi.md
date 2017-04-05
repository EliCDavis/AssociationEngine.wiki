## https://testpypi.python.org/pypi?name=association-engine

To make the package to be uploaded:

1. Make sure you have wheel and twine installed

`pip install wheel twine`

2. Configure Twine

https://wiki.python.org/moin/TestPyPI

3. Make the packages

`python setup.py sdist bdist_wheel`

4. Use twine to update the package

`twine upload dist/* -r testpypi`


To install the package from the test repo:

`pip install -i https://testpypi.python.org/pypi association-engine`