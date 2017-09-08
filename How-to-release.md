_**(DRAFT, PLEASE AMEND)**_

0. Re-Check setup.py
   1. Set version no.
   2. Check if (upper limit of) versions of required packages are up-to-date (you may test your package with the latest versions and update accordingly)
   3. ... (please amend)
1. Create pull request (to `master`)
2. Merge or let someone else merge it
3. Create a [release tag](https://github.com/openego/ego.io/releases) on `master`
4. Release via [PyPI](https://pypi.python.org/pypi/egoio) (if you don't have permissions for this repo, ask someone who does)
   1. The upload requires a `~/.pypirc` file with your PyPI credentials.
   2. Make sure you are in `master` branch.
   3. Use `python3 setup.py register sdist upload` to register and upload package to PyPI.
5. Adjust setup.py of `dev`: Set new version no. for next release

See also: Example from [oemof](https://github.com/oemof/oemof/wiki/How-to-release)