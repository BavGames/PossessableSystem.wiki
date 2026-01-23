## Installation – Player AnimBP (Animasyon Blueprint Karakter Kurulumu)

Bu bölümde oyuncunun Animasyon Blueprintine **Possessable System**’i ekliyoruz. Sadece gerekli component’leri ekleyip, blueprint tarafında çağırabileceğimiz node’ları hazır hale getireceğiz.

### 1) Karakterin Animasyon Blueprint’ini aç

1. Content Browser’dan **Player Animasyon Blueprint**’ini bul (ör: `ABP_Manny`).
2. Üzerine çift tıkla ve aç.

### 2) Animasyon blueprintin Event Blueprint Begin Play eventinden `Character Seat Handler` Componenti çağırıp bir değişkene kaydedelim

1. AnimBP Event Graph Paneline Sağ Tıklayın
2. Arama Bölümüne `Blueprint Begin Play` yazın ve çıkan eventi seçin
3. Karakterimizin referansını get edin ve Get Seat Link (Message) fonkiyonunu çağırın
4. Get Seat Link (Message) fonkiyonundan Seat Link Çıkışına sağ tıklayıp Promote To Variable Seçeneğine Tıklayın 
5. Son olarak aşağıdaki resimdeki gibi görünmeli

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/7064b8e0-731e-4c7b-8225-fdc0a98aa95f" />


> Artık Animasyon blueprintimize seat handleri ekledik

### 3) Seat Handler tarafında kullanacağın hazır node’lar

Artık AnimBP blueprint’inde şu node’ları kullanabilirsin:

* **Seat Fully Entered**
  Karakter şu an bir mount üzerinde mi?
* **Current Use Two HandIK**
  Karakterimizin Kolları Bindiğimiz aktörün herhangi bir yerine bağlanacakmı?

* **Two HandIK Index**
  Karakterimizin Kollarının bağlanacağı Koltuğa ait index

### 4) Önerilen basit kullanım

İlk başta karakterimizin bir koltuğa oturup oturmadığına dair bilgisini AnimBP içinde saklamamız gerekiyor bunun içinde `Evet Blueprint Update Animation` eventine Seat Handlerden `SeatFullyEntered` booleanını çağırıp kaydedelim aşağıdaki gibi görünmeli

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/196fe2a4-b6d2-466e-916a-13118607ad4e" />


> Artık Animasyon blueprintimiz Bir aktöre oturup oturmadığımızı bilecek

### 5) AnimBP Bone Ayarları (İsteğe bağlı)

Şimdi Karakterimizin kolları bindiğimiz actörün bir yerlerine bağlanacaksa bunun ile ilgili değişkenleri animasyon bluerintine tanımlamamız gerekecek öncelikler `BoneSettings` adında bir fonsiyon oluşturalım ve aşağıdaki görseldeki gibi değişkenlerimizi çağıralım 

<img width="800" height="392" alt="image" src="https://github.com/user-attachments/assets/dd17b242-1963-400a-87c9-a41eae656a4c" />

Kurduğumuz bu fonksiyonu `SeatFullyEntered` değişkeninin set edildiği kısma bağlayalım aşağıdaki görselde olduğu gibi  

<img width="800" height="237" alt="image" src="https://github.com/user-attachments/assets/3097def3-578f-4206-a844-d08775cad64f" />

### 6) Animasyon Layer

Şimdi Karakterimizin kollarını ayarlamak için bir Animasyon Layer ekleyelim ismi önemli olmasada biz `IK_Possesable_Layer` ismini verdik

Şimdi IK_Possesable_Layer fonksiyonuna girelim ve detaylar panelinden Yeni bir input ekleyelim

<img width="800" height="308" alt="image" src="https://github.com/user-attachments/assets/b3b73589-52c3-400d-9652-2faf36c2c2e7" />

Şimdi eklediğimiz inputu daha sonra çağırmak için cacheye ekleyelim

<img width="800" height="294" alt="image" src="https://github.com/user-attachments/assets/381b7637-8802-4087-8b60-6a945b3bbf3f" />

Bu işlem gereksiz kullanımlar için performansı düşürebilir bu yüzden kullanılmadığında kapatmak için Outputa bir Blend Poses by bool bağlayalım ve seat handlerden `UseTwoHandIK` ile kontrol edelim

