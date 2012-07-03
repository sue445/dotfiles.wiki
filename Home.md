# Railsメモ
## RSpec
### Gemfileに追加
    gem "rspec"
    gem "rspec-rails"

### コマンド
    rails g rspec:install
    rails g scaffold Product title:string description:text image_url:string price:decimal