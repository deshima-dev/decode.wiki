De:code requires Python 3.5 or higher.
The recommended way is to install De:code in an [Anaconda][Anaconda] environment.
This page describe how you should do that on your Mac.

[Anaconda]: https://www.anaconda.com/what-is-anaconda/

## Install pyenv

The following commands will install and configure pyenv.
There are two ways to install it.
If you are using Homebrew:

```
$ brew install pyenv
$ echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bash_profile
```

else:

```
$ git clone https://github.com/pyenv/pyenv.git ~/.pyenv
$ echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
$ echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
$ echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bash_profile
```

The following command will show all versions of Python installed to your Mac
(But at this moment, only the system Python may be listed).

```
$ pyenv versions
* system
```

See https://github.com/pyenv/pyenv#installation for more information.

## Install Anaconda3 via pyenv

The latest version of Anaconda3 is 4.4.0 (10 Nov 2017).
The following commands will install it and change the global python to it.

```
$ pyenv install anaconda3-4.4.0
$ pyenv global anaconda3-4.4.0
```

Now you may see the following results.
Then you can just type `(i)python` to start (I)Python of Anaconda3.

```
$ pyenv versions
* anaconda3-4.4.0
  system
```

## Install De:code

The following command will install De:code.
As a required package, [xarray][xarray] will be also installed together with De:code.
Other required packages such as NumPy, SciPy, Astropy are already installed with Anaconda3.

[xarray]: http://xarray.pydata.org

```
$ pip install decode
```

Now you can use De:code on your (I)Python or Jupyter.
Enjoy!

```py 
>>> import decode as dc 
```

## Upgrade De:code

The following command will upgrade De:code to the latest version.

```
$ pip install --upgrade --upgrade-strategy only-if-needed decode
```

The option `--upgrade-strategy only-if-needed` is recommended
because pip will try to upgrade **all** dependencies of De:code
such as NumPy (as is one of dependencies of [xarray][xarray]) as default.
Anaconda's NumPy/SciPy are using special backend called [Intel Math Kernel Library (MKL)][mkl],
which enables to use NumPy/SciPy in multi core processing of Python,
but upgrading them by pip will unbind MKL from them and such functionality will be no longer supported.
So be careful!

[mkl]: https://software.intel.com/en-us/mkl