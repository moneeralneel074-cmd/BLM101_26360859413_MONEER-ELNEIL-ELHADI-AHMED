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
´´´
 
´´´ 
ak = 0 #Akmülatör 
pc = 1  # program sayacı 
# komutları sürekli alıp işlemek için sonsuz döngü başlatılır.
while True:
    komut = input("Bir komut gir: ").strip().lower() #kulanıcıdan komut alınır ve küçük harfe çevilir. 

    if komut == "halt":
        print("Dur!")
        break # programı sonlandırır ve dögüden çıkar.

    elif komut in ["load", "add", "sub", "mul"]:
        sayi = int(input("Bir sayi gir: "))  # işlem yapılacak tam sayıyı alınır. 

        if komut == "load":
            ak = sayi    # girilen sayıyı akmülatöre yükler.

        elif komut == "add":
            ak += sayi   # akmülatördeki değere sayıyı ekler.

        elif komut == "sub":
            ak -= sayi   # akmülatördeki değerden sayıyı çıkarır.

        elif komut == "mul":
            ak *= sayi   # akmülatördeki değeri sayı ile çarpar.

    else:
        print("Geçersiz komut!")
        continue # geçersiz komutta pc artırılmadan döngünün başına dönülür.
    # geçerli komut girdiğinde program sayacı 1 artırılır ve durum yazdırılır.
    pc += 1
    print(f"pc = {pc} | ak = {ak}")
´´´
