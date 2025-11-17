# Laravel 12 安全地偵測並從應用程式中移除未使用的資源

引入 tarunkorat 的 laravel-asset-cleaner 套件來擴增安全地偵測並從應用程式中移除未使用的資源，移除未使用的資源可加快網頁載入速度，並節省使用者的行動數據。

## 使用方式
- 把整個專案複製一份到你的電腦裡，這裡指的「內容」不是只有檔案，而是指所有整個專案的歷史紀錄、分支、標籤等內容都會複製一份下來。
```sh
$ git clone
```
- 將 __.env.example__ 檔案重新命名成 __.env__，如果應用程式金鑰沒有被設定的話，你的使用者 sessions 和其他加密的資料都是不安全的！
- 當你的專案中已經有 composer.lock，可以直接執行指令以讓 Composer 安裝 composer.lock 中指定的套件及版本。
```sh
$ composer install
```
- 產生 Laravel 要使用的一組 32 字元長度的隨機字串 APP_KEY 並存在 .env 內。
```sh
$ php artisan key:generate
```
- 執行 __Artisan__ 指令的 __migrate__ 來執行所有未完成的遷移。
```sh
$ php artisan migrate
```
- 執行 __Artisan__ 指令的 __assets:scan__ 來執行資源掃描。
```sh
$ php artisan assets:scan {--details} {--json} {--type=css|img|js}
```
- 執行 __Artisan__ 指令的 __assets:delete__ 來執行資源刪除。
```sh
$ php artisan assets:delete {--dry-run} {--force} {--no-backup} {--type=css|img|js}
```
- 執行 __Artisan__ 指令的 __assets:debug__ 來執行資源偵錯。
```sh
$ php artisan assets:debug {檔案名稱} {--show-all} {--show-refs} {--type=css|img|js}
```

----

## 畫面截圖
![](https://i.imgur.com/u3688ZE.png)
> 執行 Artisan 指令資源掃描

![](https://i.imgur.com/KX2sXL4.png)
> 執行 Artisan 指令資源刪除模擬測試
