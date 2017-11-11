De:code requires Python 3.5 or higher.
The recommended way is to install De:code in an [Anaconda](https://www.anaconda.com/what-is-anaconda/) environment.
This page describe how you should do that on your Mac.

## Install pyenv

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

The following script will show all versions of Python installed to your Mac
(But at this moment, only the system Python may be listed).

```
$ pyenv versions
* system
```

See https://github.com/pyenv/pyenv#installation for more information.

## Install Anaconda3 via pyenv

The latest version of Anaconda3 is 4.4.0 (at 10 Nov 2017).
The following script will install it and change the global python as it.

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

The following script will De:code.
As a required package, [xarray](http://xarray.pydata.org) will be also installed together with De:code.
Other required packages such as NumPy, SciPy, Astropy are already installed with Anaconda3.

```
$ pip install decode
```

Now you can use De:code on your (I)Python or Jupyter.
Enjoy!

```py 
>>> import decode as dc 
```