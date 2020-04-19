## Botu Updater ile Güncellemek
18 Nisan 2020 tarihinden beri Seden userbotunda Heroku ile uyumlu bir güncelleyici bulunmakta. Bu güncelleyiciyi kullanabilmek içinse bota bazı değişkenleri tanıtmanız gerekli. Atayacağınız değişkenler şunlar:
* HEROKU_MEMEZ: Bot Heroku üzerinden çalışıyorsa bu değer True olmalı.
* HEROKU_APIKEY: https://dashboard.heroku.com/account sayfasının alt kısımlarında bulabileceğiniz Heroku API anahtarınız.
* HEROKU_APPNAME: Heroku uygulamasına verdiğiniz ad.
* UPSTREAM_REPO_URL: Botun güncellemeyi çekeceği reponun GitHub adresi. Ne yaptığınızı bilmiyorsanız değiştirmeyin!

Bu değişkenleri tanımlamanın iki farklı yolu var. Ya botu kurarken Heroku'nun yeni uygulama sayfasında tanımlayacaksınız (ki bunu nasıl yapacağınızı anlatmaya bile gerek yok), ya da botu kurduktan sonra değişkenleri elle ekleyeceksiniz. Bunu şöyle yapabilirsiniz:
* https://dashboard.heroku.com/apps adresine gidin ve botunuzu seçin.
* Settings sekmesine gidin ve Reveal Config Vars butonuna tıklayın.
* Değişken listesinin en altındaki boş sekmeye gelin KEY kısmına değişkenin adını (örneğin HEROKU_APPNAME), VALUE kısmına ise değişkenin değerini girin (örneğin erdem-userbot).
* Botun yeniden başlaması için birkaç dakika bekleyin.

Eğer Seden botunuzu 18 Nisan 2020 tarihinden önce kurduysanız yeni nesil güncelleyici için temiz bir kurulum yapmanız tavsiye edilir. Fakat botu baştan kurmak istemiyorsanız biraz daha uzun bir yolla botu yeni güncelleyicinin olduğu sürüme elle getirebilirsiniz. Linux sisteminize aşağıdaki komutları girin: (Android cihazlarda Termux uygulamasını kullanabilirsiniz.)
* git clone https://github.com/kullanıcıadınız/reponuz.git
* cd reponuz
* git remote add upstream https://github.com/TeamDerUntergang/Telegram-UserBot
* git pull upstream seden
* git push

Bu komutlarla botu güncelledikten sonra yukarıda anlatıldığı gibi gerekli değişkenleri tanımlayın. Yeni güncelleyiciyi kullanabilir olacaksınız.