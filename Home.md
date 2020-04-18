# Seden UserBot Kurulum

Bu rehber size nasıl Heroku'ya bir Telegram userbotu host edip kullanacağınızı anlatıyor.

Bu rehberde sizlere nasıl kendi Telegram userbotunuza sahip olabileceğini anlattım. Rehberde benim de içerisinde bulunduğum DerUntergang ekibi tarafından geliştirilen seden userbotunu kullandım. Seden, güçlü ve gelişmiş özelliklere sahip modern bir Telegram userbotu.


## İhtiyacınız Olan Şeyler:
* Bir GitHub hesabı
* Bir Heroku hesabı
* Telegram'dan alınmış olan API_HASH ve API_KEY


## API Anahtarı ve Hash Alma:
> Zaten API anahtarınızı ve hash değerinizi aldıysanız burayı okumadan geçebilirsiniz.

Öncelikle yukarıda verilen linklerden bir GitHub ve Heroku hesabı edinin. Zaten hesabınız varsa bunu yapmanıza gerek yok. Ardından my.telegram.org adresinden hesabınıza ait bir API anahtarı ve API hash değeri almanız gerekli. Bunları almak için izlemeniz gereken adımlar ise şunlar:
* [my.telegram.org](my.telegram.org) adresine girin ve Telegram hesabınıza kayıtlı olan telefon numaranızı girin.
* Telegram üzerinden (SMS değil) size gönderilen doğrulama kodunu girin.
* Sign In butonuna tıklayarak giriş yapın.
* En üstteki API development tools seçeneğine tıklayın.
* App title ve short name kısmına istediğiniz herhangi bir ismi yazın, platform kısmından Android'i seçin ve Create application butonuna tıklayın. (Diğer kısımları doldurmak zorunlu değil ama isterseniz doldurabilirsiniz.)
* Karşınıza App configuration şeklinde bir sayfa gelecek. Bu sayfanın en üstündeki iki değeri (App api_id ve App_api_hash) bir yere kopyalayın. Burada app_id bizim API anahtarımız (API_KEY), api_hash ise API hash değerimiz (API_HASH) oluyor.


