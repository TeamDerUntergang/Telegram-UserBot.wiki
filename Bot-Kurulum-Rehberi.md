# Seden UserBot Kurulum

Bu rehber size nasıl Heroku'ya bir Telegram userbotu host edip kullanacağınızı anlatıyor.

Bu rehberde sizlere nasıl kendi **Telegram UserBot**unuza sahip olabileceğini anlattım. Rehberde benim de içerisinde bulunduğum **DerUntergang** ekibi tarafından geliştirilen **Seden UserBot**unu kullandım. Seden, güçlü ve gelişmiş özelliklere sahip modern bir **Telegram UserBot**u.


## İhtiyacınız Olan Şeyler:
* [Bir Heroku hesabı](https://signup.heroku.com/login)
* Telegram'dan alınmış olan **API_HASH** ve **API_KEY (Yani APP_ID)**


## API Anahtarı ve Hash Alma:
> Zaten API KEY ve HASH değerinizi aldıysanız burayı okumadan geçebilirsiniz.

Öncelikle yukarıda verilen linklerden bir **GitHub** ve **Heroku** hesabı edinin. Zaten hesabınız varsa bunu yapmanıza gerek yok. Ardından **my.telegram.org** adresinden hesabınıza ait bir **API KEY** ve **API HASH** değeri almanız gerekli. Bunları almak için izlemeniz gereken adımlar ise şunlar:
* [my.telegram.org](my.telegram.org) adresine girin ve Telegram hesabınıza kayıtlı olan telefon numaranızı girin.
* **Telegram üzerinden (SMS değil)** size gönderilen doğrulama kodunu girin.
* **Sign In** butonuna tıklayarak giriş yapın.
* En üstteki **API development tools** seçeneğine tıklayın.
* **App title** ve **Short Name** kısmına istediğiniz herhangi bir ismi yazın, platform kısmından **Android**'i seçin ve **Create Application** butonuna tıklayın. (Diğer kısımları doldurmak zorunlu değil ama isterseniz doldurabilirsiniz.)
* Karşınıza **App Configuration** şeklinde bir sayfa gelecek. Bu sayfanın en üstündeki iki değeri (**App api_id** ve **App_api_hash**) bir yere kopyalayın. Burada **app_id** bizim **API anahtarımız** (**API_KEY**), **api_hash** ise **API hash** değerimiz (**API_HASH**) oluyor.


## Botu Kurmaya Başlama:
### Linux ile String Session Almak
String session'u Linux komut satırı üzerinden alabilirsiniz. **Android** cihazlarda bunu yapmak için **Google Play** Store'dan Termux adlı uygulamayı indirebilirsiniz. **iOS** cihazlarda bunu yapmak için **App Store** üzerinden **TestFlight** uygulamasını indirip [bu](https://testflight.apple.com/join/97i7KM8O) bağlantı üzerinden **iSH** adlı uygulamayı indirebilirsiniz. Gerekli işlemi yaptıktan sonra aşağıda verilmiş olan kodu terminal/termux/ish komut satırına yapıştırın:
> Android Kullanıcılar için: bash <(curl -L https://git.io/Jf2Sm)

> iOS Kullanıcılar için: apk update && apk add bash && apk add curl && curl -L -o seden.sh https://git.io/Jf27h && chmod +x seden.sh && bash seden.sh

Sırasıyla telefon numaranızı (**+905xxxxxxxxx şeklinde**), Telegram **API anahtarınızı**, **API hash**'inizi ve **Telegram'dan gelen doğrulama kodunu** girin. Size verilecek olan uzun, bir rakamla başlayıp **= ile biten **string session** değerini bir yere kopyalayın**.


## Botu Heroku'ya Deploy Etme:
* [Seden botunun Git reposuna](https://github.com/TeamDerUntergang/Telegram-UserBot) gidin ve mor renkli **Deploy to Heroku** butonuna tıklayın.
* Uygulamanıza bir isim verin ve bir bölge seçin. (**Avrupa seçmenizi öneririm**)
* Aşağıdaki **API_KEY** ve **API_HASH** kutucuklarını doldurun.
* Komut satırından elde ettiğimiz **String Session**'u da **STRING_SESSION** kutucuğuna yapıştırın.
* Diğer kutucukları doldurmanız zorunlu değil, aşağıdaki mor renkli **Deploy App** butonuna basabilirsiniz.
* İşlem bittiğinde ekrana gelen kutucuklardan **Manage App** yazana tıklayın ve **Resources** sekmesine girin.
* **worker /bin/sh -c python3\ seden.py** yazan kutunun en sağındaki kaleme tıklayarak onu açık hale getirin ve **Confirm**'e tıklayın.
* Yukarıdaki **More** kutucuğundan **View Logs**'u seçin ve aşağıdaki mesaj gelene kadar bekleyin, gelmezse bu Telegram grubundan yardım alabilirsiniz.
> Botunuz çalışıyor! Herhangi bir sohbete .alive yazarak test edebilirsiniz. Yardıma ihtiyacınız varsa, grubumuza gelin t.me/SedenUserBotSupport

* Şimdi herhangi bir **Telegram** sohbetinde **.alive** yazarak botun çalışıp çalışmadığını test edin. Mesajınız aşağıdakine benzer bir şey ise bravo, başardınız!

![](https://i.hizliresim.com/tEVh1V.png)


### Bu rehber, Kryptic'in hazırlamış olduğu bu rehberin erdemozdemir98 (mituX) tarafından çevrilmiş halidir. Lütfen rehberi çalmadan önce ona fikrini sorun :)