<img width="800" height="817" alt="image" src="https://github.com/user-attachments/assets/dec147ce-9497-44e1-a0de-d7998cc74f05" />

Şimdi blend posses by boolun false girişine daha önce eklediğimiz BoneConnector Nodunu çağıralım

<img width="800" height="407" alt="image" src="https://github.com/user-attachments/assets/332d18f7-3315-49fd-b3b4-f51f943ebdd9" />

Burdaki amaç eğer bir koltuğa binmemişsek veya bindiğimiz koltukta Kolları bir yere bağladığımız sistem o koltuk için çalışmayacaksa boşuna işlem yapmasın diye boş veri yolluyoruz bu işlem yükünü hafifletecektir

Şimdi Blend poses by boolun true girişini ayarlayalım 

Two Bone IK ve Transform (Modify) Bone fonksiyonlarını çağıralım çağırdığımız bu fonksiyonları blend poses by bool true girişine bağlayalım

<img width="800" height="332" alt="image" src="https://github.com/user-attachments/assets/027565bd-7117-4cd7-adb2-0d5d973f169f" />

Şimdi Two Bone IK ve Transform (Modify) Bone Ayarlarını Details penceresinden aşağıdaki gibi ayarlayalım


<img width="800" height="726" alt="Frame 75" src="https://github.com/user-attachments/assets/1ae682e5-c327-4e63-abde-f9a1524d5090" />

Bu Sağ El içindi Şimdi Two Bone IK ve Transform (Modify) Bone Fonksiyonlarını çoğaltıp Sol el içinde Aynı şeyleri yapın ve Son Hali böyle görünecek

<img width="800" height="428" alt="image" src="https://github.com/user-attachments/assets/7334058a-8ca9-4840-a175-181e62b4f656" />

Şimdi bu fonksiyonlara Daha önce `BoneSettings` fonksiyonundan ayarladığımız Transformları verelim aşağıdaki gibi 

<img width="800" height="522" alt="image" src="https://github.com/user-attachments/assets/1fa5ba3e-b6aa-4ade-a6d9-d89bde0f31e7" />

### 7) Animasyon Linked

Animasyon blueprint için son aşamaya geldik şimdi bu kurduğumuz fonksiyonları tek tek işleyelim

AnimGraph Paneline girelim Ekranın boş bir yerine sağ tıklayıp arama yerine `ABP_Anim_Graph_Mount` yazalım ve çıkan ABP_Anim_Graph_Mount fonksiyonunu seçelim

<img width="800" height="455" alt="image" src="https://github.com/user-attachments/assets/a239d00a-1936-4645-a928-8928304a679b" />


Şimdi eklediğimiz bu `ABP_Anim_Graph_Mount` fonksiyonunu seçip detaylar penceresinden `SeatLink` için `Expose As Pin` seçeneğini işaretleyelim

<img width="800" height="230" alt="image" src="https://github.com/user-attachments/assets/0bdc4016-2fb8-41ad-b934-96c12a8a41b3" />

Şimdi `ABP_Anim_Graph_Mount` ve `IK_Possesable_Layer` fonksiyonlarını birleştirelim ve cacheye dahil edelim

Böyle görünecek:

<img width="800" height="171" alt="image" src="https://github.com/user-attachments/assets/e2ca2803-7744-42a6-a584-145b6065590b" />

Son olarak Output Pose Bağlantısına `Blend Poses by bool` bağlayarak yaptığımız işlemleri bağlayalım burda daha sonra Animasyon montage kullanacağımız için montagelerde kullanılacak slot ismini Slot 'DefaultSlot' `Blend Poses by bool` sonrasına bağlamanız gerekiyor siz hangisini kullanıyorsanız onu bağlayabilirsiniz

<img width="800" height="211" alt="image" src="https://github.com/user-attachments/assets/5de75ea3-2c3e-47d8-859e-c9bdb76d5e89" />

Bütün kodların son ve örnek hali 

<img width="800" height="260" alt="image" src="https://github.com/user-attachments/assets/01055072-3143-44a6-97bb-c6a6ab313ee5" />


> Ayrıca bütün bu işlemler örnek projede mevcut istersenizörnek projeyi indirip kodları kopyalarsınız isterseniz bakıp nasıl yapıldığını görebilirsiniz