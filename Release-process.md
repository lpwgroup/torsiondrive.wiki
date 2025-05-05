###### TorsionDrive

conda install python-build twine keyring rfc3986 pytest-xdist git pytest numpy geometric packaging ndcctools matplotlib xtb -c conda-forge
# install and test
git clone https://github.com/lpwgroup/torsiondrive.git torsiondrive_12 && cd torsiondrive_12/
pip install -e .
pytest

# check CHANGELOG.md up to date and release number and date in place and remove (Unreleased)
# check CITATION for date and release
# commit if any changes

git tag -a v1.2.0 -m "v1.2.0"
git push --atomic origin master v1.2.0
# make release at GH
# w/o --sdist or --wheel, following cmd builds both
python -m build  
lr dist/
-rw-rw-r--. 1 psilocaluser psilocaluser 66365 May  3 03:16 torsiondrive-1.2.0.tar.gz
-rw-rw-r--. 1 psilocaluser psilocaluser 59170 May  3 03:16 torsiondrive-1.2.0-py3-none-any.whl
# twine tokens now in ~/.pypirc
# to check contents: python -m zipfile --list path/to/my-wheel-file.whl
twine upload dist/* --repository torsiondrive
# wait for PR at GH torsiondrive-feedstock
#   -or- get sha256 from pypi website and make PR at feedstock
#   -or- `curl -sL <website from recipe> | openssl sha256`
