# Releasing

1. `rm -rf dist`.
2. `python setup.py sdist`.
3. `sudo pip install twine`.
4. `twine upload dist/*`.
5. `git tag -a 'x.y.z'`.