Below are a number of issues and solutions/workarounds that were uncovered during development.

#### "libiconv is missing" on Mac OSX

A **"libiconv is missing"** error may occur while the `github-pages` gem is trying to install. The actual cause is debatable, with most of the blame leaning toward Ruby versions installed using Brew. 

As a workaround, run `xcode-select --install`. If that doesn't resolve it, go a little deeper by running the following commands.

~~~
$ brew uninstall apple-gcc42
$ rbenv uninstall 2.1.1
$ rbenv install 2.1.1
~~~

#### Incompatible Character Encodings

A **"Incompatible character encodings: UTF-8 and IBM437..."** error after running `grunt serve` means one of two things:

1. You have a header with a dash `-` in it
2. Your CLI does not use UTF-8 by default (e.g. Git for Windows)

First, remove any dashes `-` from your headings. If that isn't the case, run the following commands before running `grunt serve`.

~~~
$ cmd
$ chcp 65001
$ exit
~~~

> Note: You only need to run these commands when you first open your CLI. The settings persist locally until you close it.

#### LoadError on Windows

A **LoadError** after running `grunt serve` on Windows can be fixed by installing the `wdm` gem. 

Since Jekyll only officially supports *nix OSes, run `gem install wdm` to install the [Windows Directory Monitoring](http://github.com/Maher4Ever/wdm) service.

#### Conversion Error

A **Conversion error: There was an error converting *filename.md*"** error means a HTML tag is not closed. To fix this, close all HTML tags.
 
#### Liquid Exception: Cannot find /bin/sh

*Fixed in Jekyll 2.1.0*

A **Liquid Exception: Cannot find /bin/sh**, this means you have a buggy version of `pygments.rb`. A workaround is to use `pygments.rb` version 0.5.0. This means you'll have to uninstall newer versions as well. To do this, run the following commands.

~~~
$ gem uninstall pygments.rb --version "=0.5.4"
$ gem uninstall pygments.rb --version "=0.5.2"
$ gem uninstall pygments.rb --version "=0.5.1"
$ gem install pygments.rb --version "=0.5.0"
~~~

#### Not Found: '/' not found

*Fixed in Jekyll 2.1.1*

A **'/' not found** error when you open a browser to `localhost:4000` means something went wrong when Jekyll created the `_site` directory. It has nothing to do with you, it's all Jekyll. To fix this, type `CTRL+C` to stop Jekyll and try again.

#### Warning: Cannot close fd before spawn

*Fixed in Jekyll 2.1.1*

If you get **Warning: cannot close fd before spawn** after running `grunt serve`, this means something went wrong when Jekyll created the `_site` directory. It has nothing to do with you, it's all Jekyll. To fix this, run `grunt serve` again.