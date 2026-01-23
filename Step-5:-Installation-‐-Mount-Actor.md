## Installation – Mount Actor

Bu bölümde mount (araç/at/sandalye vb.) blueprint’ini **tam kuruyoruz**: seat’ler, seat point’ler, enter/exit animasyonları, notify isimleri, MoveComponentTo akışı ve PawnPossess (driver possess) ayarları.

---

# 1) Mount Blueprint’ini hazırla

1. Content Browser’dan mount blueprint’ini aç
   Ör: `BP_Car`, `BP_Horse`, `BP_Chair`
2. Blueprint türü:

   * **Sandalye / turret** gibi şeyler için: **Actor** yeterli.
   * **Araç / at** gibi sürülecek şeyler için: **_Pawn_, _Character_ ve _Wheeled Vehicle Pawn_** önerilir (PawnPossess mode).



# 2) PossessableComponent ekle

1. **Components** paneli → **Add**
2. Ara: **Possessable Component**
3. Ekleyin.

<img width="800" height="413" alt="image" src="https://github.com/user-attachments/assets/f2117da4-a06e-43c4-821e-e341f82ac1e5" />

### 2.1) PossessableComponent temel ayarları (Details)

* **Mode**

  * `Attach Only`
    Sadece attach/detach (sandalye, turret, sabit mount)
  * `Pawn Possess`
    Driver koltuğuna girince controller mount pawn’ını possess eder (araç gibi)

* **Auto Pick Seat If None**: ✔ (önerilir)
  SeatId verilmezse boş seat seçer.

* **Skip Enter Montage While Moving**: ✔ (önerilir)

* **Skip Enter Montage Speed**: örn `150`

> Not: Mount hızlı gidiyorsa enter/exit montage’ları skip edilebilir. Bu durumda sistem “direkt attach/exit” yapar.

<img width="800" height="345" alt="image" src="https://github.com/user-attachments/assets/341ac3e6-5dc5-400a-9e67-d3fbbfcf5f26" />


---

# 3) Seat (Koltuk) component’lerini ekle

Her koltuk için 1 adet **PossessableSeatComponent** ekle.

1. **Components → Add**
2. Ara: **PossessableSeatComponent**
3. Örn isimler:

   * `Seat_Driver`
   * `Seat_P1`
   * `Seat_P2`

<img width="800" height="278" alt="image" src="https://github.com/user-attachments/assets/3cf769da-d7a8-4fa0-800c-5512641d28e9" />

---

# 4) Seat Point (Oturma noktası) ekle ve konumlandır

> **NOT:** Seat Point eklemek **zorunlu değil**.
> Seat Point kullanmazsanız, karakter **seat component’in kendisine** attach olur ve **seat component’in konumu + yönü (rotation)** baz alınır.
> Eğer seat component’in yönü animasyonla uyuşmuyorsa (karakter yanlış yöne bakıyorsa), **Seat Point ekleyip istediğiniz yönü/rotasyonu** ayrı bir arrow üzerinden belirleyebilirsiniz.
> Eğer enter ve exit animasyonları kullanmayacaksanız PossessablePoint kullanmayınız.
> PossessablePoint özellikle root motion animasyonlar için geliştirildi move kapalı iken kullanmanız daha sağlıklı olacaktır

Her seat component’in altına bir **PossessablePoint** eklemek önerilir.

1. `Seat_Driver` seçili iken → **Add** → **PossessablePoint**
2. Bu arrow’u:

   * Karakterin oturacağı “tam noktaya” taşı
   * Karakterin bakmasını istediğin yöne çevir (arrow yönü)

> Kod tarafı: Seat component `BeginPlay`’de child component’ler içinden ilk `PossessablePoint`’i bulup `SeatPoint` olarak cache’ler. Child olarak eklersen otomatik tanır.

<img width="800" height="328" alt="image" src="https://github.com/user-attachments/assets/0a1e405a-8a92-4f6d-b885-0202a7e403c1" />

---

# 5) Seat temel ayarları (her koltukta yapılacak)

Her `PossessableSeatComponent` için Details panel:

### 5.1) SeatId (çok önemli)

<img width="268" height="27" alt="image" src="https://github.com/user-attachments/assets/0f458cb4-bba9-4ed6-9eb7-7c6e3d0e5fca" />

* `SeatId` ver:

  * Driver: `Driver`
  * Yolcu: `P1`, `P2` …

> Sistem seat’leri **SeatId’ye göre deterministik sıralıyor**, networkte “index karışmasın” diye SeatId öneriliyor.

### 5.2) Driver koltuğu

Driver olacak seat’te:

* **bIsDriverSeat**: ✔

<img width="268" height="30" alt="image" src="https://github.com/user-attachments/assets/0013b2b7-6534-438e-b935-61832013b0cf" />

### 5.3) Silah izni (opsiyonel)

* **bCanUseWeapons**: gerekliyse ✔

<img width="268" height="29" alt="image" src="https://github.com/user-attachments/assets/254c669c-e9e3-4e37-8c14-24beb9348f86" />


### 5.4) Character görünürlük ve scale (opsiyonel)