## Botu Kurmaya Başlama:
### Yöntem 1: Heroku Yöntemi
* GitHub'a girin ve hesabınızla oturum açın.
* Soldaki Repositories sekmesindeki yeşil renkli New butonuna basarak yeni bir repo oluşturmaya başlayın.
* Repoya istediğiniz bir isim verin, Private olarak ayarlayın.
* Bir sonraki adımda Import Code seçeneğini seçin, ve açılan sayfaya şu linki yapıştırın: [https://github.com/TeamDerUntergang/Telegram-UserBot](https://github.com/TeamDerUntergang/Telegram-UserBot)
* Begin Import butonuna basın ve reponuz oluşturulurken birkaç dakika bekleyin.
* Kodu içe aktarma bittikten sonra reponuza girin, userbot klasöründeki _init_.py dosyasını kalem simgesine tıklayarak düzenleyin ve 45. veya 47. satırdaki
___________LUTFEN_______BU_____SATIRI_____SILIN__________ yazısını silin.
> Böyle görünmeli:

![](https://i.hizliresim.com/3likxS.jpg)
* Ardından biraz daha aşağı inin ve 52-54 veya 54-55. satırlardaki API_KEY ve API_HASH kısımlarını kendi değerleriniz ile doldurun. Yazdıklarınızı tırnak içine almayı unutmayın.
> Böyle görünmeli:

![](https://i.hizliresim.com/NWkVHG.png)
* Sayfanın altındaki yeşil renkli Commit changes butonuna tıklayarak yaptığınız değişiklikleri kaydedin.
* Şimdi Heroku'ya girin, hesabınızla giriş yapın ve New kutucuğundan Create a new app seçeneğine tıklayın.
* Uygulamanıza canınızın istediği bir isim verin ve istediğiniz bölgeyi seçin.
* Uygulamanız oluşturulunca Deploy sekmesinden GitHub'ı seçin ve GitHub hesabınız ile userbot için açtığınız gizli repoyu Heroku'ya bağlayın.
* Ardından aşağıdaki Deploy Branch butonuna basın. İşlem bitince More sekmesinden Run Console'a tıklayın.
* Konsola aşağıdaki komutu girin:
> python3 GenerateStringSession.py
* Telefon numaranızı başına +90 koyarak ve boşluk bırakmadan girin ve Enter'a basın.
* Gelen doğrulama kodunu konsola yapıştırıp Enter'a basın ve Save session'a tıklayın.
* Aldığınız, bir rakamla başlayan ve = işaretiyle biten string session'u bir yere kopyalayın.
* Oluşturduğunuz Heroku uygulamasını ve GitHub reposunu silin.
* Bu bölümdeki ilk beş adımı yeniden uygulayın, fakat bu sefer Private yerine Public seçeneğini seçin.


### Yöntem 2: Linux Yöntemi (Tavsiye Edilen Yöntem)
Şimdilik Heroku ile uğraşmak istemiyorsanız string session'u Linux komut satırı üzerinden de alabilirsiniz. Android cihazlarda bunu yapmak için Google Play Store'dan Termux adlı uygulamayı indirin ve şu komutu kopyalayıp Termux komut satırına yapıştırın:
> pkg install git && pkg install python && pip3 install telethon && git clone https://github.com/TeamDerUntergang/Telegram-UserBot && cd Telegram-UserBot && pip3 install python-dotenv && pip3 install requests && python3 GenerateStringSession.py

Sırasıyla telefon numaranızı (+905xxxxxxxxx şeklinde), Telegram API anahtarınızı, API hash'inizi ve Telegram'dan gelen doğrulama kodunu girin. Size verilecek olan uzun, bir rakamla başlayıp = ile biten string session değerini bir yere kopyalayın.


## Botu Heroku'ya Deploy Etme:
* Yeni oluşturduğunuz repoya gidin, aşağı kaydırın ve mor renkli Deploy to Heroku butonuna tıklayın.
* Uygulamanıza bir isim verin ve bir bölge seçin. (Avrupa seçmenizi öneririm.)
* Aşağıdaki API_KEY ve API_HASH kutucuklarını doldurun.
* python3 GenerateStringSession.py komutuyla elde ettiğimiz string session'u da STRING_SESSION kutucuğuna yapıştırın.
* Diğer kutucukları doldurmanız zorunlu değil, aşağıdaki mor renkli Deploy app butonuna basabilirsiniz.
* İşlem bittiğinde ekrana gelen kutucuklardan View yazana tıklayın ve Resources sekmesine girin.
* worker /bin/sh -c python3\ -m\ userbot yazan kutunun en sağındaki kaleme tıklayarak onu açık hale getirin ve Confirm'e tıklayın.
* Yukarıdaki More kutucuğundan View Logs'u seçin ve aşağıdaki mesaj gelene kadar bekleyin, gelmezse bu Telegram grubundan yardım alabilirsiniz.
> Botunuz çalışıyor! Herhangi bir sohbete .alive yazarak test edebilirsiniz. Yardıma ihtiyacınız varsa, grubumuza gelin t.me/SedenUserBotSupport

* Şimdi herhangi bir Telegram sohbetinde .alive yazarak botun çalışıp çalışmadığını test edin. Mesajınız aşağıdakine benzer bir şeyse bravo, başardınız!
![](https://i.hizliresim.com/tEVh1V.png)


## UserBotu Güncel Tutmak:
Botunuza güncelleme gelip gelmediğini .update komutuyla kontrol edebilirsiniz. Eğer bu yöntemi kullandıysanız .update now yazarak botu güncelleyemezsiniz. Botu güncellemek için şöyle yapmanız gerekli:
* Heroku uygulamanıza girip Deploy sekmesinden GitHub hesabınızı ve reponuzu Heroku'ya bağlayın.
* Aşağıdan Automatic Deploy'u seçin.
* Termux'a pkg install git komutu ile git'i kurun veya kullandığınız Linux dağıtımının paket yöneticisinden git'i yükleyin.
* Artık her güncelleme geldiğinde Termux uygulamasından veya herhangi bir Linux dağıtımının terminalinden şunları yazmanız gerekli:
> git clone https://github.com/kullanıcıadınız/reponuz.git

> cd reponuz

> git remote add upstream https://github.com/TeamDerUntergang/Telegram-UserBot

> git pull upstream seden

> git push


### Bu rehber, Kryptic'in hazırlamış olduğu bu rehberin erdemozdemir98 (mituX) tarafından çevrilmiş halidir. Lütfen rehberi çalmadan önce ona fikrinizi sorun :)

