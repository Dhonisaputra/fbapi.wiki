Welcome to the fbapi wiki!
Facebook API Documentation


# Versi : 1.0.0
# Kemampuan:
Share
Facebook data
News Feed suatu page
Paging next in feed
# Requirements
jQuery (disini saya gunakan jquery-1.11.3.min.js)
# Docs

Initialize Plugins
Initialize plugin Facebook dapat dilakukan dengan menambahkan fungsi berikut

`$.Facebook.init()`

![](http://image.prntscr.com/image/d14baffe56bf4f99b7df3d24c0015e99.png)

Jika setelah initialize ingin langsung eksekusi fungsi Facebook yang lain, anda harus menambahkan .done() setelah initialize.
Contoh
`$.Facebook.init()
.done(function(response){
   // fungsi yang akan dijalankan setelah done,
})`

![](http://image.prntscr.com/image/8e656360bcc144a9a629a965d69fb883.png)

Kenapa? 
Karena fungsi Facebook membutuhkan Facebook SDK untuk di initialize terlebih dahulu.

2. Bagaimana mendapatkan data dari Facebook
Untuk mendapatkan data dari API Facebook, anda harus mengerti tentang GraphAPI ([Facebook Graph API ](https://developers.facebook.com/tools/explorer/)). Dengan GraphAPI, anda dapat mengira-ira data apa yang akan anda ambil.
![](http://image.prntscr.com/image/196d889777814bc284df73295daa7d66.png)

Disini, contoh kita akan mengambil profile facebook suatu pages

Kita mengambil, data about dari page 122151867803860

Untuk code, kita perlakukan seperti ini


Dan resultnya adalah sebagai berikut

Sama seperti result dari GraphAPI.

Jika ingin eksekusi setelah initialize, code bisa digunakan seperti berikut


3. Bagaimana untuk mengambil News Feed Facebook pada suatu Page?
- Untuk mengambil news feed pada Page, anda cari Facebook Pageid nya melalui (http://findmyfbid.com/) lalu masukkan ke object who
- buka GraphAPI lalu ganti me/ dengan fbid page yang sudah ada dapat dari findmyid.com 

Lalu pilih data fields apa saja yang akan anda ambil. 
Info : Disini saya hanya akan mengambil fields story dengan limit(6)
Nah, code bisa anda tulis seperti ini

Data res berisikan 2 object.
Data yang berisikan data feed yang kita ambil.
Paging yang berisikan data paging yang bisa kita gunakan untuk ambil news feed selanjutnya


Jika anda ingin mengambil news feed page selanjutnya, anda dapat gunakan code berikut


Info:  ini juga berlaku untuk `previous()`. Anda hanya cukup mengganti `next()` dengan `previous()`

4. Bagaimana dengan Share?
Share Facebook identik dengan URL. 
Dengan $.Facebook anda dapat share suatu URL dengan mudah. Anda hanya cukup menggunakan code sebagai berikut : 

`$.Facebook.share(url)`

Atau jika anda ingin menambahkan options lainnya, anda dapat menggunakan parameters seperti ini :

Share Facebook Docs bisa anda temukan disini : https://developers.facebook.com/docs/sharing/reference/share-dialog




