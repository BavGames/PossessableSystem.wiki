## Installation ‐ Hand

**Bu sistemde Hand kurulumu nedir?**

Hand kurulumu ellerinizin bindiği actörde belirlediğiniz konumlara bağlanmasını sağlar **Step 4: Installation ‐ Player AnimBP** sayfasında bunun animasyon için kurulumunu sağladık şimdi bindiğimiz actörde bunun kurulumunu yapacağız

<img width="800" height="292" alt="image" src="https://github.com/user-attachments/assets/8d467ba9-fdbe-4978-a263-8148c8858b62" />

## Installation

Kurulumu yapacağımız actörün Blueprin sınıfını açıyoruz ve üst menüden Class Settings butonuna basıyoruz Interfaces bölümünden add butonuna basıp arama yerine BPI_AnimBoneSettings yazıyoruz ve çıkan Interfacesi seçiyoruz

<img width="800" height="198" alt="image" src="https://github.com/user-attachments/assets/fc1a33f6-401c-4e5f-8865-de16452980f4" />

BPI_AnimBoneSettings ekledikten sonra Interces bölümüne Get Bone Settings diye bir fonksiyon eklenecek bu fonksiyonu açıyoruz

<img width="800" height="222" alt="image" src="https://github.com/user-attachments/assets/bcdd24ee-4851-4c93-949d-dfa34ea2e715" />

Get Bone Settings fonksiyonu bir array çıkışına sahip şimdi bu array çıkışına make array fonksiyonunu çağırıyoruz

<img width="800" height="383" alt="image" src="https://github.com/user-attachments/assets/8e256507-c6b1-495e-8dc9-b873e54900f3" />

Çağırdığımız make array fonksiyonunda kaç tane koltukta el ayarı kullanacaksa add pin butonuna basıp o kadar veri ekliyoruz benim kullandığım araçta 2 tane koltuk olduğu için 2 tane ekledim

<img width="800" height="212" alt="image" src="https://github.com/user-attachments/assets/1b4e619e-296d-48bc-a3c0-a685ba792735" />

Şimdi yukarda gördüğünüz [0] ile [1] indexi koltklara atayacağımız indexler

Daha önce eklediğimiz PossessableSeatComponentleri seçip IK Ayarlarını açıyoruz ve make arraydaki hangi index bu seate ait olacaksa oraya onun indexini yazıyoruz -1 kapalı demek

Bu resimde Make Array [0] indexi bu koltukta kullanılacak

<img width="800" height="190" alt="image" src="https://github.com/user-attachments/assets/b8d85a5f-e83d-4105-8af9-dc0e2de7e1c7" />

Şimdi make arraydaki bu indexleri Split Struct Pin diyerek açalım ve hangi eller bağlanacaksa onları true olarak işaretleyelim her iki elde bağlanacaksa her iki elide true olarak işaretleyebilirsiniz

<img width="800" height="320" alt="image" src="https://github.com/user-attachments/assets/30b6b061-1a14-4d9f-98e9-e75d89578c3a" />

Son olarak benim araba için yaptığım örnek bağlantı böyle burda bir kaç bollean eklediğim görünüyor araç içindeyken kornaya basma aracın başka yerlerini tutma gibi modüler işlemler için kullanıyorum siz istediğiniz gibi bunu ayarlayabilirsiniz

<img width="800" height="577" alt="image" src="https://github.com/user-attachments/assets/45ef84ff-d6d9-4ffc-bb6d-4893c135aa8b" />

> Ayrıca bütün bu işlemler örnek projede mevcut isterseniz örnek projeyi indirip kodları kopyalarsınız isterseniz bakıp nasıl yapıldığını görebilirsiniz