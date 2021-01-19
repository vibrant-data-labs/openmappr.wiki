> Tested on macOS Catalina 10.15.5

This article will guide you through setting up OpenMappr for development on macOS.

> Inside a terminal window, perform the following:

#### 1. Install `homebrew`
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```
#### 2. Use `homebrew` to install other requirements
```bash
brew cask install docker
brew install git
brew install ruby
```
> Make sure you open Docker as well after installing it, you can accomplish this via terminal with `open /Applications/Docker.app`

#### 3. Install the `xcode` command line tools.
```bash
xcode-select --install
```
#### 4. Use `ruby` to install necessary gems (ruby packages)
```bash
sudo gem install sass
sudo gem install compass
```
> After installing the above gems, you must add the `ruby` bin directory to your shell path. The following commands will accomplish this.
```bash
# if you are using bash
echo 'export PATH=/usr/local/opt/ruby/bin:$PATH' >> ~/.bash_profile
echo 'export PATH=/usr/local/lib/ruby/gems/2.7.0/bin:$PATH' >> ~/.bash_profile
source ~/.bash_profile
# if you are using zsh
echo 'export PATH=/usr/local/opt/ruby/bin:$PATH' >> ~/.zshrc
echo 'export PATH=/usr/local/lib/ruby/gems/2.7.0/bin:$PATH' >> ~/.zshrc
source ~/.zshrc
```
> To find out which shell is your default, you can run `echo $SHELL`.
#### 5. Install `nvm` (node version manager)
```bash
# for bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
# for zsh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | zsh
```
#### 6. Install and use `node` v8.12.0:
```bash
nvm install 8.12.0
nvm use 8.12.0
```
#### 7. Install the global `npm` packages required for OpenMappr:
```bash
sudo npm install -g yo bower grunt-cli
```
That's it! Continue to [the main readme](https://github.com/vibrant-data-labs/openmappr/blob/master/README.md) for instructions on running the app.