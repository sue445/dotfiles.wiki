## よく使うalias
.bash_profile辺りに書く

### 汎用
```bash
alias ll='ls -l'

# ref. http://sue445.hatenablog.com/entry/2012/08/30/005627
source /usr/local/etc/bash_completion.d/git-prompt.sh
source /usr/local/etc/bash_completion.d/git-completion.bash
GIT_PS1_SHOWDIRTYSTATE=true
export PS1='\[\033[32m\]\u@\h\[\033[00m\]:\[\033[34m\]\w\[\033[31m\]$(__git_ps1)\[\033[00m\]\$ '
```

#### gitコマンドに対してエイリアスしたい場合は下記のようにする
```bash
alias g='git'
__git_complete g __git_main
```

`__git_complete` は `git-completion.bash` を読み込んだ後に書く


### Rails
```
alias bi-vendor='bundle install --path vendor/bundle'
alias be='bundle exec'
alias rake-dev='~/dotfiles/scripts/rake-dev.sh'
```

## トラブルシューティング
### NERDTree: 1 invalid bookmarks were read. See :help NERDTreeInvalidBookmarks for info.
    rm -rf ~/.NERDTreeBookmarks

http://wpscale.com/solve-vim-nerdtree-1-invalid-bookmarks-were-read/

## Mac
### path情報
    /etc/paths

## homebrew
* git
* git-now
* tree
* jsのTDD
 * phantomjs
 * prove