## PlayerController (PossessableController) – Ne İşe Yarar, Neden Var?

Bu bölümde **APossessableController**’ın ne işe yaradığını, hangi durumda gerekli olduğunu ve neden projeye eklendiğini anlatıyoruz.

---

## Genel Amaç

**PossessableController**, özellikle **PawnPossess** modunda çalışan mount’lar (araç, at vb.) için yazılmış **yardımcı bir PlayerController**’dır.

Temel amacı:

* Driver koltuğuna girildiğinde yapılan **possession** işlemini güvenli şekilde takip etmek
* Oyuncu oyundan çıkarsa / pawn yok olursa:

  * Mount üzerinde “driver koltuğunun” **boşta kalmamasını**
  * Seat state’in **temizlenmesini**
  * Controller–Mount ilişkisini kontrollü şekilde yönetmek

Kısaca:
👉 *“Oyuncu driver iken oyundan çıkarsa sistem bozulmasın”* diye vardır.

Kullanılmazsa ne olur:
 * PossessableController isteğe bağlı kullanabilirsiniz zorunlu kullanılan birşey değildir ama kullanmazsanız özellikle multiplayer oyunlarda eğer bir araç sürücüsüyseniz ve oyundan çıkarsanız aracınız oyundan silinir ama sizin karakteriniz oyunda kalmaya devam edecektir ama kullanırsanız oyundan çıktığınız zaman sizi araçtan atar ve karakterinizi siler

---

## Ne Zaman Gereklidir?

### ✔ GEREKLİ

Eğer:

* **PossessableComponent → Mode = PawnPossess** kullanıyorsan
* Oyuncu bir mount’u (araç, at vb.) **gerçekten sürüyorsa**
* Multiplayer’da “disconnect / leave game” senaryoları varsa

👉 **PossessableController kullanılması önerilir.**

### ❌ GEREKSİZ

Eğer:

* Sadece sandalye, turret gibi şeyler var
* Mode = **AttachOnly**
* Possession hiç değişmiyorsa

👉 Normal PlayerController yeterlidir.

---

## Sistem Nasıl Çalışır?

### 1) Driver koltuğuna girildiğinde

* PossessableComponent, driver seat’e girildiğini algılar.
* Eğer Mode = PawnPossess ise:

  * PlayerController, mount pawn’ını **Possess** eder.
  * Eğer controller tipi **APossessableController** ise:

    * `SetCurrentPossessable()` çağrılır.
    * Controller, şu an hangi mount’u sürdüğünü **biliyor** olur.

---

### 2) Oyuncu oyundan çıkarsa (PawnLeavingGame)

`APossessableController::PawnLeavingGame()` override edilmiştir.

Bu fonksiyon şunları yapar:

1. Eğer controller bir pawn’a sahipse
2. Ve hâlâ bir mount’a bağlıysa (`CurrentPossessable` doluysa):

   * **Driver seat otomatik olarak exit edilir**
   * Yani:

     * Occupants array temizlenir
     * Driver koltuğu boşaltılır
     * Diğer client’lar için state doğru kalır

Bu, şu bug’ı önler:

> “Oyuncu DC oldu ama araç hâlâ sürülüyor gibi görünüyor”

---

### 3) Pawn yok edilsin mi? (bDestroyPawnOnLeave)

`PossessableController` içinde şu ayar vardır:

```cpp
bDestroyPawnOnLeave
```

#### true (varsayılan)

* Unreal Engine’in default davranışı çalışır
* Pawn cleanup + destroy yapılır

#### false

* Pawn **destroy edilmez**
* Controller pawn’dan ayrılır (`UnPossess`)
* Pawn sahnede kalır

Bu şu senaryolar için faydalıdır:

* Oyuncu DC olunca karakterinin **donup kalması**
* AI devralması
* Spectator sistemleri

---

## Blueprint Tarafında Kurulum

### 1) PlayerController’ı değiştir

* Project Settings → Maps & Modes
* **Player Controller Class**:

  * `BP_PossessableController` (APossessableController’dan türetilmiş)

Ya da GameMode içinde:

* `PlayerControllerClass` olarak ayarla.

---

### 2) Ekstra Blueprint işi var mı?

Hayır.
Bu controller **tamamen otomatik** çalışır.

* Manuel node çağırman gerekmez
* Enter / Exit logic’iyle doğrudan uğraşmaz
* Sadece **edge-case cleanup** için vardır

---

## Özet (Kısa Kısa)

* **APossessableController**, PawnPossess modunun güvenlik kemeridir
* Oyuncu mount sürerken oyundan çıkarsa:

  * Driver koltuğunu otomatik boşaltır
  * Seat state’in bozulmasını engeller
* AttachOnly modunda şart değildir
* Multiplayer projelerde **şiddetle önerilir**