* **bHideCharacterOnSeat**: oturunca karakter gizlensin mi?

<img width="268" height="57" alt="image" src="https://github.com/user-attachments/assets/70e43f74-e130-442f-9d8d-6700a0a78f27" />

* **bOverrideCharacterScale** + **CharacterScaleOverride**: oturunca scale değişsin mi?

<img width="268" height="54" alt="image" src="https://github.com/user-attachments/assets/d632d421-9ec9-466d-a229-98db175ca071" />

> Sistem scale’ı cache’liyor, exit’te geri restore ediyor.

---

# 6) Exit (İniş) ayarları (tam)

Seat Details → **Seat|Exit**:

### 6.1) ExitDirection

* **Default (Same Location)**
  Exit’te karakteri teleport etmez, olduğu yerde bırakır.
* **Right / Left / Front / Back**
  Seat yönüne göre offset ile indirir.
* **Point Component**
  Eğer seat altında “iniş point” gibi ayrı bir point kullanıyorsan onu baz alır (kod, `GetPointComponent`/`ComputeExitLocation` üzerinden).

<img width="268" height="169" alt="image" src="https://github.com/user-attachments/assets/149aef24-89ad-4fe0-9c29-a3165ed80751" />

### 6.2) ExitOffsetDistance

* Right/Left/Front/Back seçtiysen mesafe: örn `150`

> Öneri: Araç gibi şeylerde genelde `Right` + `150–250` iyi olur.
> Yada exit animasyonunuz varsa animasyona uygun bir point mesafesi ekleyebilirsiniz

<img width="268" height="84" alt="image" src="https://github.com/user-attachments/assets/123daf14-f5e4-48fe-bb35-2bec2641b211" />

---

# 7) Animasyon Sistemi (Enter/Exit Montaj + Notify)

Buradan sonrası “animasyonlu” kurulum. Animasyon istemiyorsan Enter/Exit montajlarını boş bırakıp geçebilirsin.

## 7.1) Montajları ata

Seat Details → **Seat|Animation**:

* **EnterMontage**: normal giriş montajı
* **EnterMontage_Quick**: hızlı giriş (opsiyonel)
* **ExitMontage**: normal çıkış
* **ExitMontage_Quick**: hızlı çıkış (opsiyonel)

<img width="600" height="261" alt="image" src="https://github.com/user-attachments/assets/1c27746a-5657-4136-9d65-a910f9b7c2f0" />

### Quick kuralı (önemli)

* Quick istenirse ama `EnterMontage_Quick` **boşsa** → sistem animasyon oynamadan **direkt attach** eder.
* Exit’te de benzer: quick montage boşsa → direkt exit.
* Skip Entry Extras = True Active Quick

<img width="600" height="215" alt="image" src="https://github.com/user-attachments/assets/f96ce3a4-1ccb-41a2-b695-9e8a6fa992e8" />

## 7.2) Notify ile attach/detach kontrolü

Seat Details:

* **bUseNotifyForAttach** (varsayılan true)
* **bUseNotifyForDetach** (varsayılan true)

Bu true ise montajın içine notify koyman gerekir.

### Notify isimleri (Aynı olmalı)

Seat Details’te şu isimler var ve montajda aynı isimlerle notify ekleyeceksin:

* **AttachNotifyName**: `SeatAttach`
* **DetachNotifyName**: `SeatDetach`
* **EnterLoopNotifyName**: `AnimInstanceLoop`

> Kod akışı:

* `SeatAttach` geldiğinde sistem “enter finalize” + (PawnPossess ise driver possess) yapıyor.
* `SeatDetach` geldiğinde exit gerçekleşiyor.
* `AnimInstanceLoop` geldiğinde handler `bSeatFullyEntered = true` yapıyor (enter tamam flag).
* `AnimInstanceLoop` enter montage varsa animasyonun ortalarına ekleyebilirsiniz

<img width="600" height="139" alt="image" src="https://github.com/user-attachments/assets/188e6acb-7237-49d9-950e-08751ddc8cc4" />

---

# 8) MoveComponentTo (Enter/Exit sırasında kaydırma) — Tam Kurulum

Bu özellik: karakteri seat’e “snap” yerine animasyon sırasında capsule’ı MoveComponentTo ile yumuşak şekilde taşır.

> Eğer animasyonunuz root motion desteklemiyorsa kullanabilirsiniz ama animasyonunuz root motion kullanıyorsa MoveComponentToları kapatmanızı öneririz

<img width="600" height="406" alt="image" src="https://github.com/user-attachments/assets/20e6ad0f-1bb9-4ae0-ba83-1dc1c78c85fa" />

## 8.1) Enter sırasında MoveTo (Attach)

Seat Details → **Seat|MoveTo|Enter**

* **bUseMoveComponentToAttach**: ✔ aç
* **AttachMoveToNotifyName**: `AttachSeatMoveTo` (varsayılan)
* **AttachMoveOverTime**: örn `0.25`
* **bAttachEaseIn / bAttachEaseOut**: genelde ✔
* **bAttachForceShortestRotationPath**: genelde ✔

