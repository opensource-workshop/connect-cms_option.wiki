// メモリが不足のエラーになる場合  
set COMPOSER_MEMORY_LIMIT=-1  
  
// オプション用のcomposer jsonを指定  
set COMPOSER=composer-option.json  
  
// composer.phar をダウンロードする下りが整理できなかったけど、これでイケた  
php -d allow_url_fopen=1 composer.phar require guzzlehttp/guzzle  
