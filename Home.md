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
http://sue445.hatenablog.com/entry/2012/08/30/005627
をみるのが早いかも

* http://blog.ruedap.com/entry/20110706/mac_terminal_git_branch_name を参考に `.bash_profile` に追記
* ただしbrewでインストールした時点で下記のようにエイリアスが張られるため、git-completion.bashの個別インストールは不要
```
$ ll /usr/local/etc/bash_completion.d/git-completion.bash
lrwxr-xr-x  1 sue445  admin  65  8 29 10:27 /usr/local/etc/bash_completion.d/git-completion.bash -> ../../Cellar/git/1.7.12/etc/bash_completion.d/git-completion.bash
```
 * これでok
``` bash
source /usr/local/etc/bash_completion.d/git-completion.bash
```
* 別ファイルからincludeする場合はこんな感じ
 * https://github.com/sue445/dotfiles/blob/master/bash_completion_git.sh

## homebrew
* git
* git-now
* tree
* jsのTDD
 * phantomjs
 * prove