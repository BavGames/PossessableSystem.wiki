## Installation – Player (Karakter Kurulumu)

Bu bölümde oyuncu karakterine **Possessable System**’i ekliyoruz. Sadece gerekli component’leri ekleyip, blueprint tarafında çağırabileceğimiz node’ları hazır hale getireceğiz.

## 1) Karakter Blueprint’ini aç

1. Content Browser’dan **Player Character Blueprint**’ini bul (ör: `BP_PlayerCharacter`).
2. Üzerine çift tıkla ve aç.

## 2) CharacterSeatHandler component’ini ekle

1. Sol tarafta **Components** paneline gel.
2. **Add** butonuna bas.
3. Arama yerine: **CharacterSeatHandler** yaz.
4. Çıkan component’i seçip karaktere ekle.

<img width="800" height="274" alt="image" src="https://github.com/user-attachments/assets/58e36a69-4430-42e2-94f4-19f14d53f996" />

> Bu component; karakterin “oturdu mu / hangi mount’ta / hangi seat’te” bilgisini tutar ve çıkış/seat change gibi işlemlerde yardımcı olur.

## 3) Karaktere BPI_SeatLink Interfaces ekle

1. Karakterin Class Settings Bölümüne gir
2. Implemented Interfaces Interfaces bölümünden **Add** butonuna bas.
3. Arama yerine: **BPI_SeatLink** yaz.
4. Çıkan Interfaces’i seçip karaktere ekle.

<img width="800" height="277" alt="image" src="https://github.com/user-attachments/assets/6ed72131-d6d0-4733-ac5e-673056edb369" />

> Bu Interfaces; karakterin içindeki CharacterSeatHandler componenti çağırma işlemlerinde yardımcı olur.

## 4) Karaktere eklediğimiz Interfaces ayarlama

Karaktere eklediğimiz BPI_SeatLink Interfaces sayesinde karakterimizin fonksiyonlar bölümünün altında Interfaces Kategorisine Yeni bir fonksiyon eklenecek **Get Seat Link** bu fonksiyonu açıp CharacterSeatHandler componenti bağlayınız

<img width="800" height="268" alt="image" src="https://github.com/user-attachments/assets/9ac0252a-259a-498d-8325-7466c03256fc" />

## 5) Dişardan gelen hasarı ayarlama

Eğer karakteriniz bir aktöre bindiğinde hasar alacaksa CharacterSeatHandler componentin detaylar bölümünden BulletCollisionu merminizin çarpıştığı collision kanalı seçebilirsiniz

<img width="800" height="388" alt="image" src="https://github.com/user-attachments/assets/2927acf2-1fee-4844-abe2-d0519c82c37a" />

## 6) Karakter tarafında kullanacağın hazır node’lar

Artık karakter blueprint’inde şu node’ları kullanabilirsin:

* **Is Seated**
  Karakter şu an bir mount üzerinde mi?
* **Request Exit**
  Oturuyorsa çıkış ister.

  * `bSkipExitExtras` = true yaparsan “quick exit” mantığına gider.
* **Change Seat**
  Aynı mount içindeki başka bir koltuğa geçmek için kullanılır.

  * Input: `TargetSeatId` (ör: `Driver`, `P1`, `P2`)

## 7) Önerilen basit kullanım (Input ile)

Karakter blueprint’inde (Event Graph):

#### “E” tuşu = Çık

1. `InputAction Interact (E)` gibi bir input event ekle.
2. `CharacterSeatHandler` referansından **Is Seated** çağır.
3. True ise → **Request Exit** çağır.

#### “1 / 2” tuşu = Koltuk değiştir

1. Örn: `1` basılınca → **Change Seat** (TargetSeatId: `"Driver"`)
2. Örn: `2` basılınca → **Change Seat** (TargetSeatId: `"P1"`)

> Not: `TargetSeatId` değerleri, mount üzerindeki seat component’lerinin `SeatId` alanıyla aynı olmalı.

---