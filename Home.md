## よく使うalias
.bash_profile辺りに書く

### 汎用
```
alias ll='ls -l'
```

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

### Gitの初期設定(タブ補完と色付け)
`.bash_profile` 辺りに書く

```
source /usr/local/etc/bash_completion.d/git-completion.bash
GIT_PS1_SHOWDIRTYSTATE=true
export PS1='\[\033[32m\]\u@\h\[\033[00m\]:\[\033[34m\]\w\[\033[31m\]$(__git_ps1)\[\033[00m\]\$ '
```

* 参考
 * http://blog.ruedap.com/entry/20110706/mac_terminal_git_branch_name
 * brewでインストールした時点で下記のようにエイリアスが張られるため、git-completion.bashの個別インストールは不要

```
$ ll /usr/local/etc/bash_completion.d/git-completion.bash
lrwxr-xr-x  1 sue445  admin  65  8 29 10:27 /usr/local/etc/bash_completion.d/git-completion.bash -> ../../Cellar/git/1.7.12/etc/bash_completion.d/git-completion.bash
```

## homebrew
* git
* git-now
* tree
* jsのTDD
 * phantomjs
 * prove
