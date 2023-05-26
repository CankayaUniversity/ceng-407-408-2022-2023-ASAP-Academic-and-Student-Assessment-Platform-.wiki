
# 1) System Requirements
User must use windows.
# 2) Sign Up & Login Page
İki tür kullanıcı hesabımız var. Birincisi adminler için olan hesaplar, diğeri de öğretmenler. Kullanıcı bilgileri daha önceden sisteme işlenmiş olacak ve admin tarafından öğretmenlere giriş yapabilmeleri için hesap bilgileri verilecektir.

# 3) Main Page
Kullanıcı başarılı bir şekilde giriş yaptıktan sonra böyle bir pencere görecektir. Buradan giriliş yapılmış hesap türüne göre kullanıcı farklı seçenekler görecektir.
 
![Main Page](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/e9e75cf4-480a-436a-a3d0-d50c6abbd0a3)

## A)	User Panel (Teacher Panel)
Kullanıcı user panel sayfasını açtığında aşağıdaki sayfayı görecektir. Başarılı bir giriş yapmış tüm öğretmenler bu sayfayı görebilir.  Bu panel 6 başlık altında incelenebilir. Bunlar aşağıdaki görselde gösterilmiştir.
 
![User Page](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/f6e82438-733d-4b98-83f5-da1ec5471d4c)


###  A1) Generate Excel
Bu bölmeye tıkladığınız zaman size belli bir ders kaydını çıkarabilmek için gerekli bilgiler sorulacaktır. Bunlar “Select a Course”,”Midterm Count”,”Homework Count”,”Lab Count”,”Quiz Count”,”Project Count”, “DÇ Count”. 
 
![Generate Excel](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/571db8aa-136f-46fe-972f-b26cfc97dae1)

Bu bilgilerden olan “Select a Course” içerisindeki derslerin Admin tarafından sistemde belirtmiş olması lazım. Eğer ilgili ders sistemde yoksa Admin’den bu dersi açmasını isteyin. Geri kalan bilgiler öğretmenler tarafından girilmesi gereken bilgilerdir. Midterm, Final, Homework gibi olan birçok değer içlerinde soru sayısı bulundurur. Bu nedenle excel dosyası oluşturmadan önce ilgili başlığın soru sayısının sisteme girilmesi gereklidir. Gerekli bilgiler sisteme girildikten sonra sağ altta bulunan “Generate” tuşuna basarak bir excel dosyası oluşturabilirsiniz. Excel dosyası içerisinde bilgilerin nasıl doldurulması gerektiği ileriki başlıklarda anlatılmıştır.

###  A2) Create Report

![Create Report](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/104f28ab-3d00-4249-b9b1-780c4663eb76)

Generate excel üzerinden oluşturulmuş bir raporu bu sayfa aracılığı ile bilgisayarınızdan alabilir ve rapor oluşturmaya başlayabilirsiniz. Unutmayın ki istenen bilgilerin eksiksiz doldurulması lazım. Bu sayfada bulunan “Select Excel File” seçeneği üzerinden dersin excel dosyasını seçin. Bu excel dosyasının raporunu oluşturmak için de “OK” tuşuna basın. 
 
###  A3) Edit Report

Eğer generate excel dosyasında bir hata yaptıysanız veya raporu oluşturmadan önce bazı verileri yanlış girdiyseniz buradan bu hatayı düzeltebilirsiniz. Bunun için bilgisayardan yapmış olduğunuz "düzeltilmiş excel dosyası"'nı sisteme yeniden yükleyin. Bu sayede sistemde kayıtlı olan excel dosyası yerine yeni bir excel dosyası eklenecektir.

###  A4) Transfer Data

<PLACEHOLDER TEXT>
 
### A5) Review Course
Bu sayfadan sisteme yüklediğiniz excel dosyalarını görüntüleyebilirsiniz.
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/4467aedc-de92-4ac2-8a2f-6a9a76d3e7e7)

Bu dosyaları görebilmeniz için dosyaların aynı kullanıcı tarafından yapılmış ve sisteme yüklenmiş olması lazım. (Bu durum Admin için geçerli değildir.)
Sistemi kullanabilmek ilk önce yıl seçilmelidir. Yıl seçildikten sonra ilgili dersin kodunu seçmeniz lazım. Bunları seçtikten sonra 

###  A6) Download Excel
Bu sayfadan seçtiğiniz dersin excel dosyasını indirebilirsiniz.


## B) Admin Panel
Bu panele erişebilmek için admin olarak giriş yapmış olmanız lazım. Bu panelde ders kayıtları oluşturma, güncelleme ve silme yapılabiliyor.

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/11789355-7bd5-463c-8344-3718821ef368)

### B1) Add Course
Burada öğretmenlerin doldurabilmesi için ders açılır. Bu açılan ders için "Course Name", "Course Year", "Student Count", "DÇ Count" bilgileri girilir. 

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/58f812f0-afad-432b-8ee3-3a191948cb6a)

Veriler doğru girildikten sonra bir tablo oluşturulur. Bu tabloda DÇ-PÇ ilişkisini yapabilirsiniz. Kutucuklarda işaretlenen her bir tik ilgili satır ve sütun'un ilişkili olduğunu gösterir. Bu değerler öğretmenler tarafından girilen verilerin hesaplanması için kullanılacaktır. Bu yüzden bu bölümün doğru doldurulduğuna emin olun. İlgili işlemi bitirdikten sonra "Ok" tuşuna basın.

### B2) Update Course

Bu sekmeyi kullanıp bir dersin dç-pç tablosunu değiştirebilirsiniz.

### B3) Delete Course

Sistemde yazılmış yanlış, eksik veya istenmeyen dosyaları buradan silebilirsiniz.

# 4)Excel Files

Bu bölme excel dosyalarının nasıl doldurulması gerektiği hakkında genel bilgi içerir.

## a)Generate Excel Files

Bu dosyalar öğretmenlerin Generate Excel bölümündeki işlemlerden sonra oluşur. Dosyalarda belirtilen yerlerin doldurulması gerekir. Eğer bu değerler çelişkili girilirse sistem rapor oluştururken doğru puanlama yapamaz. Bu nedenle şekilde gösterildiği gibi bilgilerin eksiksiz ve doğru girilmesi lazım.

İlgili dosya doldurulduktan sonra rapor oluşturmak için sisteme yüklenebilir.

## b)Report Excel Files

Bu dosyalar üzerinde değişim olmuştur. Girdiğiniz verilere ek olarak bazı hesaplamalar ve son değer tabloları excel dosyasına eklenmiştir. Bu veriler ilgili yerlerde kullanmak için hazırdır. Ancak daha önceden belirtilmiş hatalar yaptıysanız dosya hatalı çıkacaktır. Dosyadaki verileri kullanmadan önce doğruluğuna emin olunuz.
 
