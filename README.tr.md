# 🏨 Otel Rezervasyon Sistemi: tek bir masaüstü uygulamasından oda ayırtın, değiştirin ya da iptal edin

<p>
  <img src="https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaFX-1F6FEB?logo=java&logoColor=white" />
  <img src="https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" />
</p>

**JavaFX** (FXML arayüz), **Maven** ve **MySQL** altyapısıyla yapılmış bir masaüstü **otel rezervasyon
sistemi**. Kullanıcılar kayıt olabilir, giriş yapabilir, odalara ve hizmetlere göz atabilir; çok sayfalı
grafik arayüz üzerinden rezervasyon oluşturabilir, değiştirebilir ya da iptal edebilir.

[English](README.md) · **Türkçe**

## Bu nedir?

Otel odası ayırtmak bir telefon görüşmesi değil, birkaç tıklama sürmeli. Bu masaüstü uygulamasıyla misafir giriş yapar, tarihleri için Standart, Studio ya da King odayı seçer ve daha sonra rezervasyonunu kendisi değiştirebilir ya da iptal edebilir. Uygulama ayrıca yemek menüsü, spor ve spa gibi otel ekstralarını da gösterir. Odalar ve kullanıcılar bir MySQL veritabanında tutulur; hazır SQL betikleri kurulumu bir dakikada yapar.

- **Rezervasyonun tamamı:** ayırtma, değiştirme ve iptal, hepsi tek yerde.
- **Üç oda tipi:** Standart, Studio ve King; her biri kendi tarihleriyle.
- **Hızlı kurulum:** iki SQL betiği kullanıcı ve oda tablolarını örnek verilerle oluşturur.

![Adım adım otel odası rezervasyonu](docs/images/how_it_works_tr.svg)

---

## ✨ Özellikler

- 👤 **Kullanıcı hesapları**: kayıt olma, giriş yapma ve kullanıcıya özel oturum yönetimi
- 🛏️ **Odalar**: müsait odalara ve ayrıntılarına göz atma
- 📅 **Rezervasyonlar**: rezervasyon yapma, değiştirme ve iptal etme
- 🍽️ **Hizmetler**: yemek listesi ve spor/spa hizmetleri
- 🗃️ **MySQL kalıcılığı**: odalar ve kullanıcılar ilişkisel bir veritabanında saklanır
- 🧩 **Özel veri yapıları**: rezervasyon akışında kullanılan bir `MyQueue` uygulaması

---

## 🏗️ Mimari

<details>
<summary>Ayrıntılı mimari</summary>

```mermaid
flowchart TD
    subgraph View["Sunum (JavaFX / FXML)"]
        Login["Login · SignUp"]
        Pages["Odalar · Rezervasyon · İptal · Değiştir · Hizmetler"]
    end

    subgraph Ctrl["Controller'lar (Java)"]
        Logic["Rezervasyon mantığı · MyQueue"]
    end

    subgraph Data["Veri Erişimi"]
        DB["DatabaseConnection (JDBC)"]
    end

    Login --> Logic
    Pages --> Logic
    Logic --> DB
    DB --> MySQL[("MySQL<br/>users · rooms")]
```

</details>

---

## 📁 Proje Yapısı

```text
Otel_Rezervasyon_Sistemi/
├── otel/                          # SQL betikleri
│   ├── otel_rezervasyon_rooms.sql
│   └── otel_rezervasyon_users.sql
└── Otel-Rezervasyon-Sistemi/      # Maven + JavaFX uygulaması
    ├── pom.xml
    └── src/main/
        ├── java/.../otelrezervasyonsistemi/   # Controller'lar ve mantık
        └── resources/.../                     # FXML görünümleri
```

---

## 🗄️ Veritabanı Kurulumu

1. **MySQL**'i kurup başlatın.
2. Veritabanını oluşturup verilen betikleri içe aktarın:

   ```bash
   mysql -u root -p -e "CREATE DATABASE otel_rezervasyon;"
   mysql -u root -p otel_rezervasyon < Otel_Rezervasyon_Sistemi/otel/otel_rezervasyon_users.sql
   mysql -u root -p otel_rezervasyon < Otel_Rezervasyon_Sistemi/otel/otel_rezervasyon_rooms.sql
   ```

3. Veritabanı bilgilerinizi yerel MySQL kurulumunuza göre
   `.../otelrezervasyonsistemi/DatabaseConnection.java` içinde
   (`databaseName`, `databaseUser`, `databasePassword`) güncelleyin.

---

## 🚀 Derleme ve Çalıştırma

```bash
cd Otel_Rezervasyon_Sistemi/Otel-Rezervasyon-Sistemi

# Maven wrapper ile (JavaFX eklentisi)
./mvnw clean javafx:run        # Windows: mvnw.cmd clean javafx:run
```

**JDK 17+** (JavaFX) gerekir. Giriş noktası `Main.java` dosyasıdır.

---

## 🛠️ Teknolojiler

- **Java** + **JavaFX** (FXML tabanlı arayüz)
- **Maven** derleme sistemi (`mvnw` wrapper ile)
- JDBC ile **MySQL** (`com.mysql.cj.jdbc.Driver`)

---

## 📄 Lisans

[MIT Lisansı](LICENSE) ile yayınlanmıştır.
