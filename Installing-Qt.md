**OS X**

On OS X, the easiest way to install Qt is with Homebrew:

```
brew update && brew install qt
```

Note that if you already have Qt installed, and you see some messages referring to CoreText when running the specs, you'll need to reinstall Qt:

```
brew uninstall qt && brew update && brew install qt
```

**Other**

Follow the instructions in the [capybara-webkit Wiki](https://github.com/thoughtbot/capybara-webkit/wiki/Installing-Qt-and-compiling-capybara-webkit).