### Montajda yapılacaklar (Enter Montage)

EnterMontage timeline’ında:

1. Karakter seat’e yaklaşacağı anda: **AnimNotify** ekle

   * adı: `AttachSeatMoveTo`
2. Tam oturma/bağlanma anında: **AnimNotify** ekle

   * adı: `SeatAttach`
3. Oturuş loop’a geçtiği an: **AnimNotify** ekle

   * adı: `AnimInstanceLoop`

> Enter akışında şu olur:

* `AttachSeatMoveTo` → capsule MoveComponentTo ile seat origin’e yaklaşır
* `SeatAttach` → MoveTo stop edilir, karakter snaplenir, state Locked olur, driver ise possess olur
* `AnimInstanceLoop` → “fully entered” flag

<img width="600" height="421" alt="Group 77" src="https://github.com/user-attachments/assets/75bb23a3-bbb9-4956-8712-c079163b1354" />

## 8.2) Exit sırasında MoveTo (Detach)

Seat Details → **Seat|MoveTo|Exit**

* **bUseMoveComponentToDetach**: ✔ aç
* **DetachMoveToNotifyName**: `DetachSeatMoveTo` (varsayılan)
* **DetachMoveOverTime**: örn `0.25`
* **bDetachEaseIn / bDetachEaseOut**: genelde ✔
* **bDetachForceShortestRotationPath**: genelde ✔

### Montajda yapılacaklar (Exit Montage)

ExitMontage timeline’ında:

1. Karakter kalkıp “iniş noktasına doğru kayacağı” an: notify

   * adı: `DetachSeatMoveTo`
2. Tam ayrılacağı an: notify

   * adı: `SeatDetach`

> Exit akışında:

* `DetachSeatMoveTo` → capsule seat space’te exit offset konumuna MoveComponentTo
* `SeatDetach` → MoveTo stop + Exit_Server

<img width="600" height="356" alt="Group 78" src="https://github.com/user-attachments/assets/4085ca80-5b80-4a72-822e-e5d6d3d65123" />

---

# 9) Notify kaçarsa ne olur? (Fail-safe)

Sistem notify’lar gelmezse “kilitli kalmasın” diye fallback timer kullanıyor:

* Enter montage oynuyorsa ama `SeatAttach` notify gelmezse → montage süresi + küçük delay sonrası **FinalizeEnter_Fallback** çalışır.
* Exit montage oynuyorsa ama `SeatDetach` notify gelmezse → montage süresi sonunda timer ile **Exit_Server** tetiklenir.

> Yani notify koymayı unutursan bazen “geç de olsa” toparlar ama doğru davranış için notify’ları koyman şart.

---

# 10) PawnPossess modu (Driver seat sürüş)

Eğer PossessableComponent → **Mode = PawnPossess** ise:

* Driver seat’e girince:

  * Character’ın controller’ı mount pawn’ını possess eder.
  * `APossessableController` kullanıyorsan controller “CurrentPossessable” referansını setler.

### Gereken şey:

* Mount blueprint’i **Pawn** olmalı (Actor değil).
* Driver seat’in **bIsDriverSeat** açık olmalı.

> Not: Notify ile attach yapıyorsan possess işlemi `SeatAttach` anında olur.
> Animasyon yoksa (direkt attach) possess işlemi hemen yapılır.

---

# 11) OnSeatEvent (Opsiyonel Blueprint Event)

PossessableComponent üzerinde:

* **OnSeatEvent** event’ine bind olabilirsin.

Özellikle:

* `SendEnterPressedEvent()` çağrıldığında eventName `"EnterPressed"` olarak broadcast edilir.
* `OnSeatEvent` Animasyon içindeki Notifyleri dinler ve notify name seat id olarak blueprinte yollar

Bu sistemle:

* “E’ye basıldı, mount bunu yakalasın, UI açsın” gibi şeyler yapılabilir.
* Enter exit animasyonun içine opendoor closedoor gibi notifyler ekleyip oyuncu arabadan inince animasyonla beraber kapısını açabilirsin 
> Moduler olduğu için aklına nasıl bir fikir geliyorsa öyle yazabilirsin 

<img width="600" height="207" alt="image" src="https://github.com/user-attachments/assets/6482945b-7136-4302-a3c3-8418f8f952fe" />

---

# 12) Hızlı kontrol listesi (tam)

Mount actor blueprint’inde:

✅ **PossessableComponent** eklendi
✅ Seat sayısı kadar **PossessableSeatComponent** eklendi
✅ Her seat’e **SeatId** verildi (Driver, P1, P2…)
✅ Driver seat’te **bIsDriverSeat** açık
✅ Her seat’in altına **PossessablePoint** eklendi ve doğru konum/rotasyonda
✅ Animasyon kullanılıyorsa:

* EnterMontage / ExitMontage atandı
* Notify isimleri montajda birebir aynı:

  * `SeatAttach`
  * `SeatDetach`
  * `AnimInstanceLoop`
  * (MoveTo varsa) `AttachSeatMoveTo` / `DetachSeatMoveTo`

---