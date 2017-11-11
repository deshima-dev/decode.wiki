## Install Python 3 Environment

De:code requires Python 3.5 or higher.
The recommended way is to install De:code in an Anaconda3 environment.
This page describe how you should install the related tools.

### Install pyenv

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

### Install Anaconda3 via pyenv

```
$ pyenv install 
```

## Install De:code