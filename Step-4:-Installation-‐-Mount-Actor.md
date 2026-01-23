## Installation – Mount Actor

Bu bölümde **binilebilir / oturulabilir objeyi** (araç, at, sandalye, turret vb.) kuruyoruz. Amaç: actor’ü “possessable” hale getirmek ve koltuklarını tanımlamak.

---

### 1) Mount olacak Actor Blueprint’ini aç

1. Content Browser’dan mount olarak kullanacağın blueprint’i aç
   (örnek: `BP_Car`, `BP_Horse`, `BP_Chair`).
2. Blueprint **Actor** ya da **Pawn** olabilir.

---

### 2) PossessableComponent ekle

1. Sol tarafta **Components** paneline gel.
2. **Add** butonuna bas.
3. Arama yerine **PossessableComponent** yaz.
4. Component’i actor’e ekle.

> Bu component tüm enter / exit / seat change / replication mantığını yönetir.

---

### 3) PossessableComponent ayarları (çok basit)

Details panelinden:

* **Mode**

  * `Attach Only`
    Sadece oturur, possession değişmez (chair, turret vb.)
  * `Pawn Possess`
    Driver koltuğuna geçince mount pawn’ı possess eder (araç, at vb.)

* **Auto Pick Seat If None** → ✔ Açık bırakılabilir
  SeatId verilmezse ilk boş koltuğu seçer.

* **Skip Enter Montage While Moving** → ✔ Önerilir
  Mount hızlı hareket ediyorsa animasyonu atlar.

---

### 4) Seat (Koltuk) component ekle

Her koltuk için **ayrı ayrı** bir component eklenir.

1. **Components → Add**
2. Arama: **PossessableSeatComponent**
3. Ekledikten sonra isimlendirme önerisi:

   * `Seat_Driver`
   * `Seat_P1`
   * `Seat_P2`

---

### 5) Seat temel ayarları

Her **PossessableSeatComponent** için:

#### a) SeatId

* `SeatId` alanını doldur:

  * Driver koltuğu için → `Driver`
  * Yolcu koltuğu için → `P1`, `P2` gibi
* **Önerilir**: Hepsine unique bir SeatId ver.

#### b) Driver koltuğu

* Driver olacak koltukta:

  * **Is Driver Seat** → ✔ Açık

> PawnPossess modunda sadece bu koltuk possession yapar.

#### c) Weapon izni

* **Can Use Weapons**

  * Otururken silah kullanılacaksa ✔

---

### 6) Seat Point (Oturma noktası) ekle

Karakterin tam olarak nereye oturacağını belirler.

1. Seat component’i seç.
2. **Add → PossessablePoint**
3. Bu arrow’ı karakterin oturacağı yere taşı.
4. Rotasyonu, karakterin bakmasını istediğin yöne çevir.

> Eğer eklemezsen, seat component’in kendisi kullanılır.

---

### 7) Exit (İniş) ayarları – basit kullanım

Seat component içinde:

* **Exit Direction**

  * `Default` → Aynı yerde bırakır
  * `Right / Left / Front / Back` → Offset ile indirir
  * `Point Component` → Bir PossessablePoint kullanır

* **Exit Offset Distance**

  * Örn: `150`

> En basit kurulum için:
> **Exit Direction = Right**, **150** yeterlidir.

---

### 8) Animasyon kullanmıyorsan (en basit hali)

Animasyon istemiyorsan:

* `EnterMontage` → boş bırak
* `ExitMontage` → boş bırak

Bu durumda:

* Karakter **direkt attach** olur
* Notify, MoveTo vs. gerekmez

---

### 9) Animasyon kullanacaksan (özet)

* `EnterMontage` / `ExitMontage` atanır
* Notify isimleri:

  * **SeatAttach**
  * **SeatDetach**
* (İstersen MoveComponentTo ayarları açılır)

> Detaylı animasyon anlatımı ayrı bölümde yapılabilir.

---

### 10) Test kontrol listesi

* Mount actor’de **PossessableComponent** var mı?
* En az 1 tane **PossessableSeatComponent** var mı?
* SeatId’ler dolu mu?
* Driver seat işaretli mi?
* Player karakterinde **CharacterSeatHandler** var mı?