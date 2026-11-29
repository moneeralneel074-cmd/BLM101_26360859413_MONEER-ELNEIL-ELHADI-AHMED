#  BLM101_26360859413_MONEER-ELNEIL-ELHADI-AHMED
# Öğrenci Bilgileri:
* öğrenci adı : MONEER ELNEIL ELHADI AHMED.
* öğrenci numarası : 26360859413. 
 # Proje Konusu : 
Makine Döngüsü ve Akümülatör (Accumulator) CPU Simülatörü.
* Bu proje, bir işlemcinin (CPU) çalışma mantığını basitçe gösteren bir CPU Simülatörüdür.
* Program, bellekteki (RAM) komutların sırayla alınıp (Fetch), çözümlenip (Decode) ve çalıştırılması (Execute) sürecini yani Makine Döngüsünü simüle eder.
* Tüm hesaplama ve veri işlemleri, işlemci içindeki geçici bir hafıza birimi olan Akümülatör (Accumulator) üzerinden adım adım gerçekleştirilir.
 # Kurulum ve çalıştırma:
* Bu projeyi çalıştırmak için bilgisayarınızda python kurulu olmalıdır.
* Gerekli python sürümü : python3.x(örneğin: python 3.14).
* Projeyi Github üzerinde indirin ve ´src´ klasörüne girin.
* Yöntem 1(Visual Studio Code):Dosyayı Visual Studio code ile açıp çalıştırabilirsiniz:  
* Yöntem 2(Terminal) : Terminal veya komut istemcisini bilgisayarınızdan açıp şu komutu yazarak programı çalıştırın:
* python "pyton_projesi.py" 
# Algoritma ve çalışma mantığı,Kodun Mimarisi : 
* 1 . Program başlangıcında akümülatör ('ak') ve program sayacı ('pc') tanımlanır.
* 2 . Sonsuz döngü ('while True ') içinde kullanıcıdan bir komut alınır ve 'lower()' ile küçük harfe çevirlir.
* 3 . Strip() Metodu : kullanıcıdan alınan komut metninin başındaki ve sonundaki gereksiz boşlukları(space)temizler. 
* 4 . Komut 'halt' ise '"dur!"' mesajı yazdırılır ve döngü sonlandırır.
* 5 . Komut 'load','add','sub' veya 'mul' ise kullanıcıdan bir tam sayı alınır ve ilgili işlem 'ak' üzerinde uygulanır.
* 'load': 'ak' değerini girilen sayı ile günceller.
* 'add' : 'ak' değerine girilen sayıyı ekler.
* 'sub' : 'ak' değerinden girilen sayıyı çıkarır.
* 'mul' : 'ak' değerini girilen sayı ile çarpar.
* 6 . İşlem tamamlandığında 'pc' değeri 1 artırılır ve güncel 'pc' ile 'ak' değerleri ekrana yazdırılır.
* 7 . Geçersiz bir komut girilirse '"Geçersiz komut!"' yazdırılır ve 'pc' artırılmadan bir sonraki döngü adımına geçilir.
```  ## Örnek çalıştırma
´´´çıktılar :
bir komut gir : load
bir sayı gir : 10
  pc = 2 | ak = 10 
```
 


