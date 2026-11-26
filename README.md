# Spring Boot ve JSF Ders Örnekleri

Java eğitiminde yazılmış iki proje: Spring Boot, Spring Security, Spring Data JPA ve Thymeleaf ile basit bir sunucu
yönetim sitesi ve JSF/PrimeFaces ile laboratuvar bilgisayarlarını listeleyen küçük bir web uygulaması.

> **Not:** Bu depo 2017 yılında eğitim amaçlı yazıldı ve artık güncellenmiyor. Bağımlılıkları eskidir ve bilinen
> güvenlik açıkları içerir; üretimde kullanmayın.

## İçerik

| Klasör | Ne yapar |
|---|---|
| `ServerManagement/` | Spring Boot uygulaması: form ile giriş, `ADMIN`/`USER` rolleri, MySQL'e sunucu kaydı ekleme ve JSON olarak listeleme, iletişim sayfası. Arayüz Start Bootstrap'in "Business Casual" temasına dayanır |
| `ServerManagement/src/main/java/dusukbagimililik/` | Düşük bağımlılık (loose coupling) konusunu anlatan küçük A/B/C sınıfları |
| `BilgisayarLab/` | JSF 2.1 ve PrimeFaces 6.1 ile bilgisayar listesini `p:dataTable` ile gösteren, `p:dock` menülü örnek |

`ServerManagement` içindeki sayfalar `.vek23` uzantılı adreslerle açılır, örneğin `/login.vek23`,
`/anasayfa.vek23`, `/sunucuekle.vek23`.

## Teknolojiler

- Java 8, Maven
- `ServerManagement`: Spring Boot 1.5.6, Spring Security, Spring Data JPA (Hibernate), Thymeleaf, MySQL,
  Lombok 1.16.18, Gson 2.8.9, Bootstrap 4 (beta), jQuery
- `BilgisayarLab`: JSF 2.1.7, PrimeFaces 6.1, Apache POI 3.7, `war` paketleme

## Çalıştırma

### ServerManagement

1. MySQL'de `sunucuyonetimi` adlı bir veritabanı oluşturun. Tablolar `spring.jpa.hibernate.ddl-auto=update`
   ayarıyla ilk açılışta oluşturulur.
2. `ServerManagement/src/main/resources/application.properties` dosyasındaki `KALDIRILDI` yer tutucularının
   yerine kendi veritabanı kullanıcı adınızı ve şifrenizi yazın.
3. Uygulamayı başlatın:

   ```bash
   cd ServerManagement
   mvn spring-boot:run
   ```

4. `http://localhost:8090/login.vek23` adresini açın. Giriş için kullanılan örnek kullanıcılar
   `conf/WebSecurityConfig.java` içinde bellekte tanımlıdır.

### BilgisayarLab

`BilgisayarLab` klasörünü Eclipse'e "Existing Maven Project" olarak alıp bir Tomcat sunucusunda çalıştırın ya da
`mvn package` ile oluşan `war` dosyasını Tomcat'e kopyalayın. Veritabanı gerekmez; liste kod içinde oluşturulur.
