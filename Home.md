Welcome to the vim wiki!
## supported system
* mac
* ubuntu
* other linux
## question
### 0. make sure vim version >= 8.0
   ubuntu try:

    ./install ubuntu_vim
   mac try:

    brew upgrade vim --with-cscope --with-python --with-python3 --with-lua --with-ruby --override-system-vim
### 1. cscope not work, like:
   * CscopeFind not found
   * :cs f t XXX not work
   
   try:
   * sudo apt-get install cscope
   * brew install cscope
### 2. ycm not work:
   try:
    
    cd ~/.vim/plugged/YouCompleteMe/
    git submodule update --init --recursive
    ./install.sh --all
### 3. vim-go not work:
   * you need set $GOROOT $GOPATH $GOBIN
   * and try:

    vim
    :GoInstallBinaries
### 4. tagbar not work:
   * install ctags,e.g. sudo yum install ctags