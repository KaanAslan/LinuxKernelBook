========================================================================================
**Proseslerin ve Thread'lerin Yaratılması** :raw-html:`<br>` **fork ve clone İşlemleri**
========================================================================================

Bu bölümde Linux çekirdeğinde proseslerin ve thread'lerin yaratılması süreci üzerinde duracağız. Bölüm içerisinde önce
proseslerin ve thread'lerin kullanıcı modunda nasıl yaratıldığını anımsatacağız. Sonra bu süreçlerin çekirdek tarafını
ele alacağız.

Kullanıcı Modundaki Proses ve Thread İşlemlerine İlişkin Anımsatmalar
=====================================================================

Bu başlık altında proses kullanımına ilişkin temel kavramları ve temel POSIX fonksiyonları hakkında anımsatıcı bilgiler 
vereceğiz. Ayrıntılı bilgiler için **UNIX/Linux Sistem Programlama** kitabımıza başvurabilirsiniz:

https://unixlinuxsysprogbook.readthedocs.io/

fork Fonksiyonu
---------------

Bilindiği gibi UNIX türevi sistemlerde prosesler kullanıcı alanında ``fork`` isimli POSIX fonksiyonuyla yaratılmaktadır.
``fork`` fonksiyonunun prototipi şöyledir:

.. code-block:: c

    #include <unistd.h>

    pid_t fork(void);

İngilizce *fork* sözcüğü Türkçe *çatal* anlamına gelmektedir. *Akışın çatallanması* gibi bir benzetmeye dayanılarak bu
isim uydurulmuştur.

``fork`` bir prosesin özdeş bir kopyasını oluşturmaktadır. ``fork`` fonksiyonunun çalışmasını şöyle bir analoji ile
açıklayabiliriz. Diyelim ki bir klonlama makinesi var. Bu makine insandaki tüm atomları bire bir kopyalayarak yeni bir
klon oluşturuyor olsun. Bu durumda klonlama makinesine bir kişi girdiğinde makineden iki kişi çıkmaktadır. Makineden
çıkan iki kişinin tüm geçmiş yaşantıları, her şeyi aynı olacaktır. Makineden çıktığında her iki kişi de kendini gerçek
kopya sanabilir. Çünkü klonlama sırasında tüm atomlar (bellek mekanizması nöral düzeyde işlev görmektedir; nöronlar da
neticede atomlardan oluşmaktadır) kopyalanmıştır. Makineden çıkan iki kişinin her şeyi aynıdır. Ancak makineden
çıktıktan sonra artık bunlar farklı olaylarla karşılaşacakları için bellek ve deneyim olarak farklılaşacaklardır. Burada
her ne kadar makineden çıkan iki kişi de kendisinin gerçek kopya olduğunu sanıyorsa da klonlamayı yapan operatör kimin
orijinal olduğunu, kimin onun klonu olduğunu bilmektedir.

İşte ``fork`` fonksiyonunun çalışması yukarıdaki analojiye çok benzemektedir. ``fork`` fonksiyonuna giren akış orada
yeni ve özdeş bir prosesin yaratılmasına yol açmaktadır. Yeni yaratılan prosesin bellek alanı ve proses kontrol bloğu
(``task_struct`` nesnesi) büyük ölçüde üst prosesten kopyalanmaktadır. Yeni yaratılan prosesin akışı ``fork``
içerisinden başlatılmaktadır. Böylece asıl proses ile yeni yaratılan prosesin her ikisi de ``fork`` fonksiyonundan
çıkar. Asıl proses ile yeni yaratılan proses aynı bellek alanına (yani kabaca aynı *code*, *data*, *stack* ve *heap*
alanlarına) sahiptir. ``fork`` çağrısını yapan asıl prosese *üst proses (parent process)*, ``fork`` ile yaratılan yeni
prosese ise *alt proses (child process)* denilmektedir. Tabii üst proses de aslında ``fork`` çağrısı ile başka bir
proses tarafından yaratılmıştır.

Yani ``fork`` fonksiyonunda kabaca şunlar yapılmaktadır:

| **1.** Alt proses için yeni bir proses kontrol bloğu (``task_struct``) yaratılır. ``fork`` işlemini yapan prosesin (üst
    proses) proses kontrol bloğunun (``task_struct``) içeriği yeni yaratılan prosesin (alt proses) proses kontrol bloğuna
    kopyalanır. Böylece üst proses ile yeni yaratılan alt proses aynı özelliklere sahip olmaktadır. Örneğin bu iki prosesin 
    etkin ve gerçek kullanıcı ve grup ID'leri, çalışma dizinleri (*current working directories*), açmış oldukları dosyalara 
    ilişkin bilgiler aynı olur.

| **2.** Çekirdek alt proses için üst prosesin sanal bellek alanının özdeş kopyasını oluşturur. Böylece her iki proses de
    içerik olarak aynı *kod* alanına, aynı *data* alanına, aynı *stack* alanına ve aynı *heap* alanına sahip olacaktır.
    Ancak bunlar birbirlerinden ayrıdır.

| **3.** Yeni yaratılan alt proses çalışmaya ``fork`` fonksiyonunun içinden başlar. Her iki akış da (yani ``fork`` uygulayan
    prosesin akışı ve yeni yaratılan alt prosesin akışı da) ``fork`` içerisinden çıkar. Üst proses ``fork``
    fonksiyonundan alt prosesin proses ID'si ile çıkarken alt proses ``0`` ile çıkmaktadır.

Yukarıdaki işlemler ``fork`` fonksiyonunun içinde yapılmaktadır. ``fork`` fonksiyonundan hem bu fonksiyonu çağıran
proses hem de yeni yaratılan proses çıkmaktadır. Ancak bunların bellek alanları ayrı olduğu için artık birinin yapacağı
değişikliği diğeri görmeyecektir. ``fork`` fonksiyonu, bir klonlama yapmaktadır. Yeni bir prosesi, kendini çağıran
prosesle aynı özelliklerle ve aynı bellek alanı ile yaratmaktadır. ``fork`` sırasında prosesin kontrol bloğu yeni
yaratılan prosese kopyalandığı için üst proses ile alt proses aynı gerçek ve etkin kullanıcı ve grup ID'sine sahip olur.

``fork`` işlemini yapan proses üst proses (parent process) durumundadır. Yeni yaratılan proses ise alt proses (*child
process*) durumundadır. Tabii alt proses yeni bir proses ID'ye sahip olacaktır. Alt prosesin üst prosesi, ``fork``
fonksiyonunu uygulayan proses olacaktır.

``fork`` fonksiyonu başarısız olabilir. (Örneğin kaynak yetersizliği durumunda, kullanıcının proses yaratma limiti
aşıldığı durumda ``fork`` başarısız olabilir.) ``fork`` başarısızlık durumunda ``-1`` değerine geri dönmektedir.

Yukarıda da belirttiğimiz gibi yeni yaratılan prosesin (alt prosesin) akışı da ``fork`` fonksiyonunun içerisinden
başlatılmaktadır. Bu durumda her iki proses de ``fork`` fonksiyonunun içerisinden çıkacaktır. İşte üst proses (yani
``fork`` işlemini yapan proses) alt prosesin ID değeri ile, alt proses ise 0 değeri ile ``fork`` fonksiyonundan
çıkar. Böylece programcı ``fork`` çıkışında üst proses ile alt prosese farklı işlemler yaptırabilmektedir. (Alt prosesin
``fork`` içerisinden ``0`` ile çıkması alt prosesin proses ID'sinin ``0`` olduğu anlamına gelmemektedir. Alt prosesin
proses ID'si alt proses içerisinden ``getpid`` POSIX fonksiyonuyla elde edilebilmektedir.)

``fork`` kullanımına ilişkin tipik kalıp şöyledir:

.. code-block:: c

    pid_t pid;
    /* ... */

    if ((pid = fork()) == -1)
        exit_sys("fork");

    if (pid != 0) {         /* parent process */
        /* ... */
    }
    else {                  /* child process */
        /* ... */
    }

Aşağıdaki örnekte ``fork`` fonksiyonu ile bir proses yaratılmış ve proses ID'ler üst ve alt proseslerde yazdırılmıştır.
Bu örnekte üst proseste ``fork`` fonksiyonunun alt prosesin proses ID değeri ile geri döndüğüne dikkat ediniz. Denemenin
yapıldığı makinede şöyle bir çıktı elde edilmiştir:

.. code-block:: text

    Parent PID: 110303
    Parent's parent PID: 106380
    fork return value: 110304
    Common code...
    Child PID: 110304
    Child's parent PID: 110303
    Common code...

Görüldüğü gibi alt prosesin üst proses ID'si ile üst prosesin proses ID'si aynıdır. Programı kabuk üzerinden
çalıştırdığımız için üst prosesin üst proses ID'si kabuk prosesinin (tipik olarak bash) proses ID'si olacaktır:

.. code-block:: console

    $ ps
       PID TTY        TIME CMD
    106380 pts/2    00:00:00 bash
    110308 pts/2    00:00:00 ps

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <stdint.h>
    #include <unistd.h>

    void exit_sys(const char *msg);

    int main(void)
    {
        pid_t pid;

        if ((pid = fork()) == -1)
            exit_sys("fork");

        if (pid != 0) {         /* parent process */
            printf("Parent PID: %jd\n", (intmax_t)getpid());
            printf("Parent's parent PID: %jd\n", (intmax_t)getppid());
            printf("fork return value: %jd\n", (intmax_t)pid);
        }
        else {                  /* child process */
            printf("Child PID: %jd\n", (intmax_t)getpid());
            printf("Child's parent PID: %jd\n", (intmax_t)getppid());
        }

        printf("Common code...\n");

        sleep(1);

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

``fork`` işleminde en fazla kafa karıştıran noktalardan biri ``fork`` fonksiyonundan iki akışın çıkması durumudur.
Burada genellikle yeni öğrenenlerin gözden kaçırdığı birkaç nokta vardır:

| **1.** ``fork`` sırasında ``fork`` işlemini yapan prosesin (yani üst prosesin) tüm bellek alanının (onun kod, data, stack ve
   heap alanlarının) özdeş bir kopyası oluşturulmaktadır. Yani ``fork`` işlemini yapan prosesin kod, data, stack ve heap
   alanlarının hepsi alt proseste de bulunmaktadır. Örneğin:

   .. code-block:: c

       if ((pid = fork()) == -1)
           exit_sys("fork");
       if (pid != 0) {
           /* ... */
       }
       else {
           /* ... */
       }

   Programcının yazdığı bu kodun ``fork`` sonrasındaki kısmı hem üst proses hem de alt proses tarafından
   çalıştırılmaktadır. Yani bu kod hem üst proseste hem de alt proseste bulunacaktır. Bizim buradaki temel amacımız
   ``fork`` çıkışında *kodu aynı olan iki farklı prosese* farklı şeyleri yaptırmaktır. İşte bunu ``fork`` fonksiyonunun
   geri dönüş değerini kontrol ederek sağlayabilmekteyiz.

| **2.** Yeni öğrenen kişilere iki prosesin de ``fork`` fonksiyonundan çıkması tuhaf gelebilmektedir. Aslında burada bir
   tuhaflık yoktur. Şöyle ki: Prosesin yaratılması ve bellek alanlarının kopyalanması zaten ``fork`` içerisinde
   yapılmaktadır. ``fork`` fonksiyonunu çağıran proses (üst proses) ``fork`` fonksiyonundan çıkacaktır. Kopyası
   çıkartılan alt prosesin çalışması da ``fork`` içerisinden başlatılmaktadır. Bu durumda alt proses de ``fork``
   fonksiyonundan çıkacaktır. Çatallanmanın ``fork`` içerisinde yapıldığına dikkat ediniz.

Tabii ``fork`` fonksiyonundan çıkınca artık üst proses ile alt prosesin yaşamları farklı olabilmektedir. Örneğin üst
proses bir global değişkenin değerini değiştirse alt proses bunu değişmiş olarak görmez. Çünkü o global değişkenin üst
proseste ve alt proseste artık farklı kopyaları vardır. Üst proses kendi global değişkenini değiştirmektedir. Yani
``fork`` işleminden çıkıldığında üst ve alt prosesin her şeyi aynı olsa da artık bunlar kendi yollarına gideceklerdir.
(Klon makinesinden çıkar çıkmaz iki kişinin her şeyi aynıdır. Ancak bundan sonra bu kişiler bağımsız kişiler oldukları
için başlarına farklı olaylar gelecektir. Birisinin maruz kaldığı bir duruma diğeri maruz kalmayacaktır.)

Aşağıdaki örnekte ``fork`` işlemi sonrasında üst proses ``g_x`` global değişkenine yeni bir değer atamıştır. Sonra alt
proseste bu global değişkenin değeri yazdırılmıştır. Tabii alt proses üst prosesin yaptığı bu değişikliği görmeyecektir.
Çünkü aslında iki prosesin de bellek alanları tamamen ``fork`` içerisinde klonlama sırasında ayrıştırılmıştır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <unistd.h>

    void exit_sys(const char *msg);

    int g_x = 10;

    int main(void)
    {
        pid_t pid;

        if ((pid = fork()) == -1)
            exit_sys("fork");

        if (pid != 0) {         /* parent process */
            g_x = 100;
        }
        else {                  /* child process */
            sleep(1);
            printf("%d\n", g_x);    /* 10 */
        }

        printf("Common code...\n");

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

``fork`` işleminde yeni proses yaratıldığında hangi proses akışının ``fork`` fonksiyonundan önce çıkacağının bir
garantisi yoktur. Bu durum işletim sisteminin çizelgeleme algoritmalarına bağlı olarak değişebilmektedir.

Aşağıdaki örnekte ``Common code`` yazısı 8 kez ekranda görünecektir:

.. code-block:: c

    fork();
    fork();
    fork();
    sleep(1);

    printf("Common code...\n");

Çünkü ilk ``fork`` işleminden sonra ikinci ``fork`` işlemini 2 proses yapacaktır. Böylece ikinci ``fork`` işleminden
sonra aynı koda sahip 4 proses oluşacaktır. Sonra bu 4 proses de üçüncü ``fork`` işlemini yapacaktır. O halde üçüncü
``fork`` işleminden toplam 8 proses çıkacaktır. Buradaki ``sleep`` fonksiyonunu neden çağırdığımıza takılmayınız. Kod
karmaşık olmasın diye ``fork`` çağrılarının geri dönüş değerlerini kontrol etmedik. Ancak uygulamada kontrol
etmelisiniz. Programı çalıştırdığımızda şöyle bir çıktı elde edeceğiz:

.. code-block:: text

    Common code...
    Common code...
    Common code...
    Common code...
    Common code...
    Common code...
    Common code...
    Common code...

fork/exec Kalıbı
~~~~~~~~~~~~~~~~

Tek başına ``fork`` işlemi eskiden thread'ler yokken bir işi birden fazla akışa yaptırmak için kullanılabiliyordu. Ancak
artık tek başına ``fork`` uygulamanın bir anlamı kalmamıştır. Bu nedenle ``fork`` işlemini ``exec`` işlemleri
izlemektedir. ``exec`` fonksiyonları çalışmakta olan programın bellek alanını ortadan kaldırıp yeni bir program
dosyasını yükleyerek prosesin çalışmasına başka bir programla devam etmesini sağlamaktadır. POSIX standartlarında
parametrik yapıları farklı olan 7 ``exec`` fonksiyonu bulunmaktadır:

.. code-block:: c

    execl
    execle
    execlp
    execv
    execve
    execvp
    fexecve

Ayrıca POSIX standartlarında tanımlı olmasa da GNU C kütüphanesinde ``execvpe`` isimli bir ``exec`` fonksiyonu da
bulunmaktadır. (Bu fonksiyon *glibc* kütüphanesinde olduğu için bu kütüphanenin kullanıldığı BSD gibi diğer UNIX türevi
sistemlerde de bulunmaktadır. Ayrıca Linux sistemlerine özgü bir biçimde ``sys_execveat`` isimli bir sistem fonksiyonu
da bulunmaktadır. glibc kütüphanesinde bu fonksiyon ``execveat`` ismiyle kullanılabilmektedir.) Biz genel olarak bu
fonksiyonlara *exec fonksiyonları* diyeceğiz. Biz ``exec`` sistem fonksiyonlarının çekirdek gerçekleştirimini ayrı bir
bölümde ayrıntılarıyla ele alacağız. Burada yalnızca bir anımsatma yapmak istiyoruz.

``exec`` çağrısı başarılı olduğunda artık mevcut programın bellek alanı tamamen ortadan kaldırılmıştır. Onun yerine
başka bir program dosyası yüklenip o program çalıştırılmaktadır. Dolayısıyla başarı durumunda ``exec`` fonksiyonları
geri dönmemektedir.

Görüldüğü gibi tek başına ``fork`` işlemi bir prosesin özdeş kopyasını oluşturmaktadır, tek başına ``exec`` işlemi de
mevcut programın ortadan kaldırılıp başka bir programın çalışmasına yol açmaktadır. O halde hem kendi programımız devam
etsin hem de başka bir program çalışsın istiyorsak ``fork`` ve ``exec`` çağrılarını birlikte kullanmalıyız. Buna
``fork``/``exec`` kalıbı denilmektedir. ``fork``/``exec`` kalıbı şöyle uygulanmaktadır:

.. code-block:: c

    pid_t pid;
    /* ... */

    if ((pid = fork()) == -1)
        exit_sys("fork");
    if (pid == 0) {
        if (exec(....) == -1)
            exit_sys("exec");
    }
    /* buraya yalnızca üst proses ulaşır */

Burada ``fork`` ile alt proses yaratılmış ve alt proseste ``exec`` uygulanmıştır. Yukarıdaki kalıp ``&&`` operatörünün
kısa devre özelliği ile aşağıdaki hâle de dönüştürülebilir:

.. code-block:: c

    pid_t pid;
    /* ... */

    if ((pid = fork()) == -1)
        exit_sys("fork");
    if (pid == 0 && exec(....) == -1)
        exit_sys("exec");
    /* buraya yalnızca üst proses ulaşır */

Bazı programcılar ``exec`` fonksiyonunu şöyle ele almaktadır:

.. code-block:: c

    if ((pid = fork()) == -1)
        exit_sys("fork");
    if (pid == 0) {
        exec(....);
        exit_sys("exec");       /* akışın buraya gelebilmesi için exec işleminin başarısız olması gerekir */
    }

Burada ``exec`` başarılıysa zaten kod ortadan kalkacaktır, ``exec`` başarısız olduğunda akış aşağıya geçecektir.

Örneğin kabukta bir programı çalıştırırken kabuk programı önce ``fork`` yapar, alt proseste bizim belirttiğimiz programı
``exec`` ile çalıştırır. UNIX türevi sistemlerde mevcut programı devam ettirerek başka bir programı çalıştırmanın başka
bir yolu yoktur.

``fork``/``exec`` kalıbında önce ``fork`` yapıp alt proseste ``exec`` uygulamanın ilk bakışta şöyle bir sorunu olduğu
düşünülmektedir: ``fork`` işlemi sırasında üst prosesin özdeş bir kopyası çıkartılırken prosesin sanal bellek alanının
da kopyası çıkartılmaktadır. Ancak hemen ``exec`` işlemi ile bu kopya ortadan kaldırılıp başka bir program dosyasına
ilişkin bellek alanı oluşturulmaktadır. Burada ``fork`` işleminde gereksiz bir kopyalamanın yapıldığı sonucu
çıkmaktadır. Gerçekten de eski UNIX türevi sistemlerde önce ``fork`` ile alt prosesin bellek alanının kopyasının
çıkartılıp sonra ``exec`` ile bunun atılması bir etkinlik sorunu oluşturabiliyordu. Bu nedenle UNIX türevi sistemlere
``vfork`` isminde bir fonksiyon da eklenmişti. ``vfork`` fonksiyonunun prototipi ``fork`` ile aynıdır:

.. code-block:: c

    #include <unistd.h>

    pid_t vfork(void);

``vfork`` üst prosesin bellek alanını kopyalamayan ``fork`` gibi işlem görmekteydi. Bu fonksiyon minimal ölçüde yalnızca
birkaç sayfa kopyalıyordu. Bu nedenle ``vfork`` ile alt proses yaratıldıktan sonra ``exec`` yapmak ya da ``_exit``
fonksiyonu ile prosesi sonlandırmak gerekiyordu.

Ancak sayfalama ve sanal bellek mekanizmasına sahip işlemcilerin kullanıldığı modern UNIX türevi sistemlerde ``vfork``
fonksiyonuna gereksinim ortadan kalkmıştır. Çünkü izleyen paragraflarda da göreceğimiz gibi zaten ``fork`` sırasında bu
bakımdan önemli bir maliyet söz konusu olmamaktadır. ``vfork`` fonksiyonu POSIX 2008 ile POSIX standartlarından
çıkartılmıştır.

Burada önemli bir noktayı vurgulamak istiyoruz: ``fork`` işlemi sırasında asıl zaman kaybı sayfa tablolarının
kopyalanması sırasında oluşmaktadır. Üst prosesin *VMA* nesnelerinin alt prosese kopyalanması önemli bir zaman kaybı
oluşturmamaktadır.

wait Fonksiyonları
------------------

UNIX türevi sistemlerde bir alt proses ``fork`` fonksiyonuyla yaratıldıktan sonra o alt proses sonlanana kadar blokede
beklemek için ve alt prosesin çıkış kodunu (exit code) alabilmek için ``wait`` fonksiyonları denilen POSIX fonksiyonları
kullanılmaktadır. POSIX standartlarında iki ``wait`` fonksiyonu vardır:

.. code-block:: c

    #include <sys/wait.h>

    pid_t wait(int *wstatus);
    pid_t waitpid(pid_t pid, int *wstatus, int options);

Ancak Linux sistemlerinde alt prosesin kullandığı kaynaklar hakkında da bilgiler veren ``wait3`` ve ``wait4`` isimli
fonksiyonlar da bulunmaktadır:

.. code-block:: c

    #include <sys/wait.h>

    pid_t wait3(int *status, int options, struct rusage *rusage);
    pid_t wait4(pid_t pid, int *status, int options, struct rusage *rusage);

Kullanıcı modunda ``fork`` ile bir alt proses yaratıldığında onun ``wait`` fonksiyonlarıyla beklenmesi önerilmektedir.
Biz bu ``wait`` fonksiyonlarının ayrıntılarına burada girmeyeceğiz. Bunları zaten *Unix/Linux Sistem Programlama*
kitabımızda ele almıştık. Aşağıda bir alt proses yaratıp onun ``wait`` fonksiyonlarıyla beklenmesine bir örnek veriyoruz:

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <unistd.h>
    #include <sys/wait.h>

    void exit_sys(const char *msg);

    int main(void)
    {
        pid_t pid;
        int status;
        int ecode;

        if ((pid = fork()) == -1)
            exit_sys("fork");

        if (pid == 0) {         /* child process */
            for (int i = 0; i < 10; ++i) {
                printf("child running: %d\n", i);
                sleep(1);
            }
            exit(100);
        }

        if (waitpid(pid, &status, 0) == -1)
            exit_sys("waitpid");

        if (WIFEXITED(status)) {
            ecode = WEXITSTATUS(status);
            printf("child exit code: %d\n", ecode);
        }
        printf("parent continues...\n");

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

Alt Proseslerin Çıkış Kodları ve Hortlak Proses Kavramı
-------------------------------------------------------

UNIX türevi sistemlerde anımsanacağı gibi ismine *hortlak (zombie)* proses denilen önemli bir kavram vardır. Bir alt
proses ``fork`` fonksiyonu ile yaratıldığında üst proses onun çıkış kodunu ``wait`` fonksiyonlarıyla almamışsa çekirdek
*her an üst proses benden alt prosesin çıkış kodunu isteyebilir* diye prosesin kontrol bloğunu (Linux'ta prosesin ana
thread'ine ilişkin ``task_struct`` nesnesini) ve dolayısıyla PID değerini serbest bırakmamaktadır. Prosesin çıkış kodu
izleyen bölümlerde de göreceğimiz gibi Linux sistemlerinde ``task_struct`` nesnesinden hareketle erişilen
``signal_struct`` nesnesinde saklanmaktadır. İşte alt proses yaratılıp üst proses ``wait`` fonksiyonlarıyla alt prosesin
çıkış kodunu almazsa "kendisi bitmiş ama kontrol bloğu serbest bırakılmamış" bir proses durumu oluşmaktadır. Buna
*hortlak (zombie)* proses denilmektedir. Bir program binlerce ``fork`` işlemi yapıyorsa ama onları ``wait``
fonksiyonlarıyla beklemiyorsa sistemde çok sayıda hortlak proses oluşur, sistem kaynakları da (en azından PID değerleri
de) tükenme noktasına gelebilir. Bu nedenle ``wait`` fonksiyonlarının uygulanması kritik önemdedir. Ancak ``wait``
fonksiyonları üst prosesi de beklettiği için bazı uygulamalarda bu durum da arzu edilmeyebilir. Bu tür durumlarda
*hortlak* oluşumunun otomatik olarak engellenmesi gerekir. Bunun UNIX türevi sistemlerde tipik olarak iki yolu vardır:

| **1.** Alt proses sonlandığında üst prosese gönderdiği ``SIGCHLD`` sinyali yoluyla.

| **2.** Baştan çekirdeğe "ben proses yaratıyorum ama bunun çıkış kodunu almayacağım" demek suretiyle. Bu durumda çekirdek alt
   proses sonlandığında onun proses kontrol bloğu dahil olmak üzere bütün kaynaklarını boşaltmaktadır.

Peki üst proses alt prosesten önce sonlanırsa ne olur? İşte üst prosesi sonlanmış olan alt proseslere *öksüz (orphan)
prosesler* denilmektedir. Bir proses öksüz hâle gelince çekirdek prosesin üst prosesi olarak ``1`` numaralı PID'ye sahip
olan ``init`` prosesini atamaktadır. ``init`` prosesi de alt proses sonlandığında onun kaynaklarını boşaltmaktadır. Yani üst
proses önce sonlanırsa hortlaklık durumu oluşmamaktadır. Hortlaklık durumu "üst proses ve alt proses devam ederken, alt 
proses sonlandığı hâlde üst prosesin ``wait`` uygulamaması durumunda" oluşmaktadır. Alt prosesin sonlandığını ve üst 
prosesin de ``wait`` uygulamadan sonlandığını varsayalım. Bu durumda da hortlaklık durumu ``init`` prosesi tarafından ortadan 
kaldırılmaktadır.

pthread_create Fonksiyonu
-------------------------

Thread'ler kullanıcı modunda *pthread* denilen POSIX kütüphanesi yoluyla yaratılmaktadır. *pthread* kütüphanesindeki tüm
thread fonksiyonlarının başı ``pthread_`` ile başlatılmaktadır. *pthread* kütüphanesinde thread'ler ``pthread_create``
isimli POSIX fonksiyonuyla yaratılmaktadır:

.. code-block:: c

    #include <pthread.h>

    int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine) (void *), void *arg);

Fonksiyonun birinci parametresi yaratılacak thread'i temsil eden thread ID değerinin yerleştirileceği ``pthread_t``
türünden nesnenin adresini almaktadır. Thread ID değerleri sistem genelinde değil proses genelinde *tek (unique)* değer
belirtmektedir. ``pthread_t`` türü ``<pthread.h>`` ve ``<sys/types.h>`` dosyaları içerisinde herhangi bir tür olarak
(yapı türleri de dahil olmak üzere) ``typedef`` edilmiş olmak zorundadır.

Fonksiyonun ikinci parametresi thread yaratım özelliklerini belirtmektedir. Bu parametreye ``NULL`` adres geçilebilir.
Bu durumda thread varsayılan özelliklerle yaratılmaktadır. Fonksiyonun üçüncü parametresi thread akışının başlatılacağı
fonksiyonun adresini almaktadır. Thread fonksiyonlarının geri dönüş değerleri ve parametreleri ``void *`` türünden olmak
zorundadır. Son parametre ise thread fonksiyonuna geçirilecek argümanı belirtmektedir. Eğer thread fonksiyonuna bir
argüman geçirilmeyecekse bu parametreye ``NULL`` adres geçirilebilir.

POSIX'in pthread kütüphanesindeki fonksiyonların hiçbiri ``errno`` değişkenini set etmemektedir. Bu fonksiyonlar genel
olarak başarı durumunda ``0`` değerine, başarısızlık durumunda ``errno`` değerinin kendisine geri dönmektedir.

Tipik bir thread yaratımı şöyle yapılabilir:

.. code-block:: c

    pthread_t tid;
    int result;
    /* ... */

    if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0) {
        printf("pthread_create: %s\n", strerror(result));
        exit(EXIT_FAILURE);
    }

Hortlaklık durumu kavramsal olarak thread'ler için de söz konusudur. Thread'leri beklemek için ``pthread_join``
fonksiyonu kullanılmaktadır:

.. code-block:: c

    #include <pthread.h>

    int pthread_join(pthread_t thread, void **retval);

Fonksiyonun birinci parametresi beklenecek thread'in ID değerini, ikinci parametresi thread fonksiyonunun geri
döndürdüğü adresin yerleştirileceği göstericinin adresini almaktadır. Bu ikinci parametreye ``NULL`` adres geçilebilir.
Bu durumda fonksiyon thread'in çıkış kodunu vermez. Fonksiyon başarı durumunda 0 değerine, başarısızlık durumunda
``errno`` değerine geri dönmektedir. Örneğin:

.. code-block:: c

    pthread_t tid;
    int result;
    /* ... */

    if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0) {
        printf("pthread_create: %s\n", strerror(result));
        exit(EXIT_FAILURE);
    }

    /* ... */

    if ((result = pthread_join(tid, NULL)) != 0) {
        printf("pthread_join: %s\n", strerror(result));
        exit(EXIT_FAILURE);
    }

Linux sistemlerinde thread sonlandığında ``pthread_join`` uygulanmamış olsa bile thread'e ilişkin ``task_struct``
nesnesi serbest bırakılmaktadır. Bu konunun ayrıntılarını **Proseslerin ve Thread'lerin Sonlandırılması** bölümünde ele
alacağız.

Proses ve Thread Yaratan Sistem Fonksiyonları
=============================================

Linux sistemlerinde yeni bir proses yaratmak için çekirdekte ``sys_fork`` isimli sistem fonksiyonu bulunmaktadır. Ancak
Linux sistemlerinde aslında proses ve thread yaratımı için kullanılan asıl taban sistem fonksiyonu ``sys_clone`` (ve
daha gelişmiş biçimi olan ``sys_clone3``) sistem fonksiyonudur. ``sys_clone`` ve ``sys_clone3`` sistem fonksiyonları
zaten ``sys_fork`` fonksiyonunun tüm işlevselliğini de sağlamaktadır. (Eskiden Linux'un IA64 port'larında ``sys_clone2``
fonksiyonu vardı. Bu nedenle daha sonra tasarlanmış olan clone sistem fonksiyonuna ``sys_clone3`` ismi verilmiştir.
Artık ``sys_clone2`` hiçbir port'ta bulunmamaktadır.) *glibc* kütüphanesinde ``sys_clone`` fonksiyonunu çağıran
``clone`` isimli bir kütüphane fonksiyonu da bulunmaktadır. Tabii ``clone`` fonksiyonu POSIX standartlarında yoktur.

Çekirdekte aslında ``sys_fork``, ``sys_clone`` ve ``sys_clone3`` sistem fonksiyonları ortak bir biçimde ``kernel_clone``
fonksiyonunu çağırmaktadır. Güncel çekirdeklerde ``sys_fork`` fonksiyonu ``kernel/fork.c`` dosyası içerisinde şöyle
tanımlanmıştır:

.. code-block:: c

    #ifdef __ARCH_WANT_SYS_FORK
    SYSCALL_DEFINE0(fork)
    {
    #ifdef CONFIG_MMU
        struct kernel_clone_args args = {
            .exit_signal = SIGCHLD,
        };

        return kernel_clone(&args);
    #else
        /* can not support in nommu mode */
        return -EINVAL;
    #endif
    }
    #endif

Buradaki ``CONFIG_MMU`` makrosu kontrolü çıkartılırsa fonksiyon şu görünümde olacaktır:

.. code-block:: c

    SYSCALL_DEFINE0(fork)
    {
        struct kernel_clone_args args = {
            .exit_signal = SIGCHLD,
        };

        return kernel_clone(&args);
    }

Görüldüğü gibi ``kernel_clone`` fonksiyonu ``kernel_clone_args`` isimli bir yapı nesnesinin adresini parametre olarak
almaktadır. ``kernel_clone`` fonksiyonunu çağıran fonksiyonlar ``kernel_clone_args`` türünden yapı nesnesini oluşturup
fonksiyona aktarmaktadır. ``kernel_clone`` fonksiyonu çekirdek modülleri ve aygıt sürücüler için export edilmemiştir. 

``sys_clone`` fonksiyonu güncel çekirdeklerde yine ``kernel/fork.c`` dosyası içerisinde eskiye doğru uyuma ilişkin
makrolarla farklı parametrik yapılara ilişkin ayrı ayrı tanımlanmıştır. Mevcut çekirdeklerdeki tanımı şöyledir:

.. code-block:: c

    SYSCALL_DEFINE5(clone, unsigned long, clone_flags, unsigned long, newsp,
                    int __user *, parent_tidptr,
                    int __user *, child_tidptr,
                    unsigned long, tls)
    {
        struct kernel_clone_args args = {
            .flags = (lower_32_bits(clone_flags) & ~CSIGNAL),
            .pidfd = parent_tidptr,
            .child_tid = child_tidptr,
            .parent_tid = parent_tidptr,
            .exit_signal = (lower_32_bits(clone_flags) & CSIGNAL),
            .stack = newsp,
            .tls = tls,
        };

        return kernel_clone(&args);
    }

Görüldüğü gibi aslında ``sys_clone`` aldığı parametreleri ``kernel_clone_args`` nesnesine yerleştirip ``kernel_clone``
fonksiyonunu çağırmaktadır.

``sys_clone3`` sistem fonksiyonu ``sys_clone`` sistem fonksiyonunun daha fazla olanak sunan bir biçimidir. Bu sistem
fonksiyonu çekirdeğe 5.3 versiyonuyla eklenmiştir. Bu fonksiyon güncel çekirdeklerde ``kernel/fork.c`` dosyası
içerisinde şöyle tanımlanmıştır:

.. code-block:: c

    SYSCALL_DEFINE2(clone3, struct clone_args __user *, uargs, size_t, size)
    {
        int err;

        struct kernel_clone_args kargs;
        pid_t set_tid[MAX_PID_NS_LEVEL];

    #ifdef __ARCH_BROKEN_SYS_CLONE3
    #warning clone3() entry point is missing, please fix
        return -ENOSYS;
    #endif

        kargs.set_tid = set_tid;

        err = copy_clone_args_from_user(&kargs, uargs, size);
        if (err)
            return err;

        if (!clone3_args_valid(&kargs))
            return -EINVAL;

        return kernel_clone(&kargs);
    }

Bu fonksiyon da görüldüğü gibi ``kernel_clone`` fonksiyonunu çağırmaktadır. Ancak parametre olarak ``kernel_clone``
fonksiyonunun kullandığı ``kernel_clone_args`` yapısı türünden bir gösterici parametresine sahiptir. ``sys_clone``
sistem fonksiyonu ``kernel_clone`` fonksiyonunun kullandığı ``kernel_clone_args`` yapısının tüm elemanlarını
doldurmamaktadır. Ancak ``sys_clone3`` sistem fonksiyonu bu olanağı vermektedir. ``sys_clone3`` sistem fonksiyonu
*glibc* kütüphanesi tarafından sarmalanmamıştır. Ancak ``syscall`` isimli *glibc* fonksiyonu yoluyla kullanıcı modundan
çağrılabilmektedir. ``kernel_clone_args`` yapısı ``include/linux/sched/task.h`` dosyası içerisinde şöyle tanımlanmıştır:

.. code-block:: c

    struct kernel_clone_args {
        u64 flags;
        int __user *pidfd;
        int __user *child_tid;
        int __user *parent_tid;
        const char *name;
        int exit_signal;
        u32 kthread:1;
        u32 io_thread:1;
        u32 user_worker:1;
        u32 no_files:1;
        unsigned long stack;
        unsigned long stack_size;
        unsigned long tls;
        pid_t *set_tid;
        /* Number of elements in *set_tid */
        size_t set_tid_size;
        int cgroup;
        int idle;
        int (*fn)(void *);
        void *fn_arg;
        struct cgroup *cgrp;
        struct css_set *cset;
        unsigned int kill_seq;
    };

Peki ``sys_fork`` ile ``sys_clone`` ve ``sys_clone3`` arasında ne fark vardır? İşte yukarıda da belirttiğimiz gibi
aslında ``sys_clone`` ve ``sys_clone3`` hem proses hem thread yaratımında kullanılan esnek yapıda genel bir
fonksiyondur. ``sys_fork`` bunların özel bir kullanımı gibidir. Eskiden *glibc* kütüphanesi ``fork`` fonksiyonunda
``sys_fork`` sistem fonksiyonunu çağırırdı. Ancak belli bir süreden sonra doğrudan ``sys_clone`` fonksiyonunu çağırır
hâle getirildi.

Ayrıca çekirdekte ``kernel/fork.c`` dosyası içerisinde ``user_mode_thread`` isimli bir fonksiyon da bulunmaktadır. Bu
fonksiyon da yine ``kernel_clone`` fonksiyonunu çağırmaktadır:

.. code-block:: c

    pid_t user_mode_thread(int (*fn)(void *), void *arg, unsigned long flags)
    {
        struct kernel_clone_args args = {
            .flags = ((flags | CLONE_VM | CLONE_UNTRACED) & ~CSIGNAL),
            .exit_signal = (flags & CSIGNAL),
            .fn = fn,
            .fn_arg = arg,
        };

        return kernel_clone(&args);
    }

``user_mode_thread`` fonksiyonu tipik olarak çekirdek içerisinde kullanıcı modundaki proses için thread yaratmaktadır.
Görüldüğü gibi bu fonksiyonların hepsi aslında en genel fonksiyon olan ``kernel_clone`` fonksiyonunu çağırmaktadır.
``user_mode_thread`` fonksiyonu çekirdek modülleri ve aygıt sürücüler için export edilmemiştir. Çekirdek modülleri ve
aygıt sürücüler içerisinde kullanıcı modu proseslerine ilişkin thread'lerin yaratılması mevcut Linux çekirdeklerinde
mümkün değildir.

Çekirdek thread'i yaratmak için çekirdek modülleri ve aygıt sürücüler tarafından kullanılan ``kernel_thread`` isimli
bir çekirdek fonksiyonu da bulunmaktadır. Bu fonksiyon thread'i bir proses bağlamında değil, çekirdeğin bir thread'i
gibi yaratmaktadır. Güncel çekirdeklerde ``kernel/fork.c`` dosyasında şöyle tanımlanmıştır:

.. code-block:: c

    pid_t kernel_thread(int (*fn)(void *), void *arg, const char *name, unsigned long flags)
    {
        struct kernel_clone_args args = {
            .flags = ((flags | CLONE_VM | CLONE_UNTRACED) & ~CSIGNAL),
            .exit_signal = (flags & CSIGNAL),
            .fn = fn,
            .fn_arg = arg,
            .name = name,
            .kthread = 1,
        };

        return kernel_clone(&args);
    }

Yukarıda da belirttiğimiz gibi ``kernel_clone`` ve ``user_mode_thread`` fonksiyonları çekirdek modülleri ve aygıt
sürücüleri için export edilmemiştir ancak ``kernel_thread`` fonksiyonu export edilmiştir.

Proses ve thread yaratma işlemlerini Linux çekirdeği ana hatlarıyla kabaca üç aşamada yapmaktadır:

| **1.** Çekirdek alt proses ya da thread için yeni bir ``task_struct`` nesnesi tahsis eder.
| **2.** Üst prosesin (thread söz konusu olduğunda onu yaratan thread'in) ``task_struct`` nesnesinin içeriğini yeni yaratılan
   ``task_struct`` nesnesine kopyalar.
| **3.** Yeni yaratılan ve kopyalanmış olan ``task_struct`` nesnesinde çeşitli düzeltmeler yapar.

Çekirdeğin öğrenci ödevi gibi olan 0.01 versiyonunda ``kernel/system_call.s`` dosyası içerisindeki ``fork`` sistem
fonksiyonu ``copy_process`` isimli fonksiyonu çağırmaktadır:

.. code-block:: asm
   :force:

   _sys_fork:
       call _find_empty_process
       testl %eax,%eax
       js 1f
       push %gs
       pushl %esi
       pushl %edi
       pushl %ebp
       pushl %eax
       call _copy_process
       addl $20,%esp
   1:  ret

``copy_process`` fonksiyonu da ``kernel/fork.c`` içerisinde şöyle tanımlanmıştır:

.. code-block:: c

    int copy_process(int nr,long ebp,long edi,long esi,long gs,long none,
                     long ebx,long ecx,long edx,
                     long fs,long es,long ds,
                     long eip,long cs,long eflags,long esp,long ss)
    {
        struct task_struct *p;
        int i;
        struct file *f;

        p = (struct task_struct *) get_free_page();
        if (!p)
            return -EAGAIN;
        *p = *current;                      /* NOTE! this doesn't copy the supervisor stack */
        p->state = TASK_RUNNING;
        p->pid = last_pid;
        p->father = current->pid;
        p->counter = p->priority;
        p->signal = 0;
        p->alarm = 0;
        p->leader = 0;                      /* process leadership doesn't inherit */
        p->utime = p->stime = 0;
        p->cutime = p->cstime = 0;
        p->start_time = jiffies;
        p->tss.back_link = 0;
        p->tss.esp0 = PAGE_SIZE + (long) p;
        p->tss.ss0 = 0x10;
        p->tss.eip = eip;
        p->tss.eflags = eflags;
        p->tss.eax = 0;
        p->tss.ecx = ecx;
        p->tss.edx = edx;
        p->tss.ebx = ebx;
        p->tss.esp = esp;
        p->tss.ebp = ebp;
        p->tss.esi = esi;
        p->tss.edi = edi;
        p->tss.es = es & 0xffff;
        p->tss.cs = cs & 0xffff;
        p->tss.ss = ss & 0xffff;
        p->tss.ds = ds & 0xffff;
        p->tss.fs = fs & 0xffff;
        p->tss.gs = gs & 0xffff;
        p->tss.ldt = _LDT(nr);
        p->tss.trace_bitmap = 0x80000000;
        if (last_task_used_math == current)
            __asm__("fnsave %0"::"m" (p->tss.i387));
        if (copy_mem(nr,p)) {
            free_page((long) p);
            return -EAGAIN;
        }
        for (i = 0; i < NR_OPEN; i++)
            if (f = p->filp[i])
                f->f_count++;
        if (current->pwd)
            current->pwd->i_count++;
        if (current->root)
            current->root->i_count++;
        set_tss_desc(gdt+(nr<<1)+FIRST_TSS_ENTRY,&(p->tss));
        set_ldt_desc(gdt+(nr<<1)+FIRST_LDT_ENTRY,&(p->ldt));
        task[nr] = p;                       /* do this last, just in case */
        return last_pid;
    }

Kod kabaca incelendiğinde önce yeni bir ``task_struct`` nesnesinin yaratıldığı görülmektedir:

.. code-block:: c

    p = (struct task_struct *) get_free_page();
    if (!p)
        return -EAGAIN;

Tabii o zamanlar dilimli tahsisat sistemi (slab allocator) olmadığı için ``task_struct`` nesnesi sayfa tahsisatı yoluyla
tahsis edilmiştir. Kodda daha sonra ``fork`` işlemini yapan prosesin ``task_struct`` nesnesinin yeni yaratılan
``task_struct`` nesnesine kopyalandığını görüyoruz:

.. code-block:: c

    *p = *current;    /* NOTE! this doesn't copy the supervisor stack */

Bundan sonra yukarıda da belirttiğimiz gibi artık yeni yaratılan ``task_struct`` nesnesi üzerinde düzeltmeler
yapılmıştır. Zaman içerisinde ayrıntılarda pek çok değişiklik yapılmıştır. Ancak hâlâ çekirdekte bu ana yöntem
izlenmektedir. Biz burada güncel çekirdekleri dikkate alacağız.

Güncel çekirdeklerde yukarıda da belirttiğimiz gibi taban sistem fonksiyonları ``sys_clone`` ve ``sys_clone3``
fonksiyonlarıdır. Kullanıcı modundaki *glibc* kütüphanesinin ``clone`` fonksiyonu da doğrudan ``sys_clone`` sistem
fonksiyonunu çağırmaktadır. Öte yandan yukarıda da gördüğünüz gibi ``sys_clone`` fonksiyonu da aslında ``kernel_clone``
fonksiyonunun bir sarmalayıcısıdır. O halde güncel çekirdeklerdeki yaratım yapan asıl taban fonksiyon ``kernel_clone``
fonksiyonudur.

Güncel çekirdeklerde yukarıda da belirttiğimiz gibi taban sistem fonksiyonları ``sys_clone`` ve ``sys_clone3``
fonksiyonlarıdır. Kullanıcı modundaki *glibc* kütüphanesinin ``clone`` fonksiyonu da doğrudan ``sys_clone`` sistem
fonksiyonunu çağırmaktadır. Öte yandan yukarıda da gördüğünüz gibi ``sys_clone`` fonksiyonu da aslında ``kernel_clone``
fonksiyonunun bir sarmalayıcısıdır. O halde güncel çekirdeklerdeki yaratım yapan asıl taban fonksiyon ``kernel_clone``
fonksiyonudur.

Üst prosesin (ya da thread'ler söz konusu olduğunda thread'i yaratan thread'in) ``task_struct`` yapısı yeni yaratılan
``task_struct`` nesnesine kopyalandığında ``task_struct`` içerisindeki göstericilerin içerisindeki adresler kopyalanmış
olur. Bu tür kopyalamalara *sığ kopyalama (shallow copy)* dendiğini anımsayınız. Örneğin anımsanacağı gibi prosesin
sanal bellek alanına ilişkin bilgiler ``mm_struct`` nesnesi içerisinde tutulmaktadır ve ``task_struct`` içerisindeki
``mm`` göstericisi bu nesneyi göstermektedir. Sığ kopyalama yapıldığında yeni ``task_struct`` nesnesinin ``mm`` elemanı
da aynı nesneyi gösterir hâle gelmektedir:

.. figure:: _static/task-struct-shallow-copy.png
   :align: center
   :width: 70%

Eğer bu sığ kopyalama böyle bırakılırsa bu durumda üst proses ile alt proses aynı bellek alanını kullanır. Bu da thread
anlamına gelmektedir. Çünkü thread'lerin proseslerden en önemli farklılığı (ama tek farklılığı değil) aynı bellek
alanını kullanmasıdır (Ancak thread'lerin ayrı stack'leri olduğunu anımsayınız). Burada bir noktaya dikkatinizi çekmek
istiyoruz. Sığ kopyalama yapılmak istense bile yine kopyalanmış nesneler üzerinde birtakım düzeltmelerin yapılması
gerekebilmektedir. Örneğin pek çok nesnenin bir kullanım sayacı vardır. Kullanım sayacı o nesneyi kaç göstericinin
gösterdiğini belirtmektedir. Sığ kopyalama yapıldıktan sonra nesnenin kullanım sayacının da artırılması gerekmektedir.

İşte ``sys_clone`` fonksiyonunda ve onun çağırdığı ``kernel_clone`` fonksiyonunda hangi ``task_struct`` elemanlarının
sığ kopyalanacağı hangilerinin derin kopyalanacağı fonksiyonun ``flags`` parametresiyle belirtilmektedir.

``kernel_clone`` fonksiyonunun gerçekleştirimini anlayabilmek için önce onun sarmalayıcısı olan ``sys_clone`` sistem
fonksiyonunun işlevselliğini ele alalım. Yukarıda da belirttiğimiz gibi aslında ``sys_clone`` fonksiyonu da *glibc*
kütüphanesinde ``clone`` fonksiyonu tarafından sarmalanmıştır:

.. figure:: _static/clone-call-chain.png
   :align: center
   :width: 75%

``clone`` fonksiyonunun prototipi şöyledir:

.. code-block:: c

    #define _GNU_SOURCE
    #include <sched.h>

    int clone(int (*fn)(void *), void *child_stack, int flags, void *arg, ...
              /* pid_t *ptid, struct user_desc *tls, pid_t *ctid */ );

Prototipin sonundaki ``...`` (ellipsis) atomuna dikkat ediniz. Fonksiyon değişken sayıda argüman alabilmektedir.
Açıklama satırında belirtilen ``ptid``, ``tls`` ve ``ctid`` parametreleri ``flags`` parametresinde ilgili bayraklar
girilmişse fonksiyon tarafından kullanılmaktadır.

Fonksiyonun parametrelerine ilişkin kısa açıklamaları aşağıdaki tabloda veriyoruz:

.. figure:: _static/clone-parametreleri-table.png
   :align: center
   :width: 55%

Fonksiyonun birinci parametresi yeni yaratılacak alt proses ya da thread akışının başlatılacağı fonksiyonu
belirtmektedir. Aslında ``kernel_clone`` fonksiyonunun kullandığı ``kernel_clone_args`` yapısının da ``fn`` isimli bir
elemanı vardır. Ancak bu ``fn`` elemanı ``sys_clone`` ve ``sys_clone3`` sistem fonksiyonları tarafından
doldurulmamaktadır. Bu elemanın ``NULL`` olarak bırakılması
*yeni yaratılan akışın kernel_clone fonksiyonunun bitişinden başlatılacağı yani akışın kullanıcı modundan devam edeceği*
anlamına gelmektedir. Yukarıda da belirttiğimiz gibi ``sys_clone`` ve ``sys_clone3`` (dolayısıyla *glibc* ``clone``
fonksiyonu) bu ``fn`` elemanını doldurmayıp ``NULL`` olarak bırakmaktadır. *glibc* kütüphanesinin ``clone`` fonksiyonuna
adresi geçirilen fonksiyon ise akış sistem fonksiyonundan dönünce ``clone`` fonksiyonunun kendisi tarafından
çağrılmaktadır. ``kernel_clone`` fonksiyonunun kullandığı ``kernel_clone_args`` yapısının ``fn`` elemanı çekirdek
içerisindeki fonksiyonların adreslerini tutmak için bulundurulmuştur. Bu eleman ``kernel_thread`` gibi bazı çekirdek
fonksiyonları tarafından akışın çekirdeğin bir fonksiyonundan başlatılması amacıyla kullanılmaktadır.

*glibc* kütüphanesindeki ``clone`` fonksiyonu sembolik makine dilinde 64 bit Intel mimarisi için şöyle yazılmıştır:

.. code-block:: asm

    ENTRY (__clone)
        testq   %rdi,%rdi          /* fn == NULL ? -> EINVAL */
        jz      SYSCALL_ERROR_LABEL
        testq   %rsi,%rsi          /* stack == NULL ? -> EINVAL */
        jz      SYSCALL_ERROR_LABEL

        andq    $-16, %rsi         /* psABI 16-byte alignment */
        movq    %rcx, -8(%rsi)     /* arg -> new stack */
        subq    $16, %rsi
        movq    %rdi, 0(%rsi)      /* fn  -> new stack */

        movq    %rdx, %rdi         /* flags */
        ...
        movl    $SYS_ify(clone), %eax
        syscall

        testq   %rax,%rax
        jl      SYSCALL_ERROR_LABEL
        jz      L(thread_start)    /* child: rax == 0 */
        ret                        /* parent: rax == child TID */

    L(thread_start):
        xorl    %ebp, %ebp         /* mark outermost frame */
        popq    %rax               /* fn  */
        popq    %rdi               /* arg */
        call    *%rax
        movq    %rax, %rdi         /* fn's return value -> exit status */
        movl    $SYS_ify(exit), %eax
        syscall                    /* exit (thread), not exit_group */

Burada önce ``sys_clone`` sistem fonksiyonu çağrılmıştır. Sistem fonksiyonu geri döndüğünde de parametre olarak verilen
``fn`` fonksiyonu çağrılmıştır. Eğer akış ``fn`` fonksiyonundan geri dönerse bu kez ``sys_exit`` sistem fonksiyonunun
çağrıldığına dikkat ediniz. Yani görüldüğü gibi aslında yeni akış ``sys_clone`` sistem fonksiyonunun sonundan
başlatılmaktadır ve bu ``fn`` fonksiyonunun çağrılması kütüphane tarafından yapılmaktadır.

``clone`` fonksiyonunun ``stack`` parametresi stack alanının sonunun adresini (yani stack alanının en yüksek adresini)
almaktadır. Stack alanının yukarıya doğru büyüdüğünü anımsayınız:

.. figure:: _static/clone-stack-area.png
   :align: center
   :width: 65%

Bu stack alanı ``malloc`` fonksiyonuyla ya da doğrudan ``mmap`` fonksiyonuyla tahsis edilebilir.

Fonksiyonun ``flags`` parametresi hangi ``task_struct`` elemanlarının sığ kopyalanacağını belirtmektedir. Default
durumda ``task_struct`` elemanları derin kopyalanmaktadır. ``flags`` parametresi için kullanılabilecek bayraklar
şunlardır:

.. figure:: _static/clone-flags-table.png
   :align: center
   :width: 60%

Örneğin fonksiyonun ``flags`` parametresine ``CLONE_VM`` bayrağı girilirse yeni yaratılan ``task_struct`` nesnesinin
``mm`` elemanı üst prosesin (ya da thread'in) ``task_struct`` nesnesinin ``mm`` elemanı ile aynı ``mm_struct`` nesnesini
gösteriyor durumda olur. Thread yaratmak için bu bayrak kullanılmaktadır. Örneğin ``CLONE_FILES`` bayrağı
``task_struct`` içerisindeki ``files_struct`` nesnesini gösteren ``files`` elemanının sığ kopyalanacağını yani
paylaşılacağını belirtmektedir. Thread'lerin ayrı bir dosya betimleyici tablosu yoktur. Dolayısıyla thread'ler
yaratırken bu bayrak da girilmektedir. ``CLONE_FS`` üst prosesin (ya da thread'in) ``task_struct`` yapısındaki ``fs``
göstericisinin gösterdiği ``fs_struct`` nesnesinin paylaşılacağını belirtmektedir. ``fs_struct`` içerisinde prosesin kök
dizininin, çalışma dizininin, ``umask`` değerinin tutulduğunu anımsayınız. ``CLONE_SIGHAND`` bayrağı yeni yaratılan
prosesin üst proses ile aynı sinyal eylemlerine sahip olacağını belirtmektedir. Yani üst prosesin sinyal eylemleri
(``sighand_struct`` nesnesi) alt proses tarafından da kullanılmaktadır. ``CLONE_THREAD`` bayrağı yeni yaratılan
``task_struct`` nesnesinin prosesin thread listesine yerleştirilmesi gerektiğini belirtmektedir. Bir thread prosesin
hangi thread'i tarafından yaratılmış olursa olsun yeni yaratılan thread'in ``task_struct`` nesnesinin üst nesnesi
prosesin ana thread'i olmaktadır. ``CLONE_THREAD`` bu etkiyi de yaratmaktadır. Thread'ler ``CLONE_THREAD`` bayrağı
kullanılarak yaratılmaktadır. ``CLONE_PARENT`` bayrağı yeni yaratılan ``task_struct`` nesnesinin üst prosesini,
``clone`` çağrısını yapan proses değil, ``clone`` çağrısını yapan prosesin üst prosesi yapar. Yani yeni yaratılan
``task_struct`` nesnesi ``clone`` çağrısını yapan prosesin alt prosesi değil, kardeşi (sibling) olur. Örneğin B
``task_struct`` nesnesi C ``task_struct`` nesnesini ``clone`` ile yaratıyor olsun. B ``task_struct`` nesnesinin üst
prosesinin A ``task_struct`` nesnesi olduğunu varsayalım. ``CLONE_PARENT`` kullanılmazsa şu durum oluşacaktır:

.. figure:: _static/clone-parent-default-tree.png
   :align: center
   :width: 22%

``CLONE_PARENT`` kullanılırsa durum şöyle olacaktır:

.. figure:: _static/clone-parent-flag-tree.png
   :align: center
   :width: 20%  

``CLONE_THREAD`` bayrağı zaten bu etkiyi de yaratmaktadır. Ancak ``CLONE_THREAD`` aynı zamanda yeni yaratılan
``task_struct`` nesnesini prosesin thread listesine de eklemektedir.

``flags`` parametresinin en düşük anlamlı byte'ı alt proses (ya da thread) bittiğinde onu yaratan prosese (ya da
thread'e) gönderilecek sinyalin numarasını belirtmektedir. Tipik olarak proses yaratımında alt proses sonlandığında üst
prosese ``SIGCHLD`` sinyalini göndermektedir. Eğer en düşük anlamlı byte 0 girilirse alt proses (ya da thread)
sonlandığında üst prosese (ya da thread'e) sinyal göndermemektedir. Örneğin hedef bir thread yaratmaksa ``flags``
parametresinin düşük anlamlı byte'ı 0'da tutulur. Çünkü thread'ler sonlandığında üst thread'e sinyal göndermezler.
Tabii yukarıdaki bayrakların hepsinde düşük anlamlı byte'ların bitleri 0 durumundadır.

Fonksiyonun dördüncü parametresi birinci parametrede girilen fonksiyona geçirilecek argümanı belirtmektedir.

Fonksiyonun geri kalan üç parametresi bazı bayrakların kullanılması durumunda girilmektedir.

Fonksiyon başarı durumunda yaratılan ``task_struct`` nesnesinin PID değerine, başarısızlık durumunda -1  değerine
geri dönmektedir. Burada bir noktaya dikkat ediniz. *glibc* ``clone`` fonksiyonu kendi içerisinde ``sys_clone``
fonksiyonunu çağırmaktadır. ``sys_clone`` fonksiyonu ise tıpkı ``fork`` fonksiyonunda olduğu gibi başarı durumunda üst
proseste alt prosesin PID değeri ile alt proseste  0 değeriyle geri dönmektedir. Ancak *glibc* ``clone`` fonksiyonu
zaten bu durumu ele alıp alt proseste parametresiyle aldığı fonksiyonu çağırmaktadır.

*glibc* kütüphanesinin ``clone`` fonksiyonu yukarıda da belirttiğimiz gibi aslında doğrudan ``sys_clone`` sistem
fonksiyonunu çağırmamaktadır. *glibc* ``clone`` fonksiyonu bir sarma fonksiyon durumundadır. Bizden akışın başlatılacağı
fonksiyonun adresini ve stack adresini istemektedir. Halbuki biz örneğin ``fork`` etkisi yaratmak istediğimizde bu
parametrelerin ``sys_clone`` fonksiyonuna geçirilmesini istemeyiz. Bu durumda kullanıcı modunda bazen bizim *glibc*
``clone`` fonksiyonunu değil doğrudan ``sys_clone`` fonksiyonunu çağırmamız gerekebilir. Ayrıca yukarıda da
belirttiğimiz gibi ``sys_clone3`` isimli daha aşağı seviyeli (yani doğrudan ``kernel_clone`` fonksiyonunun talep ettiği
``kernel_clone_args`` parametresi alan) sistem fonksiyonu da bulunmaktadır. Ancak yukarıda da belirttiğimiz gibi
kullanıcı modundan çağırabileceğimiz ``sys_clone3`` sistem fonksiyonunu sarmalayan bir *glibc* kütüphane fonksiyonu
yoktur. Tabii biz istersek bu sistem fonksiyonunu *glibc* kütüphanesindeki ``syscall`` fonksiyonu yoluyla da
çağırabiliriz. Aşağıda ``syscall`` fonksiyonu yoluyla ``sys_clone`` ve ``sys_clone3`` sistem fonksiyonlarını çağıran
sarma fonksiyon örnekleri verilmiştir:

.. code-block:: c

    pid_t sys_clone_wrapper(unsigned long flags, void *stack, int *parent_tid, int *child_tid, unsigned long tls)
    {
        return (pid_t)syscall(SYS_clone, flags, stack, parent_tid, child_tid, tls);
    }

    pid_t sys_clone3_wrapper(struct clone_args *args, size_t size)
    {
        return (pid_t)syscall(SYS_clone3, args, size);
    }

Buradaki ``clone_args`` yapısı ``<linux/sched.h>`` dosyası içerisinde tanımlanmıştır. ``clone_args`` yapısı çekirdeğin
kullandığı ``kernel_clone_args`` yapısı ile bire bir aynı değildir, ancak ona benzemektedir:

.. code-block:: c

    struct clone_args {
        __aligned_u64 flags;
        __aligned_u64 pidfd;
        __aligned_u64 child_tid;
        __aligned_u64 parent_tid;
        __aligned_u64 exit_signal;
        __aligned_u64 stack;
        __aligned_u64 stack_size;
        __aligned_u64 tls;
        __aligned_u64 set_tid;       /* 5.5 */
        __aligned_u64 set_tid_size;  /* 5.5 */
        __aligned_u64 cgroup;        /* 5.7 */
    };

``sys_clone3`` sistem fonksiyonunun kodunu yukarıda vermiştik. Yeniden anımsatmak istiyoruz:

.. code-block:: c

    SYSCALL_DEFINE2(clone3, struct clone_args __user *, uargs, size_t, size)
    {
        int err;

        struct kernel_clone_args kargs;
        pid_t set_tid[MAX_PID_NS_LEVEL];

    #ifdef __ARCH_BROKEN_SYS_CLONE3
    #warning clone3() entry point is missing, please fix
        return -ENOSYS;
    #endif

        kargs.set_tid = set_tid;

        err = copy_clone_args_from_user(&kargs, uargs, size);
        if (err)
            return err;

        if (!clone3_args_valid(&kargs))
            return -EINVAL;

        return kernel_clone(&kargs);
    }

Görüldüğü gibi ``sys_clone3`` sistem fonksiyonu ``copy_clone_args_from_user`` çağrısı ile ``clone_args`` yapısı
içerisindeki elemanları ``kernel_clone_args`` yapısına yerleştirmektedir.

Burada bir noktaya dikkatinizi çekmek istiyoruz. *glibc* kütüphanesinin ``clone`` fonksiyonunun ``flags`` parametresi ve
``sys_clone`` sistem fonksiyonunun ``flags`` parametresi düşük anlamlı byte'ında üst prosese yollanacak sinyalin
numarasını almaktadır. ``sys_clone`` sistem fonksiyonu bu byte'ı ``kernel_clone_args`` yapısının ``exit_signal``
elemanına atayıp ``kernel_clone`` fonksiyonunu çağırmaktadır. ``sys_clone3`` fonksiyonunun böyle bir ``flags``
parametresi yoktur. Dolayısıyla bu sinyal numarası ``clone_args`` yapısının ``flags`` elemanına değil doğrudan
``exit_signal`` elemanına yerleştirilmelidir.

Şimdi biz ``fork`` işlemini ``clone`` mekanizmasıyla yapmak isteyelim. Bunun için ``sys_clone`` ya da ``sys_clone3``
sistem fonksiyonlarına bir ``CLONE_XXX`` bayrağının girilmesine gerek yoktur. Tek yapılacak şey alt proses sonlandığında
üst prosese ``SIGCHLD`` sinyalinin gönderilmesini sağlamaktır. Yukarıda da belirttiğimiz gibi *glibc* kütüphanesinin
``clone`` sarma fonksiyonu bizden fonksiyon adresi ve stack adresi istemektedir. Halbuki ``fork`` semantiği böyle
değildir. Bu nedenle ``fork`` işlemi için biz *glibc* ``clone`` fonksiyonunu doğrudan kullanamayız. Ancak ``sys_clone``
ve ``sys_clone3`` sistem fonksiyonlarıyla bunu yapabiliriz. ``sys_fork`` sistem fonksiyonunun da zaten aynı
``kernel_clone`` fonksiyonunu çağırdığını anımsayınız:

.. code-block:: c

    SYSCALL_DEFINE0(fork)
    {
        struct kernel_clone_args args = {
            .exit_signal = SIGCHLD,
        };

        return kernel_clone(&args);
    }

Biz ``fork`` işlemini aşağıdaki gibi ``sys_clone3`` sistem fonksiyonunu çağırarak gerçekleştirebiliriz:

.. code-block:: c

    pid_t sys_clone3_wrapper(struct clone_args *args, size_t size)
    {
        return (pid_t)syscall(SYS_clone3, args, size);
    }

    pid_t myfork(void)
    {
        struct clone_args args = {.exit_signal = SIGCHLD};

        return sys_clone3_wrapper(&args, sizeof(args));
    }

Aşağıda örneği bütünsel olarak veriyoruz:

.. code-block:: c

    #define _GNU_SOURCE

    #include <stdio.h>
    #include <stdlib.h>
    #include <sys/syscall.h>
    #include <linux/sched.h>
    #include <unistd.h>
    #include <signal.h>
    #include <sys/wait.h>

    void exit_sys(const char *msg);

    pid_t sys_clone3_wrapper(struct clone_args *args, size_t size)
    {
        return (pid_t)syscall(SYS_clone3, args, size);
    }

    pid_t myfork(void)
    {
        struct clone_args args = {.exit_signal = SIGCHLD};

        return sys_clone3_wrapper(&args, sizeof(args));
    }

    int main(void)
    {
        pid_t pid;

        if ((pid = myfork()) == -1)
            exit_sys("myfork");

        if (pid == 0) {
            printf("child process...\n");
        }
        else {
            printf("parent process...\n");
            if (waitpid(pid, NULL, 0) == -1)
                exit_sys("waitpid");
        }

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

Şimdi de ``sys_clone`` fonksiyonu ile ``fork`` işlemini yapalım. Bunun için ``sys_clone`` fonksiyonunda yalnızca
``flags`` parametresi için ``SIGCHLD`` değerini argüman olarak girip diğer parametreleri 0 ya da ``NULL`` olarak
bırakabiliriz. Örneğin:

.. code-block:: c

    pid_t sys_clone(unsigned long flags, void *stack, int *parent_tid, int *child_tid, unsigned long tls)
    {
        return (pid_t)syscall(SYS_clone, flags, stack, parent_tid, child_tid, tls);
    }

    if ((pid = sys_clone(SIGCHLD, 0, NULL, NULL, 0)) == -1)
        exit_sys("sys_clone");

``sys_clone`` fonksiyonunun aldığı parametreleri ``kernel_clone_args`` yapısına yerleştirerek ``kernel_clone``
fonksiyonunu çağırdığını anımsayınız:

.. code-block:: c

    SYSCALL_DEFINE5(clone, unsigned long, clone_flags, unsigned long, newsp,
                    int __user *, parent_tidptr,
                    int __user *, child_tidptr,
                    unsigned long, tls)
    {
        struct kernel_clone_args args = {
            .flags = (lower_32_bits(clone_flags) & ~CSIGNAL),
            .pidfd = parent_tidptr,
            .child_tid = child_tidptr,
            .parent_tid = parent_tidptr,
            .exit_signal = (lower_32_bits(clone_flags) & CSIGNAL),
            .stack = newsp,
            .tls = tls,
        };

        return kernel_clone(&args);
    }

Aşağıda örneği bütünsel olarak veriyoruz:

.. code-block:: c

    #define _GNU_SOURCE

    #include <stdio.h>
    #include <stdlib.h>
    #include <sys/syscall.h>
    #include <linux/sched.h>
    #include <unistd.h>
    #include <signal.h>
    #include <sys/wait.h>

    void exit_sys(const char *msg);

    pid_t sys_clone_wrapper(unsigned long flags, void *stack, int *parent_tid, int *child_tid, unsigned long tls)
    {
        return (pid_t)syscall(SYS_clone, flags, stack, parent_tid, child_tid, tls);
    }

    pid_t myfork(void)
    {
        return sys_clone_wrapper(SIGCHLD, 0, NULL, NULL, 0);
    }

    int main(void)
    {
        pid_t pid;

        if ((pid = myfork()) == -1)
            exit_sys("myfork");

        if (pid == 0) {
            printf("child process...\n");
        }
        else {
            printf("parent process...\n");
            if (waitpid(pid, NULL, 0) == -1)
                exit_sys("waitpid");
        }

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

Şimdi de *glibc* kütüphanesindeki sarma ``clone`` fonksiyonu ile thread yaratmaya bir örnek verelim. Thread yaratmak
için aşağıdaki ``CLONE_XXX`` bayraklarını kullanabiliriz:

.. code-block:: c

    flags = CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND |
            CLONE_THREAD | CLONE_SYSVSEM |
            CLONE_PARENT_SETTID | CLONE_CHILD_CLEARTID;

Bu bayraklardan görüldüğü gibi yaratılan yeni ``task_struct`` içerisindeki önemli alanlar onu yaratan ``task_struct``
nesnesindeki alanlardan sığ kopyalama yoluyla alınmaktadır. Bu bayraklarla yeni yaratılan thread akışı onu yaratan
akıştaki aynı bellek alanını, aynı dosya sistemi bilgilerini, aynı açık dosyaları kullanmaktadır. Yaratım şöyle
yapılabilir:

.. code-block:: c

    void *stack;
    int flags;
    int pid;

    stack = mmap(NULL, STACK_SIZE, PROT_READ | PROT_WRITE,
                 MAP_PRIVATE | MAP_ANONYMOUS | MAP_STACK, -1, 0);
    if (stack == MAP_FAILED)
        exit_sys("mmap");

    /*
    if ((stack = malloc(STACK_SIZE)) == NULL) {
        fprintf(stderr, "cannot allocate memory!..\n");
        exit(EXIT_FAILURE);
    }
    */

    flags = CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND |
            CLONE_THREAD | CLONE_SYSVSEM |
            CLONE_PARENT_SETTID | CLONE_CHILD_CLEARTID;

    if ((pid = clone(proc_start, (char *)stack + STACK_SIZE, flags, NULL)) == -1)
        exit_sys("clone");

Burada ``stack`` için alan ``mmap`` fonksiyonuyla tahsis edilmiştir. Aslında bu tahsisatı biz ``malloc`` fonksiyonuyla
da yapabilirdik. Zaten ``malloc`` fonksiyonu da 128 KB'tan büyük alanları ``mmap`` ile tahsis etmektedir. ``mmap``
çağrısındaki ``MAP_STACK`` bayrağı da aslında gerekli değildir. Bu bayrağın önemli bir işlevi yoktur. Güncel
çekirdeklerde yalnızca tahsisatın büyük sayfalar (huge pages) kullanılarak yapılmasını engellemektedir.

Burada bir noktaya daha dikkatinizi çekmek istiyoruz. ``CLONE_THREAD`` bayrağı girildiğinde yaratılan akış bir alt
proses durumunda olmadığı için onun beklenmesi de ``wait`` fonksiyonlarıyla yapılamamaktadır. POSIX kütüphanesindeki
``pthread_join`` fonksiyonu bu beklemeyi futex mekanizmasını kullanarak yapmaktadır.

Örneği bütünsel olarak aşapıda veriyoruz:

.. code-block:: c

    #define _GNU_SOURCE

    #include <stdio.h>
    #include <stdlib.h>
    #include <sched.h>
    #include <unistd.h>
    #include <sys/mman.h>

    #define STACK_SIZE    (4096 * 4096)    /* 16 MB */

    int proc_start(void *arg);
    void exit_sys(const char *msg);

    int main(void)
    {
        void *stack;
        int flags;
        int pid;

        stack = mmap(NULL, STACK_SIZE, PROT_READ | PROT_WRITE,
                     MAP_PRIVATE | MAP_ANONYMOUS | MAP_STACK, -1, 0);
        if (stack == MAP_FAILED)
            exit_sys("mmap");

        /*
        if ((stack = malloc(STACK_SIZE)) == NULL) {
            fprintf(stderr, "cannot allocate memory!..\n");
            exit(EXIT_FAILURE);
        }
        */

        flags = CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND |
                CLONE_THREAD | CLONE_SYSVSEM |
                CLONE_PARENT_SETTID | CLONE_CHILD_CLEARTID;

        if ((pid = clone(proc_start, (char *)stack + STACK_SIZE, flags, NULL)) == -1)
            exit_sys("clone");

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);
        }

        return 0;
    }

    int proc_start(void *arg)
    {
        for (int i = 0; i < 10; ++i) {
            printf("created thread: %d\n", i);
            sleep(1);
        }

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

Peki bir thread'i biz *glibc* kütüphanesinin sarma fonksiyonu yerine doğrudan ``sys_clone`` ya da ``sys_clone3`` sistem
fonksiyonlarıyla nasıl yaratabilirdik? Bu sistem fonksiyonları akışı çekirdek içerisinden başlatmaktadır. Dolayısıyla
thread akışının bir fonksiyondan başlatılabilmesi için *glibc* kütüphanesindeki ``clone`` fonksiyonu gibi bir sarma fonksiyonun
yazılması gerekir.

fork ve clone Sistem Fonksiyonlarının Gerçekleştirimi
=====================================================

Şimdi çekirdekte ``sys_fork`` ve ``sys_clone``, ``sys_clone3`` gibi sistem fonksiyonlarının gerçekleştirimi üzerinde
duralım. Daha önce de belirttiğimiz gibi aslında bu sistem fonksiyonları farklı argümanlarla ``kernel_clone``
fonksiyonunu çağırmaktadır. Yani çekirdekteki ana ``clone`` işlevselliği ``kernel_clone`` fonksiyonu tarafından
sağlanmaktadır. Bu fonksiyonun export edilmediğini söylemiştik. ``kernel_clone`` fonksiyonunun parametrik yapısı
şöyledir:

.. code-block:: c

    pid_t kernel_clone(struct kernel_clone_args *args);

Fonksiyonun ``kernel_clone_args`` isimli bir yapı nesnesinin adresini aldığını daha önce de belirtmiştik. Dolayısıyla
aslında ``sys_fork``, ``sys_clone`` ve ``sys_clone3`` sistem fonksiyonları aldıkları parametreleri ``kernel_clone_args``
nesnesine yerleştirip ``kernel_clone`` fonksiyonunu çağırmaktadır. Bu fonksiyonların güncel çekirdeklerdeki
tanımlamalarını tazelemek amacıyla aşağıda yeniden veriyoruz:

.. code-block:: c

    SYSCALL_DEFINE5(clone, unsigned long, clone_flags, unsigned long, newsp,
                    int __user *, parent_tidptr,
                    int __user *, child_tidptr,
                    unsigned long, tls)
    {
        struct kernel_clone_args args = {
            .flags = (lower_32_bits(clone_flags) & ~CSIGNAL),
            .pidfd = parent_tidptr,
            .child_tid = child_tidptr,
            .parent_tid = parent_tidptr,
            .exit_signal = (lower_32_bits(clone_flags) & CSIGNAL),
            .stack = newsp,
            .tls = tls,
        };

        return kernel_clone(&args);
    }

    SYSCALL_DEFINE0(fork)
    {
    #ifdef CONFIG_MMU
        struct kernel_clone_args args = {
            .exit_signal = SIGCHLD,
        };

        return kernel_clone(&args);
    #else
        /* can not support in nommu mode */
        return -EINVAL;
    #endif
    }

    SYSCALL_DEFINE2(clone3, struct clone_args __user *, uargs, size_t, size)
    {
        int err;

        struct kernel_clone_args kargs;
        pid_t set_tid[MAX_PID_NS_LEVEL];

    #ifdef __ARCH_BROKEN_SYS_CLONE3
    #warning clone3() entry point is missing, please fix
        return -ENOSYS;
    #endif

        kargs.set_tid = set_tid;

        err = copy_clone_args_from_user(&kargs, uargs, size);
        if (err)
            return err;

        if (!clone3_args_valid(&kargs))
            return -EINVAL;

        return kernel_clone(&kargs);
    }

``sys_clone3`` fonksiyonunun çağırdığı ``copy_clone_args_from_user`` fonksiyonu kullanıcı alanındaki ``clone_args``
yapısının içeriğini çekirdekteki ``kernel_clone_args`` yapısına kopyalamaktadır.

``kernel_clone`` fonksiyonu başarı durumunda yeni yaratılan ``task_struct`` nesnesinin ``pid`` değerine, başarısızlık
durumunda ise negatif ``errno`` değerine geri dönmektedir.

Konuya girişte de belirttiğimiz gibi ``fork`` ya da ``clone`` işlemleri önce çağrıyı yapan thread'in ``task_struct``
nesnesini yeni oluşturulan ``task_struct`` nesnesine kopyalayıp sonra diğer düzeltme işlemlerini yapmaktadır.
``kernel_clone`` fonksiyonunun temel çağrı zinciri şöyledir:

.. figure:: _static/kernel-clone-call-graph.png
   :width: 85%

Burada ana işlemin ``copy_process`` fonksiyonu tarafından yapıldığını görüyorsunuz. ``copy_process`` fonksiyonu
çağrılmadan önce bazı kontroller yapılmıştır. Güncel çekirdeklerde ``kernel_clone`` fonksiyonu ``kernel/fork.c`` dosyası
içerisinde aşağıdaki gibi tanımlanmıştır:

.. code-block:: c

    pid_t kernel_clone(struct kernel_clone_args *args)
    {
        u64 clone_flags = args->flags;
        struct completion vfork;
        struct pid *pid;
        struct task_struct *p;
        int trace = 0;
        pid_t nr;

        /*
         * Creating an empty mount namespace implies creating a new mount
         * namespace.  Set this before copy_process() so that the
         * CLONE_NEWNS|CLONE_FS mutual exclusion check works correctly.
         */
        if (clone_flags & CLONE_EMPTY_MNTNS) {
            clone_flags |= CLONE_NEWNS;
            args->flags = clone_flags;
        }

        /*
         * For legacy clone() calls, CLONE_PIDFD uses the parent_tid argument
         * to return the pidfd. Hence, CLONE_PIDFD and CLONE_PARENT_SETTID are
         * mutually exclusive. With clone3() CLONE_PIDFD has grown a separate
         * field in struct clone_args and it still doesn't make sense to have
         * them both point at the same memory location. Performing this check
         * here has the advantage that we don't need to have a separate helper
         * to check for legacy clone().
         */
        if ((clone_flags & CLONE_PIDFD) &&
            (clone_flags & CLONE_PARENT_SETTID) &&
            (args->pidfd == args->parent_tid))
            return -EINVAL;

        if (!valid_signal(args->exit_signal))
            return -EINVAL;

        /*
         * Determine whether and which event to report to ptracer.  When
         * called from kernel_thread or CLONE_UNTRACED is explicitly
         * requested, no event is reported; otherwise, report if the event
         * for the type of forking is enabled.
         */
        if (!(clone_flags & CLONE_UNTRACED)) {
            if (clone_flags & CLONE_VFORK)
                trace = PTRACE_EVENT_VFORK;
            else if (args->exit_signal != SIGCHLD)
                trace = PTRACE_EVENT_CLONE;
            else
                trace = PTRACE_EVENT_FORK;

            if (likely(!ptrace_event_enabled(current, trace)))
                trace = 0;
        }

        p = copy_process(NULL, trace, NUMA_NO_NODE, args);
        add_latent_entropy();

        if (IS_ERR(p))
            return PTR_ERR(p);

        /*
         * Do this prior waking up the new thread - the thread pointer
         * might get invalid after that point, if the thread exits quickly.
         */
        trace_sched_process_fork(current, p);

        pid = get_task_pid(p, PIDTYPE_PID);
        nr = pid_vnr(pid);

        if (clone_flags & CLONE_PARENT_SETTID)
            put_user(nr, args->parent_tid);

        if (clone_flags & CLONE_VFORK) {
            p->vfork_done = &vfork;
            init_completion(&vfork);
            get_task_struct(p);
        }

        if (IS_ENABLED(CONFIG_LRU_GEN_WALKS_MMU) && !(clone_flags & CLONE_VM)) {
            /* lock the task to synchronize with memcg migration */
            task_lock(p);
            lru_gen_add_mm(p->mm);
            task_unlock(p);
        }

        wake_up_new_task(p);

        /* forking complete and child started to run, tell ptracer */
        if (unlikely(trace))
            ptrace_event_pid(trace, pid);

        if (clone_flags & CLONE_VFORK) {
            if (!wait_for_vfork_done(p, &vfork))
                ptrace_event_pid(PTRACE_EVENT_VFORK_DONE, pid);
        }

        put_pid(pid);
        return nr;
    }

Fonksiyonda önce bazı ``clone`` bayraklarının ve sonlanma sinyalinin geçerliliğinin kontrol edildiğini görüyorsunuz.
Sonra *trace* işlemleri için belirlemeler yapılmıştır. Ancak yukarıda da belirttiğimiz gibi ana işlevsellik
``copy_process`` fonksiyonu tarafından yapılmaktadır.

``copy_process`` fonksiyonunda önce ``clone`` bayraklarının tutarlı ve geçerli olup olmadığı kontrol edilmiştir.
Sonra ``dup_task_struct`` fonksiyonu çağrılarak yeni bir ``task_struct`` nesnesi yaratılmış, çağrıyı yapan thread'in
``task_struct`` nesnesinin içeriği yeni yaratılan ``task_struct`` nesnesine kopyalanmıştır.

.. code-block:: c

    __latent_entropy struct task_struct *copy_process(
            struct pid *pid,
            int trace,
            int node,
            struct kernel_clone_args *args)
    {
        /* ... */

        p = dup_task_struct(current, node);
        if (!p)
            goto fork_out;

        /* ... */
    }

``dup_task_struct`` fonksiyonuna geçirilen ``current`` göstericisinin o anda çalışmakta olan thread'in
``task_struct`` nesnesini gösterdiğini anımsayınız. Fonksiyona geçirilen ``node`` argümanı yeni ``task_struct``
nesnesinin hangi NUMA düğümünden tahsis edileceğini belirtmektedir. Güncel çekirdeklerde ``dup_task_struct``
fonksiyonu ``kernel/fork.c`` dosyası içerisinde şöyle tanımlanmıştır:

.. code-block:: c

    static struct task_struct *dup_task_struct(struct task_struct *orig, int node)
    {
        struct task_struct *tsk;
        int err;

        if (node == NUMA_NO_NODE)
            node = tsk_fork_get_node(orig);
        tsk = alloc_task_struct_node(node);
        if (!tsk)
            return NULL;

        err = arch_dup_task_struct(tsk, orig);
        if (err)
            goto free_tsk;

        err = alloc_thread_stack_node(tsk, node);
        if (err)
            goto free_tsk;

    #ifdef CONFIG_THREAD_INFO_IN_TASK
        refcount_set(&tsk->stack_refcount, 1);
    #endif
        account_kernel_stack(tsk, 1);

        err = scs_prepare(tsk, node);
        if (err)
            goto free_stack;

    #ifdef CONFIG_SECCOMP
        /*
         * We must handle setting up seccomp filters once we're under
         * the sighand lock in case orig has changed between now and
         * then. Until then, filter must be NULL to avoid messing up
         * the usage counts on the error path calling free_task.
         */
        tsk->seccomp.filter = NULL;
    #endif

        RCU_INIT_POINTER(tsk->exec_state, NULL);

        setup_thread_stack(tsk, orig);
        clear_user_return_notifier(tsk);
        clear_tsk_need_resched(tsk);
        set_task_stack_end_magic(tsk);
        clear_syscall_work_syscall_user_dispatch(tsk);

    #ifdef CONFIG_STACKPROTECTOR
        tsk->stack_canary = get_random_canary();
    #endif
        if (orig->cpus_ptr == &orig->cpus_mask)
            tsk->cpus_ptr = &tsk->cpus_mask;
        dup_user_cpus_ptr(tsk, orig, node);

        /*
         * One for the user space visible state that goes away when reaped.
         * One for the scheduler.
         */
        refcount_set(&tsk->rcu_users, 2);
        /* One for the rcu users */
        refcount_set(&tsk->usage, 1);
    #ifdef CONFIG_BLK_DEV_IO_TRACE
        tsk->btrace_seq = 0;
    #endif
        tsk->splice_pipe = NULL;
        tsk->task_frag.page = NULL;
        tsk->wake_q.next = NULL;
        tsk->worker_private = NULL;

        kcov_task_init(tsk);
        kmsan_task_create(tsk);
        kmap_local_fork(tsk);

    #ifdef CONFIG_FAULT_INJECTION
        tsk->fail_nth = 0;
    #endif

    #ifdef CONFIG_BLK_CGROUP
        tsk->throttle_disk = NULL;
        tsk->use_memdelay = 0;
    #endif

    #ifdef CONFIG_ARCH_HAS_CPU_PASID
        tsk->pasid_activated = 0;
    #endif

    #ifdef CONFIG_MEMCG
        tsk->active_memcg = NULL;
    #endif

    #ifdef CONFIG_X86_BUS_LOCK_DETECT
        tsk->reported_split_lock = 0;
    #endif

    #ifdef CONFIG_SCHED_MM_CID
        tsk->mm_cid.cid = MM_CID_UNSET;
        tsk->mm_cid.active = 0;
        INIT_HLIST_NODE(&tsk->mm_cid.node);
    #endif

    #ifdef CONFIG_BPF_SYSCALL
        RCU_INIT_POINTER(tsk->bpf_storage, NULL);
        tsk->bpf_ctx = NULL;
    #endif
        return tsk;

    free_stack:
        exit_task_stack_account(tsk);
        free_thread_stack(tsk);
    free_tsk:
        free_task_struct(tsk);
        return NULL;
    }

Fonksiyonun temel çağrı zinciri şöyledir:

.. figure:: _static/dup-task-struct-call-chain.png
   :width: 58%

Burada ``alloc_task_struct_node`` fonksiyonu belirtilen NUMA düğümünden ``task_struct`` için oluşturulmuş olan dilim
önbelleğini kullanarak ``task_struct`` nesnesini tahsis etmektedir. Bu fonksiyon da şöyle tanımlanmıştır:

.. code-block:: c

    static inline struct task_struct *alloc_task_struct_node(int node)
    {
        return kmem_cache_alloc_node(task_struct_cachep, GFP_KERNEL, node);
    }

``dup_task_struct`` fonksiyonu içerisinde ``alloc_task_struct_node`` çağrısından sonra ``arch_dup_task_struct``
fonksiyonu çağrılmıştır. İşte işlemi uygulayan thread'in ``task_struct`` nesnesinin yeni ``task_struct`` nesnesine
kopyalanması bu fonksiyon içerisinde yapılmaktadır. ``arch_dup_task_struct`` fonksiyonu farklı mimariler için onlara
özgü birtakım ayrıntıları da göz önüne alacak biçimde ayrı ayrı yazılmıştır. Örneğin x86 için bu fonksiyon şöyle
tanımlanmıştır:

.. code-block:: c

    int arch_dup_task_struct(struct task_struct *dst, struct task_struct *src)
    {
        /* fpu_clone() will initialize the "dst_fpu" memory */
        memcpy_and_pad(dst, arch_task_struct_size, src, sizeof(*dst), 0);

    #ifdef CONFIG_VM86
        dst->thread.vm86 = NULL;
    #endif

        return 0;
    }

Burada görüldüğü gibi işlemi uygulayan thread'in ``task_struct`` nesnesi yeni yaratılan ``task_struct`` nesnesine
``memcpy_and_pad`` fonksiyonuyla kopyalanmaktadır.

Bundan sonra yeni yaratılan thread için ``alloc_thread_stack_node`` fonksiyonu ile çekirdek stack'i için tahsisat
yapılmıştır. Thread'lerin hem kullanıcı alanlarında hem de çekirdek alanlarında stack'leri vardır. Thread akışı bir
sistem fonksiyonu ile çekirdek moduna geçtiğinde bağlamsal geçiş sırasında thread'in stack'i de çekirdek alanında tahsis
edilen çekirdek stack alanını kullanmaya başlamaktadır. Buna stack değişimi *stack switch* de denilmektedir. Eğer bir
stack değişimi olmasaydı akış çekirdek moduna geçtiğinde kullanıcı modundaki stack güvensiz olduğu için sistem
çökertilebilirdi. Thread'lerin çekirdek stack'leri ``task_struct`` yapısının içerisindeki ``stack`` isimli elemanda
tutulmaktadır. Çekirdek stack'leri tipik olarak 2 sayfa (örneğin 8192 byte) büyüklüğünde tahsis edilmektedir.
Thread'lerin kullanıcı alanındaki stack'leri zaten ``fork`` işlemi sırasında üst prosesten alınmaktadır. Yani ``fork``
işlemi sırasında zaten üst prosesin tüm sanal bellek alanı alt prosese kopyalandığı için stack alanı da kopyalanmış
olmaktadır. Tabii buradaki kopyalama *VMA* düzeyindedir. Alt proseste stack kullanılmaya başlandığında özel
eşleme (private mapping) yapıldığı için copy-on-write mekanizması devreye girerek alt prosesin fiziksel stack sayfaları
üst prosesten ayrıştırılmaktadır. Yeni yaratılan thread için çekirdek stack'i tahsis edildikten sonra
``setup_thread_stack`` fonksiyonu ile asıl ``task_struct`` nesnesinin ``thread_info`` yapısı yeni yaratılan
``task_struct`` nesnesinin ``thread_info`` yapısına kopyalanmıştır.

Özetle ``dup_task_struct`` fonksiyonu yeni bir ``task_struct`` nesnesini yaratıp alt proses ya da thread için onu
kullanıma hazır hâle getirmektedir.

Byte Düzeyinde Kopyalanan task_struct Nesnesinin Düzeltilmesi
-------------------------------------------------------------

``copy_process`` fonksiyonunda ``dup_task_struct`` fonksiyonu ile yeni bir ``task_struct`` nesnesi yaratıldıktan ve üst
``task_struct`` nesnesinden bu yeni yaratılan ``task_struct`` nesnesine byte düzeyinde kopyalama yapıldıktan sonra artık sıra
yeni yaratılan ``task_struct`` nesnesinin düzeltilmesine gelmiştir. Daha önce de belirttiğimiz gibi bu düzeltme işlemi
``clone`` bayraklarına bakılarak sığ ya da derin biçimde yapılabilmektedir. ``copy_process`` fonksiyonu içerisinde
``task_struct`` nesnesinin çeşitli alanlarının düzeltmesi ve duruma göre derin biçimde kopyalanması ``copy_xxx``
fonksiyonları yoluyla gerçekleştirilmektedir:

.. figure:: _static/kernel-clone-call-chain.png
   :align: left
   :width: 87%

Bu ``copy`` fonksiyonlarının bazılarını inceleyelim. (Bazı ``copy`` fonksiyonları henüz görmediğimiz konulara ilişkin
olduğu için burada onların ayrıntılarına girmeyeceğiz.)

Yetkisel Bilgilerin Kopyalanması
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Üst task_struct nesnesindeki yetkisel bilgiler yeni yaratılan task_struct nesnesine ``copy_creds`` fonksiyonu tarafından
kopyalanmaktadır. ``copy_creds`` fonksiyonu çağrıyı yapan thread'e ilişkin ``task_struct`` nesnesinin  "gerçek ve etkin 
kullanıcı ve grup ID'leri gibi" yetkisel alanlarını düzeltmektedir. Güncel çekirdeklerde prosesin yetkisel bilgilerinin 
bulunduğu nesnelerin adresleri ``task_struct`` içerisindeki üç farklı elemanda tutulmaktadır:

.. code-block:: c

    struct task_struct {
        /* ... */
        const struct cred __rcu *ptracer_cred;
        const struct cred __rcu *real_cred;         /* Objective and real subjective task credentials (COW): */
        const struct cred __rcu *cred;              /* Effective (overridable) subjective task credentials (COW): */
        /* ... */
    };

Burada çekirdek test işlemlerinde ``cred`` göstericisinin gösterdiği yerdeki yetkisel bilgileri kullanmaktadır. ``cred``
göstericisi normal olarak ``real_cred`` göstericisi ile aynı ``cred`` nesnesini göstermektedir. ``ptracer_cred`` ise
trace işlemi sırasında kullanılacak yetki derecesini belirtmektedir. ``cred`` yapısı ``include/linux/cred.h`` dosyası
içerisinde aşağıdaki gibi tanımlanmıştır:

.. code-block:: c

    struct cred {
        atomic_long_t usage;
        kuid_t uid;                         /* real UID of the task */
        kgid_t gid;                         /* real GID of the task */
        kuid_t suid;                        /* saved UID of the task */
        kgid_t sgid;                        /* saved GID of the task */
        kuid_t euid;                        /* effective UID of the task */
        kgid_t egid;                        /* effective GID of the task */
        kuid_t fsuid;                       /* UID for VFS ops */
        kgid_t fsgid;                       /* GID for VFS ops */
        unsigned securebits;                /* SUID-less security management */
        kernel_cap_t cap_inheritable;       /* caps our children can inherit */
        kernel_cap_t cap_permitted;         /* caps we're permitted */
        kernel_cap_t cap_effective;         /* caps we can actually use */
        kernel_cap_t cap_bset;              /* capability bounding set */
        kernel_cap_t cap_ambient;           /* Ambient capability set */
    #ifdef CONFIG_KEYS
        unsigned char jit_keyring;          /* default keyring to attach requested
                                             * keys to */
        struct key *session_keyring;        /* keyring inherited over fork */
        struct key *process_keyring;        /* keyring private to this process */
        struct key *thread_keyring;         /* keyring private to this thread */
        struct key *request_key_auth;       /* assumed request_key authority */
    #endif
    #ifdef CONFIG_SECURITY
        void *security;                     /* LSM security */
    #endif
        struct user_struct *user;           /* real user ID subscription */
        struct user_namespace *user_ns;     /* user_ns the caps and keyrings are relative to. */
        struct ucounts *ucounts;
        struct group_info *group_info;      /* supplementary groups for euid/fsgid */
        /* RCU deletion */
        union {
            int non_rcu;                    /* Can we skip RCU deletion? */
            struct rcu_head rcu;            /* RCU deletion hook */
        };
    } __randomize_layout;

Görüldüğü gibi bu yapı içerisinde prosesin tüm yetkisel bilgileri bulunmaktadır. Eski çekirdeklerde bu bilgiler doğrudan
``task_struct`` içerisinde tutuluyordu. Linux sistemlerinin *yetenek (capability)* denilen bir özelliği desteklediğinden
bahsetmiştik. Yetenek (capability) klasik UNIX sistemlerinin *ya hep ya hiç* kısıtlayıcılığını ortadan kaldırmak için
Linux sistemlerine sokulmuştur. Bu sayede bir proses *root* olmasa bile (etkin kullanıcı ID'si 0 olmasa bile) bazı
yeteneklere sahip olabilmektedir. ``cred`` yapısı içerisinde prosesin yeteneklerine ilişkin bilgilerin de tutulduğuna
dikkat ediniz.

``copy_creds`` fonksiyonunda ``clone`` bayraklarına da bakılarak işlemi uygulayan ``task_struct`` nesnesindeki
``cred`` ve ``real_cred`` göstericileri yeni ``task_struct`` nesnesine kopyalanmaktadır.

files_struct Nesnesinin Kopyalanması
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``copy_files`` fonksiyonu yaratımı yapan ``task_struct`` nesnesindeki açık dosya bilgilerini yeni yaratılan
``task_struct`` nesnesine ``clone`` bayraklarına bakarak kopyalamaktadır. Anımsanacağı gibi ``task_struct`` nesnesinin
içerisindeki ``files`` göstericisi ``files_struct`` nesnesini gösteriyordu. ``files_struct`` nesnesinin ``fdt`` elemanı
da ``file`` nesnelerinin adreslerini tutan ve ismine *dosya betimleyici tablosu (file descriptor table)* denilen
gösterici dizisinin adresini tutuyordu:

.. figure:: _static/access-to-fdtable.png
   :align: center
   :width: 80%

Dosya betimleyici tablosunu da şekilsel olarak şöyle betimlemiştik:

.. image:: /_static/fd-table.png
   :alt: Dosya Betimleyici Tablosu
   :align: center
   :width: 55%

Yaratımı yapan ``task_struct`` nesnesinin tüm içeriğinin ``arch_dup_task_struct`` fonksiyonu tarafından yeni yaratılan
``task_struct`` nesnesine kopyalandığını belirtmiştik. O halde bu kopyalama sırasında yaratımı yapan ``task_struct``
nesnesinin ``files`` göstericisi de yeni yaratılan ``task_struct`` nesnesinin ``files`` göstericisine kopyalanmaktadır.
Bu sığ kopyalama anlamına gelmektedir. Thread'ler yaratılırken bu sığ kopyalama nesne sayaçları da artırılırsa yeterli
olmaktadır, ancak ``fork`` işlemi yeni bir prosesin yaratılmasına yol açtığı için ``fork`` işlemi sırasında buradaki
bazı nesnelerin de yaratılan proses için kopyalarının oluşturulması gerekmektedir. Örneğin ``fork`` işlemi sırasında
yeni yaratılan ``task_struct`` nesnesi için ayrı bir ``files_struct`` nesnesi yaratılmalı ve ayrı bir ``fd`` dizisi yani
dosya betimleyici tablosu oluşturulmalıdır.

Açık dosya bilgilerinin paylaşılabilirliği için ``clone`` işlemlerinde ``CLONE_FILES`` bayrağının bulundurulduğunu
anımsayınız. Bu bayrak tipik olarak thread yaratımında kullanılmaktadır. Bu bayrak kullanıldığında ``files_struct``
nesnesi sığ kopyalanmaktadır. Yani yeni yaratılan ``task_struct`` nesnesinin ``files`` göstericisi yaratımı yapan
``task_struct`` nesnesindeki ``files`` göstericisi ile aynı ``files_struct`` nesnesini gösterir durumda olur. Böylece
hem yaratımı yapan ``task_struct`` nesnesi hem de yeni yaratılan ``task_struct`` nesnesi aynı dosya bilgilerinin
kullanılmasını sağlayacaktır. (Thread'lerin zaten aynı dosyalar üzerinde işlem yaptığını anımsayınız.) ``copy_files``
fonksiyonu güncel çekirdeklerde şöyle yazılmıştır:

Fonksiyonda önce birkaç kontrol yapılmıştır. Sonra eğer ``CLONE_FILES`` bayrağı set edilmişse yalnızca
``files_struct`` içerisindeki sayaç artırılmıştır:

.. code-block:: c

    if (clone_flags & CLONE_FILES) {
        atomic_inc(&oldf->count);
        return 0;
    }

Eğer ``CLONE_FILES`` bayrağı set edilmemişse bu durumda yaratımı yapan thread'in ``files_struct`` nesnesi ve dosya
betimleyici tablosu ``dup_fd`` fonksiyonu ile kopyalanmıştır. ``dup_fd`` fonksiyonu da şöyle yazılmıştır:

.. code-block:: c

    struct files_struct *dup_fd(struct files_struct *oldf, struct fd_range *punch_hole)
    {
        struct files_struct *newf;
        struct file **old_fds, **new_fds;
        unsigned int open_files, i;
        struct fdtable *old_fdt, *new_fdt;

        newf = kmem_cache_alloc(files_cachep, GFP_KERNEL);
        if (!newf)
            return ERR_PTR(-ENOMEM);

        atomic_set(&newf->count, 1);

        spin_lock_init(&newf->file_lock);
        newf->resize_in_progress = false;
        init_waitqueue_head(&newf->resize_wait);
        newf->next_fd = 0;
        new_fdt = &newf->fdtab;
        new_fdt->max_fds = NR_OPEN_DEFAULT;
        new_fdt->close_on_exec = newf->close_on_exec_init;
        new_fdt->open_fds = newf->open_fds_init;
        new_fdt->full_fds_bits = newf->full_fds_bits_init;
        new_fdt->fd = &newf->fd_array[0];

        spin_lock(&oldf->file_lock);
        old_fdt = files_fdtable(oldf);
        open_files = sane_fdtable_size(old_fdt, punch_hole);

        /*
         * Check whether we need to allocate a larger fd array and fd set.
         */
        while (unlikely(open_files > new_fdt->max_fds)) {
            spin_unlock(&oldf->file_lock);

            if (new_fdt != &newf->fdtab)
                __free_fdtable(new_fdt);

            new_fdt = alloc_fdtable(open_files);
            if (IS_ERR(new_fdt)) {
                kmem_cache_free(files_cachep, newf);
                return ERR_CAST(new_fdt);
            }

            /*
             * Reacquire the oldf lock and a pointer to its fd table
             * who knows it may have a new bigger fd table. We need
             * the latest pointer.
             */
            spin_lock(&oldf->file_lock);
            old_fdt = files_fdtable(oldf);
            open_files = sane_fdtable_size(old_fdt, punch_hole);
        }

        copy_fd_bitmaps(new_fdt, old_fdt, open_files / BITS_PER_LONG);

        old_fds = old_fdt->fd;
        new_fds = new_fdt->fd;

        /*
         * We may be racing against fd allocation from other threads using this
         * files_struct, despite holding ->file_lock.
         *
         * alloc_fd() might have already claimed a slot, while fd_install()
         * did not populate it yet. Note the latter operates locklessly, so
         * the file can show up as we are walking the array below.
         *
         * At the same time we know no files will disappear as all other
         * operations take the lock.
         *
         * Instead of trying to placate userspace racing with itself, we
         * ref the file if we see it and mark the fd slot as unused otherwise.
         */
        for (i = open_files; i != 0; i--) {
            struct file *f = rcu_dereference_raw(*old_fds++);
            if (f) {
                get_file(f);
            } else {
                __clear_open_fd(open_files - i, new_fdt);
            }
            rcu_assign_pointer(*new_fds++, f);
        }
        spin_unlock(&oldf->file_lock);

        /* clear the remainder */
        memset(new_fds, 0, (new_fdt->max_fds - open_files) * sizeof(struct file *));

        rcu_assign_pointer(newf->fdt, new_fdt);

        return newf;
    }

Fonksiyonda önce birkaç kontrol yapılmıştır. Sonra eğer ``CLONE_FILES`` bayrağı set edilmişse yalnızca
``files_struct`` içerisindeki sayaç artırılmıştır:

.. code-block:: c

    if (clone_flags & CLONE_FILES) {
        atomic_inc(&oldf->count);
        return 0;
    }

Eğer ``CLONE_FILES`` bayrağı set edilmemişse bu durumda yaratımı yapan thread'in ``files_struct`` nesnesi ve dosya
betimleyici tablosu ``dup_fd`` fonksiyonu ile kopyalanmıştır. ``dup_fd`` fonksiyonu da şöyle yazılmıştır:

.. code-block:: c

    struct files_struct *dup_fd(struct files_struct *oldf, struct fd_range *punch_hole)
    {
        struct files_struct *newf;
        struct file **old_fds, **new_fds;
        unsigned int open_files, i;
        struct fdtable *old_fdt, *new_fdt;

        newf = kmem_cache_alloc(files_cachep, GFP_KERNEL);
        if (!newf)
            return ERR_PTR(-ENOMEM);

        atomic_set(&newf->count, 1);

        spin_lock_init(&newf->file_lock);
        newf->resize_in_progress = false;
        init_waitqueue_head(&newf->resize_wait);
        newf->next_fd = 0;
        new_fdt = &newf->fdtab;
        new_fdt->max_fds = NR_OPEN_DEFAULT;
        new_fdt->close_on_exec = newf->close_on_exec_init;
        new_fdt->open_fds = newf->open_fds_init;
        new_fdt->full_fds_bits = newf->full_fds_bits_init;
        new_fdt->fd = &newf->fd_array[0];

        spin_lock(&oldf->file_lock);
        old_fdt = files_fdtable(oldf);
        open_files = sane_fdtable_size(old_fdt, punch_hole);

        /*
         * Check whether we need to allocate a larger fd array and fd set.
         */
        while (unlikely(open_files > new_fdt->max_fds)) {
            spin_unlock(&oldf->file_lock);

            if (new_fdt != &newf->fdtab)
                __free_fdtable(new_fdt);

            new_fdt = alloc_fdtable(open_files);
            if (IS_ERR(new_fdt)) {
                kmem_cache_free(files_cachep, newf);
                return ERR_CAST(new_fdt);
            }

            /*
             * Reacquire the oldf lock and a pointer to its fd table
             * who knows it may have a new bigger fd table. We need
             * the latest pointer.
             */
            spin_lock(&oldf->file_lock);
            old_fdt = files_fdtable(oldf);
            open_files = sane_fdtable_size(old_fdt, punch_hole);
        }

        copy_fd_bitmaps(new_fdt, old_fdt, open_files / BITS_PER_LONG);

        old_fds = old_fdt->fd;
        new_fds = new_fdt->fd;

        /*
         * We may be racing against fd allocation from other threads using this
         * files_struct, despite holding ->file_lock.
         *
         * alloc_fd() might have already claimed a slot, while fd_install()
         * did not populate it yet. Note the latter operates locklessly, so
         * the file can show up as we are walking the array below.
         *
         * At the same time we know no files will disappear as all other
         * operations take the lock.
         *
         * Instead of trying to placate userspace racing with itself, we
         * ref the file if we see it and mark the fd slot as unused otherwise.
         */
        for (i = open_files; i != 0; i--) {
            struct file *f = rcu_dereference_raw(*old_fds++);
            if (f) {
                get_file(f);
            } else {
                __clear_open_fd(open_files - i, new_fdt);
            }
            rcu_assign_pointer(*new_fds++, f);
        }
        spin_unlock(&oldf->file_lock);

        /* clear the remainder */
        memset(new_fds, 0, (new_fdt->max_fds - open_files) * sizeof(struct file *));

        rcu_assign_pointer(newf->fdt, new_fdt);

        return newf;
    }

Bu noktada önce ``files_struct`` ve ``fdtable`` yapılarını anımsatmak istiyoruz:

.. code-block:: c

    struct files_struct {
        /*
         * read mostly part
         */
        atomic_t count;
        bool resize_in_progress;
        wait_queue_head_t resize_wait;

        struct fdtable __rcu *fdt;
        struct fdtable fdtab;
        /*
         * written part on a separate cache line in SMP
         */
        spinlock_t file_lock ____cacheline_aligned_in_smp;
        unsigned int next_fd;
        unsigned long close_on_exec_init[1];
        unsigned long open_fds_init[1];
        unsigned long full_fds_bits_init[1];
        struct file __rcu * fd_array[NR_OPEN_DEFAULT];
    };

    struct fdtable {
        unsigned int max_fds;
        struct file __rcu **fd;                 /* current fd array */
        unsigned long *close_on_exec;
        unsigned long *open_fds;
        unsigned long *full_fds_bits;
        struct rcu_head rcu;
    };

``dup_fd`` fonksiyonunda önce yeni bir ``files_struct`` nesnesi tahsis edilmiştir:

.. code-block:: c

    newf = kmem_cache_alloc(files_cachep, GFP_KERNEL);
    if (!newf)
        return ERR_PTR(-ENOMEM);

Tahsisatın ``files_struct`` nesnelerine ilişkin dilim önbelleğinden yapıldığına dikkat ediniz. Sonra tahsis edilen
``files_struct`` nesnesinin elemanlarına ilkdeğerleri verilmiştir:

.. code-block:: c

    atomic_set(&newf->count, 1);

    spin_lock_init(&newf->file_lock);
    newf->resize_in_progress = false;
    init_waitqueue_head(&newf->resize_wait);
    newf->next_fd = 0;

Anımsanacağı gibi çekirdek aslında dosya betimleyici tablosunun yerini ``fdt`` göstericisinden hareketle tespit
etmektedir. ``dup_fd`` fonksiyonu içerisinde ``new_fdt`` göstericisi yeni tahsis edilen ``files_struct`` nesnesindeki
``fdtab`` elemanını gösterir hâle getirilmiştir:

.. code-block:: c

    new_fdt = &newf->fdtab;

Sonra ``fdtable`` nesnesinin elemanlarına ilk değerleri verilmiştir:

.. code-block:: c

    new_fdt = &newf->fdtab;
    new_fdt->max_fds = NR_OPEN_DEFAULT;
    new_fdt->close_on_exec = newf->close_on_exec_init;
    new_fdt->open_fds = newf->open_fds_init;
    new_fdt->full_fds_bits = newf->full_fds_bits_init;
    new_fdt->fd = &newf->fd_array[0];

Burada bir noktaya dikkat ediniz. Aslında ``fork`` işlemini yapan prosesin dosya betimleyici tablosu büyütülmüş olduğu
için buradaki göstericiler başlangıç nesnelerinden kopmuş da olabilir. ``dup_fd`` fonksiyonunda daha sonra bu durum da
göz önünde bulundurulup düzeltmeler yapılmaktadır. Önce eski küçük tablo kullanılacakmış gibi işlemlere başlanıp sonra
düzeltme işleminin yapılmasının zaman kaybı oluşturacağını düşünebilirsiniz. Ancak tek hamlede son durumun
oluşturulmasının başka maliyetleri de söz konusu olmaktadır. Bu başlangıç nesnelerinin ``long`` türünün bit uzunluğu
olan değerde olduğunu anımsayınız (yani 32 bit sistemlerde 32, 64 bit sistemlerde 64). Sıradan programların çoğu 64
dosyadan daha fazla dosyayı açık tutmamaktadır.

``dup_fd`` fonksiyonunda daha sonra üst prosesin dosya betimleyici tablosunun gerçek uzunluğu tespit edilmiştir:

.. code-block:: c

    old_fdt = files_fdtable(oldf);
    open_files = sane_fdtable_size(old_fdt, punch_hole);

Bundan sonra üst prosesin dosya betimleyici tablosu alt prosesin başlangıçta yaratılan dosya betimleyici tablosundan
büyükse alt prosesteki tablo genişletilmiştir:

.. code-block:: c

    /* ... */
    while (unlikely(open_files > new_fdt->max_fds)) {
        spin_unlock(&oldf->file_lock);

        if (new_fdt != &newf->fdtab)
            __free_fdtable(new_fdt);

        new_fdt = alloc_fdtable(open_files);
        if (IS_ERR(new_fdt)) {
            kmem_cache_free(files_cachep, newf);
            return ERR_CAST(new_fdt);
        }

        /*
         * Reacquire the oldf lock and a pointer to its fd table
         * who knows it may have a new bigger fd table. We need
         * the latest pointer.
         */
        spin_lock(&oldf->file_lock);
        old_fdt = files_fdtable(oldf);
        open_files = sane_fdtable_size(old_fdt, punch_hole);
    }
    /* ... */

Burada neden ``if`` yerine ``while`` döngüsünün kullanıldığını merak edebilirsiniz. spinlock kilidi bırakılınca üst
prosesin bir thread'i o sırada yeni bir dosya yaratıp bu tabloları büyütmüş olabilir. Tabii ``unlikely`` derleyici
direktifinden de anlaşılacağı gibi bu durumun gerçekleşme olasılığı çok düşüktür.

Sonra üst prosesin dosya betimleyici tablosunun bilgileri alt prosese kopyalanmıştır:

.. code-block:: c

    /* ... */
    copy_fd_bitmaps(new_fdt, old_fdt, open_files / BITS_PER_LONG);

    old_fds = old_fdt->fd;
    new_fds = new_fdt->fd;

    for (i = open_files; i != 0; i--) {
        struct file *f = rcu_dereference_raw(*old_fds++);
        if (f) {
            get_file(f);
        } else {
            __clear_open_fd(open_files - i, new_fdt);
        }
        rcu_assign_pointer(*new_fds++, f);
    }
    /* ... */

``get_file`` fonksiyonunun dosya nesnesinin sayacını da artırdığını anımsayınız.

fs_struct Nesnesinin Kopyalanması
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Üst prosesin ``task_struct`` öğelerinin alt prosese kopyalanma işleminin ``copy_process`` fonksiyonundaki ``copy_xxx``
fonksiyonlarıyla yapıldığını belirtmiştik. Üst prosesin çalışma dizini gibi, kök dizini gibi, umask değeri gibi dosya
sistemine ilişkin bilgilerin ``task_struct`` yapısındaki ``fs_struct`` türünden ``fs`` gösterici elemanında tutulduğunu
anımsayınız:

.. code-block:: c

    struct task_struct {
        /* ... */

        struct fs_struct *fs;

        /* ... */
    };

Çekirdeğin bu kitap yazıldığı zamandaki stabil olmayan 7.3 versiyonunda ``fs`` göstericisinin yanı sıra ``real_fs``
göstericisi de ``task_struct`` yapısına eklenmiştir. Biz burada ``real_fs`` elemanı üzerinde durmayacağız. Ancak bunlar
zaten normalde aynı nesneyi göstermektedir. Bunların ayrışması tek bir özel durumda mümkün olmaktadır.

Güncel çekirdeklerdeki ``fs_struct`` yapısını anımsatmak istiyoruz:

.. code-block:: c

    struct fs_struct {
        int users;
        seqlock_t seq;
        int umask;
        int in_exec;
        struct path root, pwd;
    } __randomize_layout;

``fork``/``clone`` işlemi sırasında bu nesnenin üst ``task_struct`` nesnesinden yeni yaratılan ``task_struct`` nesnesine 
kopyalanması ``copy_process`` fonksiyonundaki ``copy_fs`` fonksiyonu tarafından yapılmaktadır. Güncel çekirdeklerde bu 
fonksiyon ``kernel/fork.c`` dosyasında şöyle tanımlanmıştır:

.. code-block:: c

    static int copy_fs(u64 clone_flags, struct task_struct *tsk)
    {
        struct fs_struct *fs = current->fs;

        if (clone_flags & CLONE_FS) {
            /* tsk->fs is already what we want */
            read_seqlock_excl(&fs->seq);
            /* "users" and "in_exec" locked for check_unsafe_exec() */
            if (fs->in_exec) {
                read_sequnlock_excl(&fs->seq);
                return -EAGAIN;
            }
            fs->users++;
            read_sequnlock_excl(&fs->seq);
            return 0;
        }
        tsk->fs = copy_fs_struct(fs);
        if (!tsk->fs)
            return -ENOMEM;
        return 0;
    }

Fonksiyonun başında üst ``task_struct`` nesnesinin ``fs_struct`` elemanının adresi ``fs`` değişkenine yerleştirilmiştir.
Daha sonra düzeltme işlemi ``CLONE_FS`` bayrağına bakılarak yapılmıştır:

.. code-block:: c

    /* ... */
    if (clone_flags & CLONE_FS) {
        /* tsk->fs is already what we want */
        read_seqlock_excl(&fs->seq);
        /* "users" and "in_exec" locked for check_unsafe_exec() */
        if (fs->in_exec) {
            read_sequnlock_excl(&fs->seq);
            return -EAGAIN;
        }
        fs->users++;
        read_sequnlock_excl(&fs->seq);
        return 0;
    }
    tsk->fs = copy_fs_struct(fs);
    /* ... */

Görüldüğü gibi ``CLONE_FS`` bayrağı belirtilmişse yalnızca nesnedeki ``users`` sayacı artırılmıştır. Eğer ``CLONE_FS``
bayrağı belirtilmemişse ``copy_fs_struct`` fonksiyonu ile yeni bir ``fs_struct`` nesnesi yaratılıp içerik kopyalaması
yapılmıştır. ``copy_fs_struct`` fonksiyonu da şöyle yazılmıştır:

.. code-block:: c

    struct fs_struct *copy_fs_struct(struct fs_struct *old)
    {
        struct fs_struct *fs = kmem_cache_alloc(fs_cachep, GFP_KERNEL);

        /* We don't need to lock fs - think why ;-) */
        if (fs) {
            fs->users = 1;
            fs->in_exec = 0;
            seqlock_init(&fs->seq);
            fs->umask = old->umask;

            read_seqlock_excl(&old->seq);
            fs->root = old->root;
            path_get(&fs->root);
            fs->pwd = old->pwd;
            path_get(&fs->pwd);
            read_sequnlock_excl(&old->seq);
        }
        return fs;
    }

Burada önce ``fs_struct`` nesnesi dilim önbelleğinden tahsis edilerek içerik kopyalaması yapılmıştır.

Sanal Bellek Alanının Kopyalanması
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Şimdi de ``fork``/``clone`` işlemi sırasında yeni yaratılan ``task_struct`` nesnesinin sanal bellek alanının nasıl
düzeltildiğine bakalım. Bu işlem ``copy_process`` fonksiyonu içerisindeki ``copy_mm`` fonksiyonu tarafından
yapılmaktadır. Anımsanacağı gibi prosesin tüm sanal bellek alanına ilişkin bilgiler ``task_struct`` içerisindeki ``mm``
ve ``active_mm`` göstericilerinin gösterdiği yerdeki ``mm_struct`` nesnesinde saklanıyordu:

.. code-block:: c

    struct task_struct {
        /* ... */
        struct mm_struct *mm;
        struct mm_struct *active_mm;
        /* ... */
    };

Bu iki göstericinin istisna bazı durumlar dışında aynı nesneyi gösterdiğini anımsayınız.

Prosesin sanal bellek alanına ilişkin bölgelere *VMA* (Virtual Memory Area) dendiğini anımsayınız. Bu *VMA* nesneleri de
güncel çekirdeklerde *maple ağacı* yoluyla tutuluyordu.

``copy_mm`` fonksiyonunun çağrı zinciri şöyledir:

.. figure:: _static/copy-mm-call-chain.png
   :width: 80%

``copy_mm`` fonksiyonu güncel çekirdeklerde şöyle yazılmıştır:

.. code-block:: c

    static int copy_mm(u64 clone_flags, struct task_struct *tsk)
    {
        struct mm_struct *mm, *oldmm;

        tsk->min_flt = tsk->maj_flt = 0;
        tsk->nvcsw = tsk->nivcsw = 0;
    #ifdef CONFIG_DETECT_HUNG_TASK
        tsk->last_switch_count = tsk->nvcsw + tsk->nivcsw;
        tsk->last_switch_time = 0;
    #endif

        tsk->mm = NULL;
        tsk->active_mm = NULL;

        /*
         * Are we cloning a kernel thread?
         *
         * We need to steal a active VM for that..
         */
        oldmm = current->mm;
        if (!oldmm)
            return 0;

        if (clone_flags & CLONE_VM) {
            mmget(oldmm);
            mm = oldmm;
        } else {
            mm = dup_mm(tsk, current->mm);
            if (!mm)
                return -ENOMEM;
        }

        tsk->mm = mm;
        tsk->active_mm = mm;
        sched_cache_fork(tsk);
        return 0;
    }

Fonksiyonun ``tsk`` parametresi alt ``task_struct`` nesnesini belirtmektedir. Üst ``task_struct`` nesnesinin ``mm``
göstericisi yerel ``oldmm`` değişkenine atanmıştır:

.. code-block:: c

    oldmm = current->mm;

Sonra ``CLONE_VM`` bayrağına bakılmıştır. Bu bayrak set edilmişse (thread yaratımındaki tipik durum) yeni bir ``mm`` nesnesi 
yaratılmayacak, alt ``task_struct`` nesnesinin ``mm`` göstericisi üst ``task_struct`` nesnesinin ``mm`` göstericisi ile aynı 
nesneyi gösterecektir:

.. code-block:: c

    if (clone_flags & CLONE_VM) {
        mmget(oldmm);
        mm = oldmm;
    } else {
        mm = dup_mm(tsk, current->mm);
        if (!mm)
            return -ENOMEM;
    }

``mmget`` fonksiyonu ``mm_struct`` nesnesindeki sayacı da artırmaktadır. Koddan da görüldüğü gibi ``CLONE_VM`` bayrağı
set edilmemişse (``if`` deyiminin ``else`` kısmı) ``dup_mm`` fonksiyonuyla içerik kopyalaması (derin kopyalama)
yapılmaktadır. Daha sonra da ``task_struct`` elemanları güncellenmiştir:

.. code-block:: c

    tsk->mm = mm;
    tsk->active_mm = mm;

Burada asıl kopyalamayı yapan fonksiyonun ``dup_mm`` olduğuna dikkat ediniz. ``dup_mm`` fonksiyonu kopyalamayı dört
aşamada yapmaktadır:

1. Bütünsel kopyalama
2. Düzeltme işlemi
3. İçerik kopyalaması (derin kopyalama)
4. Son rötuşlar

Güncel çekirdeklerde bu fonksiyon ``kernel/fork.c`` dosyası içerisinde şöyle yazılmıştır:

.. code-block:: c

    static struct mm_struct *dup_mm(struct task_struct *tsk,
                                    struct mm_struct *oldmm)
    {
        struct mm_struct *mm;
        int err;

        mm = allocate_mm();
        if (!mm)
            goto fail_nomem;

        memcpy(mm, oldmm, sizeof(*mm));

        if (!mm_init(mm, tsk))
            goto fail_nomem;

        uprobe_start_dup_mmap();
        err = dup_mmap(mm, oldmm);
        if (err)
            goto free_pt;
        uprobe_end_dup_mmap();

        mm->hiwater_rss = get_mm_rss(mm);
        mm->hiwater_vm = mm->total_vm;

        if (mm->binfmt && !try_module_get(mm->binfmt->module))
            goto free_pt;

        return mm;

    free_pt:
        /* don't put binfmt in mmput, we haven't got module yet */
        mm->binfmt = NULL;
        mm_init_owner(mm, NULL);
        mmput(mm);
        if (err)
            uprobe_end_dup_mmap();

    fail_nomem:
        return NULL;
    }

Fonksiyon içerisinde önce ``allocate_mm`` fonksiyonu ile ``mm_struct`` için oluşturulmuş dilim önbelleğinden
``mm_struct`` nesnesi tahsis edilmiştir. Fonksiyonda daha sonra üst prosesin ``mm_struct`` nesnesi yeni tahsis edilen
nesneye ``memcpy`` fonksiyonuyla kopyalanmıştır:

.. code-block:: c

    memcpy(mm, oldmm, sizeof(*mm));

Düzeltmeler bundan sonra uygulanmaktadır. Fonksiyonda önce ``kernel/fork.c`` dosyasındaki ``mm_init`` fonksiyonunda yeni
yaratılan ``mm_struct`` nesnesine ilkdeğerleri verilmiştir:

.. code-block:: c

    static struct mm_struct *mm_init(struct mm_struct *mm, struct task_struct *p)
    {
        mt_init_flags(&mm->mm_mt, MM_MT_FLAGS);
        mt_set_external_lock(&mm->mm_mt, &mm->mmap_lock);
        atomic_set(&mm->mm_users, 1);
        atomic_set(&mm->mm_count, 1);
        seqcount_init(&mm->write_protect_seq);
        mmap_init_lock(mm);
        INIT_LIST_HEAD(&mm->mmlist);
        mm_pgtables_bytes_init(mm);
        mm->map_count = 0;
        mm->locked_vm = 0;
        atomic64_set(&mm->pinned_vm, 0);
        memset(&mm->rss_stat, 0, sizeof(mm->rss_stat));
        spin_lock_init(&mm->page_table_lock);
        spin_lock_init(&mm->arg_lock);
        mm_init_cpumask(mm);
        mm_init_aio(mm);
        mm_init_owner(mm, p);
        mm_pasid_init(mm);
        RCU_INIT_POINTER(mm->exe_file, NULL);
        mmu_notifier_subscriptions_init(mm);
        init_tlb_flush_pending(mm);
    #if defined(CONFIG_TRANSPARENT_HUGEPAGE) && !defined(CONFIG_SPLIT_PMD_PTLOCKS)
        mm->pmd_huge_pte = NULL;
    #endif
        mm_init_uprobes_state(mm);
        hugetlb_count_init(mm);
        futex_mm_init(mm);

        mm_flags_clear_all(mm);
        if (current->mm) {
            unsigned long flags = __mm_flags_get_word(current->mm);

            __mm_flags_overwrite_word(mm, mmf_init_legacy_flags(flags));
            mm->def_flags = current->mm->def_flags & VM_INIT_DEF_MASK;
        } else {
            __mm_flags_overwrite_word(mm, coredump_filter);
            mm->def_flags = 0;
        }

        if (mm_alloc_pgd(mm))
            goto fail_mm_init;

        if (mm_alloc_id(mm))
            goto fail_noid;

        if (init_new_context(p, mm))
            goto fail_nocontext;

        if (mm_alloc_cid(mm, p))
            goto fail_cid;

        if (mm_alloc_sched(mm))
            goto fail_sched;

        if (percpu_counter_init_many(mm->rss_stat, 0, GFP_KERNEL_ACCOUNT,
                                     NR_MM_COUNTERS))
            goto fail_pcpu;

        lru_gen_init_mm(mm);
        return mm;

    fail_pcpu:
        mm_destroy_sched(mm);
    fail_sched:
        mm_destroy_cid(mm);
    fail_cid:
        destroy_context(mm);
    fail_nocontext:
        mm_free_id(mm);
    fail_noid:
        mm_free_pgd(mm);
    fail_mm_init:
        free_mm(mm);
        return NULL;
    }

Burada maple ağacı gibi asıl kopyalamalar ``dup_mmap`` fonksiyonunda yapılmıştır. Güncel çekirdeklerde bu fonksiyon
``mm/mmap.c`` dosyası içerisinde şöyle yazılmıştır:

.. code-block:: c

    __latent_entropy int dup_mmap(struct mm_struct *mm, struct mm_struct *oldmm)
    {
        struct vm_area_struct *mpnt, *tmp;
        int retval;
        unsigned long charge = 0;
        LIST_HEAD(uf);
        VMA_ITERATOR(vmi, mm, 0);

        if (mmap_write_lock_killable(oldmm))
            return -EINTR;
        flush_cache_dup_mm(oldmm);
        uprobe_dup_mmap(oldmm, mm);
        /*
         * Not linked in yet - no deadlock potential:
         */
        mmap_write_lock_nested(mm, SINGLE_DEPTH_NESTING);

        /* No ordering required: file already has been exposed. */
        dup_mm_exe_file(mm, oldmm);

        mm->total_vm = oldmm->total_vm;
        mm->data_vm = oldmm->data_vm;
        mm->exec_vm = oldmm->exec_vm;
        mm->stack_vm = oldmm->stack_vm;

        /* Use __mt_dup() to efficiently build an identical maple tree. */
        retval = __mt_dup(&oldmm->mm_mt, &mm->mm_mt, GFP_KERNEL);
        if (unlikely(retval))
            goto out;

        mt_clear_in_rcu(vmi.mas.tree);
        for_each_vma(vmi, mpnt) {
            struct file *file;

            retval = vma_start_write_killable(mpnt);
            if (retval < 0)
                goto loop_out;
            if (mpnt->vm_flags & VM_DONTCOPY) {
                retval = vma_iter_clear_gfp(&vmi, mpnt->vm_start,
                                            mpnt->vm_end, GFP_KERNEL);
                if (retval)
                    goto loop_out;

                vm_stat_account(mm, mpnt->vm_flags, -vma_pages(mpnt));
                continue;
            }
            charge = 0;
            if (mpnt->vm_flags & VM_ACCOUNT) {
                unsigned long len = vma_pages(mpnt);

                if (security_vm_enough_memory_mm(oldmm, len)) /* sic */
                    goto fail_nomem;
                charge = len;
            }

            tmp = vm_area_dup(mpnt);
            if (!tmp)
                goto fail_nomem;
            retval = vma_dup_policy(mpnt, tmp);
            if (retval)
                goto fail_nomem_policy;
            tmp->vm_mm = mm;
            retval = dup_userfaultfd(tmp, &uf);
            if (retval)
                goto fail_nomem_anon_vma_fork;
            if (tmp->vm_flags & VM_WIPEONFORK) {
                /*
                 * VM_WIPEONFORK gets a clean slate in the child.
                 * Don't prepare anon_vma until fault since we don't
                 * copy page for current vma.
                 */
                tmp->anon_vma = NULL;
            } else if (anon_vma_fork(tmp, mpnt))
                goto fail_nomem_anon_vma_fork;
            vm_flags_clear(tmp, VM_LOCKED_MASK);
            /*
             * Copy/update hugetlb private vma information.
             */
            if (is_vm_hugetlb_page(tmp))
                hugetlb_dup_vma_private(tmp);

            /*
             * Link the vma into the MT. After using __mt_dup(), memory
             * allocation is not necessary here, so it cannot fail.
             */
            vma_iter_bulk_store(&vmi, tmp);

            mm->map_count++;

            if (tmp->vm_ops && tmp->vm_ops->open)
                tmp->vm_ops->open(tmp);

            file = tmp->vm_file;
            if (file) {
                struct address_space *mapping = file->f_mapping;

                get_file(file);
                i_mmap_lock_write(mapping);
                if (vma_is_shared_maywrite(tmp))
                    mapping_allow_writable(mapping);
                flush_dcache_mmap_lock(mapping);
                /* insert tmp into the share list, just after mpnt */
                vma_interval_tree_insert_after(tmp, mpnt,
                                               &mapping->i_mmap);
                flush_dcache_mmap_unlock(mapping);
                i_mmap_unlock_write(mapping);
            }

            if (!(tmp->vm_flags & VM_WIPEONFORK))
                retval = copy_page_range(tmp, mpnt);

            if (retval) {
                mpnt = vma_next(&vmi);
                goto loop_out;
            }
        }
        /* a new mm has just been created */
        retval = arch_dup_mmap(oldmm, mm);
    loop_out:
        vma_iter_free(&vmi);
        if (!retval) {
            mt_set_in_rcu(vmi.mas.tree);
            ksm_fork(mm, oldmm);
            khugepaged_fork(mm, oldmm);
        } else {
            unsigned long end;

            /*
             * The entire maple tree has already been duplicated, but
             * replacing the vmas failed at mpnt (which could be NULL if
             * all were allocated but the last vma was not fully set up).
             * Use the start address of the failure point to clean up the
             * partially initialized tree.
             */
            if (!mm->map_count) {
                /* zero vmas were written to the new tree. */
                end = 0;
            } else if (mpnt) {
                /* partial tree failure */
                end = mpnt->vm_start;
            } else {
                /* All vmas were written to the new tree */
                end = ULONG_MAX;
            }

            /* Hide mm from oom killer because the memory is being freed */
            mm_flags_set(MMF_OOM_SKIP, mm);
            if (end) {
                vma_iter_set(&vmi, 0);
                tmp = vma_next(&vmi);
                UNMAP_STATE(unmap, &vmi, /* first = */ tmp,
                            /* vma_start = */ 0, /* vma_end = */ end,
                            /* prev = */ NULL, /* next = */ NULL);

                /*
                 * Don't iterate over vmas beyond the failure point for
                 * both unmap_vma() and free_pgtables().
                 */
                unmap.tree_end = end;
                flush_cache_mm(mm);
                unmap_region(&unmap);
                charge = tear_down_vmas(mm, &vmi, tmp, end);
                vm_unacct_memory(charge);
            }
            __mt_destroy(&mm->mm_mt);
            /*
             * The mm_struct is going to exit, but the locks will be dropped
             * first.  Set the mm_struct as unstable is advisable as it is
             * not fully initialised.
             */
            mm_flags_set(MMF_UNSTABLE, mm);
        }
    out:
        mmap_write_unlock(mm);
        flush_tlb_mm(oldmm);
        mmap_write_unlock(oldmm);
        if (!retval)
            dup_userfaultfd_complete(&uf);
        else
            dup_userfaultfd_fail(&uf);
        return retval;

    fail_nomem_anon_vma_fork:
        mpol_put(vma_policy(tmp));
    fail_nomem_policy:
        vm_area_free(tmp);
    fail_nomem:
        retval = -ENOMEM;
        vm_unacct_memory(charge);
        goto loop_out;
    }

Fonksiyon oldukça uzundur. Fonksiyonda önce *VMA*'ların temel bilgileri alt ``task_struct`` nesnesine kopyalanmıştır:

.. code-block:: c

    /* ... */
    mm->total_vm = oldmm->total_vm;
    mm->data_vm = oldmm->data_vm;
    mm->exec_vm = oldmm->exec_vm;
    mm->stack_vm = oldmm->stack_vm;
    /* ... */

Üst ``task_struct`` nesnesinin maple ağacı alt ``task_struct`` nesnesine ``__mt_dup`` fonksiyonunda kopyalanmıştır. Bu
fonksiyon üst ``task_struct`` nesnesinin maple ağacının her düğümünü alt ``task_struct`` nesnesinde oluşturmaktadır.
Ancak yaprak düğümlerin gösterdiği *VMA* nesnelerinin kopyalarını çıkartmamaktadır. *VMA* nesnelerinin kopyaları
aşağıdaki döngü içerisinde yapılmaktadır:

.. code-block:: c

    for_each_vma(vmi, mpnt) {
        /* ... */
    }

Sonuç olarak eğer ``CLONE_VM`` bayrağı girilmemişse yeni yaratılan alt ``task_struct`` nesnesinin maple ağacı üst
``task_struct`` nesnesinin maple ağacı ile derin kopyalama yoluyla hemen hemen aynı (ama tamamen olmayabilir) duruma
getirilmektedir. Burada istisnai bir noktaya dikkatinizi çekmek istiyoruz. Çekirdek bazı *VMA*'ları ``VM_DONTCOPY``
biçiminde işaretlemekte ve bu biçimde işaretlenmiş olan *VMA*'ları alt ``task_struct`` nesnesine kopyalamamaktadır.

``copy_mm`` fonksiyonu sonrasında üst ve alt ``task_struct`` nesnelerinin belirttiği sanal bellek alanlarının ne hâle
geldiğini aşağıdaki şekille gösterebiliriz:

.. figure:: _static/fork-address-space-comparison.png
   :align: center
   :width: 70%

Burada bir noktaya dikkat ediniz. ``fork`` işlemini genellikle ``exec`` işlemi izlemektedir. ``exec`` işlemi sırasında
da prosesin bütün sanal bellek alanı ortadan kaldırılmaktadır. Bugün UNIX türevi sistemlerinin çekirdek tasarımcıları
buradaki zaman kaybını önemli bulmamaktadır. Pek çok prosesin sanal bellek alanında çok fazla *VMA* yoktur. Dolayısıyla
kopyalama da önemli bir zaman kaybına yol açmamaktadır. Ancak anımsanacağı gibi POSIX standartlarından kaldırılmış olsa
da prosesin sanal bellek alanını kopyalamayan (hemen ``exec`` yapılma garantisi verildiği için) ``vfork`` isminde bir
``fork`` fonksiyonu da vardır. Linux bu sistem fonksiyonunu hâlen desteklemektedir. ``vfork`` sistem fonksiyonu
``kernel_clone`` fonksiyonunu şöyle çağırmaktadır:

.. code-block:: c

    SYSCALL_DEFINE0(vfork)
    {
        struct kernel_clone_args args = {
            .flags = CLONE_VFORK | CLONE_VM,
            .exit_signal = SIGCHLD,
        };

        return kernel_clone(&args);
    }

Görüldüğü gibi burada ``CLONE_VM`` belirtilmiştir, yani üst prosesin sanal bellek alanı alt prosese kopyalanmamaktadır.

clone İşlemi Sonrasında Alt Prosesin Sayfa Tablosunun Durumu
------------------------------------------------------------

``clone`` işlemi sonrasında ``CLONE_VM`` bayrağı belirtilmemişse üst prosesin sanal bellek alanı ile alt prosesin sanal
bellek alanı hemen hemen aynı tahsisatlara sahip biçime getirilmektedir. Peki alt proses için oluşturulacak yeni sayfa
tablosu ne olacaktır? Öncelikle bir anımsatmada bulunmak istiyoruz. Eğer ``clone`` işlemi sırasında ``CLONE_VM`` bayrağı
belirtilmişse (tipik thread yaratımı) ``mm_struct`` nesnesinin kopyası çıkartılmadığı gibi alt proses için yeni bir
sayfa tablosu da oluşturulmamaktadır. Üst prosesle alt proses aynı sayfa tablosunu kullanmaktadır. Eğer ``fork``
işleminde olduğu gibi ``CLONE_VM`` bayrağı belirtilmemişse bu durumda alt proses için yeni bir sayfa tablosu
oluşturulur. Ancak bu işlemin etkin yapılması gerekir. Çünkü genellikle ``fork`` tek başına değil ``exec`` ile birlikte
uygulanmaktadır. Dolayısıyla üst prosesin sayfa tablosunun alt prosese az maliyetle kopyalanması esastır.

32 bit işlemcilerde sanal adresin üç, 64 bit işlemcilerde ise sanal adresin dört kısma ayrıldığını anımsayınız.
Dolayısıyla 32 bit işlemcilerde *sayfa tablosu girişine (page table entry, PTE)* iki tablodan geçilerek, 64 bit
işlemcilerde ise üç tablodan geçilerek erişilmektedir. 32 bit sistemlerdeki 4K sayfalara ilişkin sanal adres
bileşenlerini anımsatmak istiyoruz:

.. figure:: _static/virtual-address-fields-32bit.png
   :align: center
   :width: 60%

64 bit sistemlerdeki 4K sayfalara ilişkin sanal adres bileşenleri de şöyleydi:

.. figure:: _static/virtual-address-fields-64bit.png
   :align: center
   :width: 65%

Sayfa tablosu girişlerinde (fiziksel sayfayla eşleme yapan girişleri kastediyoruz) yalnızca fiziksel sayfanın numarası
değil aynı zamanda ``P``, ``R/W``, ``U/S`` gibi kontrol bitlerinin de bulunduğunu anımsayınız.

Prosesin sayfa tablosunun yeri yani *dizin tablosunun (page directory table)* yeri ``mm_struct`` yapısının içerisindeki
``pgd`` elemanında tutulmaktadır:

.. code-block:: c

    struct mm_struct {
        /* ... */
        pgd_t *pgd;
        /* ... */
    };

Proseslerin thread'leri arasındaki geçişte işlemcinin sayfa tablosunu gösteren yazmacı bu ``pgd`` elemanındaki değerle
yüklenmektedir. (Tabii ``pgd`` sanal adres belirtmektedir, halbuki işlemcilerin ilgili yazmacı fiziksel sayfa indeksi
kullanmaktadır.)

Prosesin sanal bellek alanını temsil eden ``mm_struct`` yapısı içerisinde iki önemli sayacı da anımsatmak istiyoruz:

``mm_users``: Sanal adres alanını kullanan ``task_struct`` sayısıdır. Her thread bu sayacı bir artırır. Bu sayaç sıfıra
düştüğünde *VMA*'lar ve sayfa tabloları (PGD hariç) serbest bırakılır.

``mm_count``: ``mm_struct`` nesnesine yapılan referans sayısıdır. Tüm ``mm_users`` toplu olarak bu sayaçta ``1``
değerini temsil eder. Bunun dışında örneğin ``active_mm`` olarak bu ``mm_struct`` nesnesini ödünç almış bir çekirdek
thread'i de bir referans tutar. Bu sayaç sıfıra düştüğünde PGD ve ``mm_struct`` nesneleri birlikte serbest
bırakılmaktadır.

Anımsanacağı gibi güncel çekirdeklerde sayfaları temsil eden ``page`` yapısının içerisinde iki referans sayacı elemanı
bulunuyordu:

- ``_refcount``: Sayfaya yapılan toplam referans sayısıdır. (Sayfa tablosu eşlemeleri, sayfa önbelleği, takas önbelleği,
  GUP ile alınmış referanslar vs.) Sıfıra inince sayfa serbest bırakılmaktadır.

- ``_mapcount``: Sayfanın kaç sayfa tablosu girişi (PTE) tarafından eşlendiğini belirtmektedir.

Bir *sayfa hatası (page fault)* oluştuğunda çekirdek önce hataya yol açan sanal adresi inceler, duruma göre gerekli
işlemleri yapar. Biz bu sürecin ayrıntılarını sonraki bölümde ele alacağız. Ancak burada süreci kabaca vermek istiyoruz.
Çekirdeğin sayfa hatası oluştuğunda yaptığı işlemler kabaca şöyledir:

.. figure:: _static/page-fault-cases-table.png
   :align: center
   :width: 75%

Sayfa hatası oluştuğunda eğer erişilmek istenen sanal adres prosesin *VMA* alanlarında yoksa çekirdek ``SIGSEGV``
sinyali oluşturmaktadır (1. Durum). Örneğin biz bir göstericiye rastgele bir adres yerleştirip oraya erişmek
istediğimizde muhtemelen bu durumla karşılaşırız. Eğer erişilmek istenen sanal adres prosesin sanal bellek alanında bir
*VMA* tarafından kapsanıyorsa, ancak yapılan erişimin biçimi uygun değilse bu durumda da çekirdek ``SIGSEGV`` sinyali
oluşturmaktadır (2. Durum). Örneğin biz Linux'ta C'de iki tırnak ifadesiyle yaratılan bir string'in karakterlerini
değiştirmek istersek o sanal adrese ilişkin bir *VMA* vardır, ancak bu *VMA* *read-only* olduğu için yine ``SIGSEGV``
sinyali oluşacaktır. Eğer erişilmek istenen sanal adrese ilişkin bir *VMA* var fakat sayfa tablosu girişinin ``P`` biti
``0`` ise ve sayfa tablosu girişi ``0``'lardan oluşuyorsa, o sayfa tablosu girişi için eşleştirme yapılmamıştır. Bu
durumda sanal bellek mekanizması devreye girer, duruma göre sayfa diskten RAM'e çekilip sayfa tablosu girişi oluşturulur
(3. Durum). Eğer erişilmek istenen sanal adrese ilişkin *VMA* varsa ancak sayfa tablosu girişi (PTE) boş değilse bu
durumda aslında sayfa tablosu girişinde ilgili sayfanın takas alanındaki yeri tutulmaktadır. Çekirdek de doğrudan
sayfayı takas alanından alıp yükler ve sayfa tablosu girişini düzeltir (4. Durum). Eğer erişilmek istenen sanal adrese
ilişkin *VMA* varsa ve bu *VMA* yazmaya izin veriyorsa, ancak sayfa tablosu girişindeki ``R/W`` biti ``0`` ise (yani
sayfa *read-only* ise) bu durumda çekirdek *copy-on-write* mekanizmasını devreye sokmaktadır. 

İşletim sistemleri terminolojisinde sayfa hataları takas alanına başvurulup başvurulmadığına göre iki gruba
ayrılmaktadır:

| **1.** Büyük sayfalama hataları (major page faults)
| **2.** Küçük sayfalama hataları (minor page faults)

Eğer bir sayfa hatası oluştuğunda çekirdek diskten sayfayı fiziksel RAM'e yüklüyorsa yani bir takas alanı işlemi
yapılıyorsa bu büyük sayfa hatasıdır. Ancak sayfa zaten fiziksel bellekte ise yalnızca sayfa tablosunda düzeltmeler
yapılıyorsa bu küçük sayfa hatasıdır. Örneğin ``fork`` sonrasında *copy-on-write* mekanizması için oluşan sayfa hatası
küçük sayfa hatasıdır. Çünkü bu sayfa hatasında diske hiç başvurulmadan fiziksel bellek üzerinde işlem yapılmaktadır.
Burada büyük sayfa hatasının ele alınması sürecinin daha çok zaman aldığına dikkat ediniz.

.. figure:: _static/minor-major-fault-table.png
   :align: center
   :width: 65%

fork İşlemi Sırasında Üst Prosesin Sayfa Tablosunun Alt Prosese Kopyalanması
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``fork`` işlemi ile yeni yaratılan alt proses için de bir sayfa tablosunun oluşturulması gerektiğini belirtmiştik. Peki
alt proses için oluşturulan sayfa tablosunun başlangıçtaki durumu ne olacaktır? İşte çekirdek üst prosesin sayfa tablosu
içeriğini alt prosesin sayfa tablosuna kopyalamaktadır. Ancak bu kopyalama tamamen değil belli bir sistematikle
yapılmaktadır. Yani bu kopyalamada üst prosesin sayfa tablosunun içeriği alt prosese bire bir kopyalanmamakta ancak
büyük ölçüde kopyalanmaktadır. Bu kopyalamanın ayrıntılarını izleyen paragrafta ele alacağız.

``fork`` işlemi sonrasında üst prosesin sayfa tablosunun büyük ölçüde alt prosese kopyalandığını düşünelim. Bu durumda
üst prosesle alt proses aynı sanal adreslerle aynı fiziksel sayfalara erişir duruma gelir. Bunlardan biri o sayfaya
yazma yaparsa diğeri bu yazılanı görür bu da ``fork`` semantiğine aykırıdır. Çünkü ``fork`` işlemi ile üst ve
alt prosesin bellek alanları tamamen ayrışmalıdır. ``fork`` sonrasında üst ve alt proseslerin aynı sayfa tablosu
girişlerinin aynı fiziksel sayfayı göstermesi durumunu şekilsel olarak şöyle gösterebiliriz:

.. figure:: _static/fork-shared-pte.png
   :align: center
   :width: 65%

Örnek şekilden de gördüğünüz gibi artık bu fiziksel sayfaya iki farklı sayfa tablosu girişinden referans edildiği için
bu fiziksel sayfaya karşı gelen ``page`` nesnesinin ``_mapcount`` elemanı ``2`` olmuştur.

İşte çekirdek üst prosesin sayfa tablosunu alt prosese kopyalarken (bu sürecin ayrıntıları var) ``R/W = 1`` olan yani
yazılabilir sayfaların sayfa tablosu girişlerini ``R/W = 0`` yapar (yani *read-only* hâle getirir):

.. figure:: _static/fork-cow-readonly-pte.png
   :align: center
   :width: 65%

Şimdi artık üst ya da alt proses bu sayfaya yazma yapmaya çalıştığında *sayfa hatası (page fault)* oluşacaktır. Oluşan
durum yukarıdaki tablodaki 5. Durum'dur. İşte çekirdek burada *copy-on-write* mekanizmasını devreye sokmaktadır. Sayfa
hatası oluştuğunda çekirdek yazma yapan proses için fiziksel sayfanın bir kopyasını oluşturur ve yazma yapan prosesin
sayfa tablosu girişinin artık bu yeni kopyayı göstermesini sağlar. Dolayısıyla yazma işlemi de bu yeni kopyaya yapılır.
Takas alanının devreye sokulmadığı bu tür sayfa hatalarına *küçük sayfa hataları (minor page faults)* dendiğini
anımsayınız. Örneğin ``fork`` işlemi sonrasında sayfaya yazma işlemini ilk olarak alt proses yapmış olsun. Artık şöyle
bir durum oluşacaktır:

.. figure:: _static/cow-after-write.png
   :align: center
   :width: 65%

Burada bazı noktalara dikkatinizi çekmek istiyoruz. Bu işlemden sonra fiziksel sayfaların ``_mapcount`` sayaçlarının
``1``'e düştüğüne dikkat ediniz. Ayrıca yazmayı yapan alt proseste artık ilgili sayfa tablosu girişi ``RW`` durumuna
getirilmiştir. Ancak üst prosesteki giriş hâlâ ``RO`` biçimindedir. Bu durumda üst proses bu sayfaya yazma yapmaya
çalıştığında yine *sayfa hatası (page fault)* oluşacaktır. Tabii çekirdek yine sayfa hatasının nedenini araştıracak ve
bu sayfanın *VMA*'sının yazmaya izin verdiğini anlayacaktır. Fakat artık ``_mapcount`` değeri ``1`` olduğu için çekirdek
bu durumun *copy-on-write* sonrası oluşan istisna durum olduğunu anlayacak ve sayfa tablosu girişinin ``RO`` bitini
``RW`` hâline getirip yazmanın yapılmasını sağlayacaktır.

Görüldüğü gibi *copy-on-write* mekanizması sayesinde başlangıçta üst proses ile alt proses aynı fiziksel sayfaları
gösteriyor durumda olur. Ayrıştırma işlemi yalnızca sayfaya yazma yapıldığında gerçekleştirilmektedir.

Şimdi de üst prosesin sayfa tablosunun alt prosesin sayfa tablosuna kopyalanma sürecinin bazı ayrıntıları üzerinde
duralım. ``fork``/``clone`` işleminde (``CLONE_VM`` bayrağının belirtilmediği durumda) alt proses için sayfa tablosunun
tahsisatı ``mm_init`` fonksiyonunun çağırdığı ``mm_alloc_pgd`` fonksiyonu tarafından çağrılan ``pgd_alloc`` fonksiyonu
içerisinde yapılmaktadır. Bu fonksiyonda sayfa tablosunun PGD'si (Page Global Directory) yaratılmaktadır. Üst prosesin
sayfa tablosunun alt prosesin sayfa tablosuna kopyalanması ise ``dup_mmap`` fonksiyonunun içerisinde *VMA*'lar
dolaşılarak her *VMA* için çağrılan ``copy_page_range`` fonksiyonu tarafından yapılmaktadır:

.. figure:: _static/page-table-copy-call-chain.png
   :width: 80%

Tüm proseslerin sayfa tablolarının çekirdek alanına ilişkin kısımlarının aynı olduğunu anımsayınız. (Bu konuda yeni
çekirdeklerde konfigürasyona bağlı bazı ayrıntılar da söz konusudur.) İşte ``pgd_alloc`` fonksiyonu aynı zamanda bu
çekirdek alanını da yeni yaratılan sayfa tablosuna (PGD tablosuna) kopyalamaktadır. Yani akış ``pgd_alloc`` fonksiyonunu
bitirdikten sonra artık sayfa tablosunun kullanıcı alanı boş, ancak çekirdek alanı dolu durumdadır. Bunu şekilsel olarak
şöyle gösterebiliriz:

.. figure:: _static/child-pgd-layout.png
   :align: center
   :width: 40%

Bu şekil 64 bit sistemdeki 4K sayfalama dikkate alınarak oluşturulmuştur. 64 bit sistemlerdeki sayfa tablosu girişleri 8
byte olduğundan PGD için ayrılan 4K'lık sayfa içerisinde 512 giriş vardır. Bu 512 girişin yüksek anlamlı yarısı
çekirdeğe eşlenmektedir.

Burada bir noktayı vurgulamak istiyoruz. Üst prosesin sayfa tablosunun alt prosesin sayfa tablosuna kopyalanması
*VMA*'lar dolaşılarak *VMA* temelinde yapılmaktadır. ``copy_page_range`` fonksiyonu belli bir *VMA* için kopyalamayı
yapmaktadır. Peki ``copy_page_range`` çağrı zinciri ile üst prosesin *VMA*'sına ilişkin sayfa tablosu girişleri alt
prosesin sayfa tablosu girişlerine nasıl kopyalanmaktadır? ``copy_page_range`` fonksiyonu güncel çekirdeklerde şöyle
yazılmıştır:

.. code-block:: c

    int copy_page_range(struct vm_area_struct *dst_vma, struct vm_area_struct *src_vma)
    {
        pgd_t *src_pgd, *dst_pgd;
        unsigned long addr = src_vma->vm_start;
        unsigned long end = src_vma->vm_end;
        struct mm_struct *dst_mm = dst_vma->vm_mm;
        struct mm_struct *src_mm = src_vma->vm_mm;
        struct mmu_notifier_range range;
        unsigned long next;
        bool is_cow;
        int ret;

        if (!vma_needs_copy(dst_vma, src_vma))
            return 0;

        if (is_vm_hugetlb_page(src_vma))
            return copy_hugetlb_page_range(dst_mm, src_mm, dst_vma, src_vma);

        /*
         * We need to invalidate the secondary MMU mappings only when
         * there could be a permission downgrade on the ptes of the
         * parent mm. And a permission downgrade will only happen if
         * is_cow_mapping() returns true.
         */
        is_cow = is_cow_mapping(src_vma->vm_flags);

        if (is_cow) {
            mmu_notifier_range_init(&range, MMU_NOTIFY_PROTECTION_PAGE,
                                    0, src_mm, addr, end);
            mmu_notifier_invalidate_range_start(&range);
            /*
             * Disabling preemption is not needed for the write side, as
             * the read side doesn't spin, but goes to the mmap_lock.
             *
             * Use the raw variant of the seqcount_t write API to avoid
             * lockdep complaining about preemptibility.
             */
            vma_assert_write_locked(src_vma);
            raw_write_seqcount_begin(&src_mm->write_protect_seq);
        }

        ret = 0;
        dst_pgd = pgd_offset(dst_mm, addr);
        src_pgd = pgd_offset(src_mm, addr);
        do {
            next = pgd_addr_end(addr, end);
            if (pgd_none_or_clear_bad(src_pgd))
                continue;
            if (unlikely(copy_p4d_range(dst_vma, src_vma, dst_pgd, src_pgd,
                                        addr, next))) {
                ret = -ENOMEM;
                break;
            }
        } while (dst_pgd++, src_pgd++, addr = next, addr != end);

        if (is_cow) {
            raw_write_seqcount_end(&src_mm->write_protect_seq);
            mmu_notifier_invalidate_range_end(&range);
        }
        return ret;
    }

Bu kodda kopyalama işlemi aşağıdaki döngüde yapılmaktadır:

.. code-block:: c

    /* ... */
    dst_pgd = pgd_offset(dst_mm, addr);
    src_pgd = pgd_offset(src_mm, addr);
    do {
        next = pgd_addr_end(addr, end);
        if (pgd_none_or_clear_bad(src_pgd))
            continue;
        if (unlikely(copy_p4d_range(dst_vma, src_vma, dst_pgd, src_pgd,
                                    addr, next))) {
            ret = -ENOMEM;
            break;
        }
    } while (dst_pgd++, src_pgd++, addr = next, addr != end);
    /* ... */

Bu döngüde önce kaynak *VMA*'nın ve hedef *VMA*'nın sayfa tablosundaki yerleri belirlenmiş sonra döngü içerisinde
kopyalama yapılmıştır. Ancak sayfa tabloları kademeli olduğu için burada çağrılan ``copy_p4d_range`` fonksiyonu sonraki
kademedeki fonksiyonu çağırıp böyle kademe kademe kopyalama yapılmıştır. Yukarıda verdiğimiz çağrı zincirinin
``copy_page_range`` fonksiyonundan itibaren olan kısmı şöyledir:

.. figure:: _static/copy-page-range-sub-chain.png
   :width: 30%

Görüldüğü gibi burada dördüncü kademe sayfa tablosundan üçüncü kademeye, üçüncü kademeden nihai sayfa tablosuna
geçilmiştir. Sayfa tablosu girişlerinin kopyalanması ``copy_pte_range`` fonksiyonunda yapılmaktadır. Burada *copy-on-
write* durumunda ``RW`` olan girişler ``RO`` hâline de getirilmektedir.

Peki üst prosesteki hangi sayfa tablosu girişleri alt prosese kopyalanmaktadır? Biz yukarıda bazı girişlerin
kopyalanmadığını belirtmiştik. İşte bu kararı *VMA* temelinde ``copy_page_range`` fonksiyonunun çağırdığı
``vma_needs_copy`` fonksiyonu vermektedir. ``copy_page_range`` fonksiyonunun başı şöyledir:

.. code-block:: c

    int copy_page_range(struct vm_area_struct *dst_vma, struct vm_area_struct *src_vma)
    {
        /* ... */
        if (!vma_needs_copy(dst_vma, src_vma))
            return 0;
        /* ... */
    }

Burada eğer ilgili *VMA*'nın sayfa tablosu girişleri alt prosese kopyalanmayacaksa hemen fonksiyon sonlandırılmıştır.
Güncel çekirdeklerde ``vma_needs_copy`` fonksiyonu şöyle yazılmıştır:

.. code-block:: c

    static bool vma_needs_copy(struct vm_area_struct *dst_vma, struct vm_area_struct *src_vma)
    {
        /*
         * We check against dst_vma as while sane VMA flags will have been
         * copied, VM_UFFD_WP may be set only on dst_vma.
         */
        if (dst_vma->vm_flags & VM_COPY_ON_FORK)
            return true;
        /*
         * The presence of an anon_vma indicates an anonymous VMA has page
         * tables which naturally cannot be reconstituted on page fault.
         */
        if (src_vma->anon_vma)
            return true;

        /*
         * Don't copy ptes where a page fault will fill them correctly.  Fork
         * becomes much lighter when there are big shared or private readonly
         * mappings. The tradeoff is that copy_page_range is more efficient
         * than faulting.
         */
        return false;
    }

Bu durumda kopyalanan *VMA*'lar şunlardır:

.. figure:: _static/vma-copied-table.png
   :align: center
   :width: 70%

Kopyalanmayan *VMA*'lar ise şunlardır:

.. figure:: _static/vma-not-copied-table.png
   :align: center
   :width: 60%

Burada önemli bir noktaya dikkat ediniz: Üst prosesin makine kodlarının bulunduğu ``.text`` biçiminde isimlendirilen
*VMA* alanına ilişkin sayfa tablosu girişleri alt prosese kopyalanmamaktadır. Bu durumda ``fork`` çıkışında alt proseste
hemen *sayfa hatası (page fault)* oluşur. Ancak bu sayfa hatasında bir disk okuması yapılmaz. Çünkü ``.text`` bölümü
çalıştırılabilir dosyadan eşlenmiştir ve onun sayfa önbelleğinde zaten bulunmaktadır. Benzer biçimde ``mmap``
fonksiyonuyla ``MAP_SHARED`` olarak tahsis edilmiş olan *VMA*'ların sayfa tablosu girişleri de alt prosese
kopyalanmamaktadır. Bunlar da sayfa önbelleğinden elde edilmektedir. Peki neden yukarıdaki *VMA*'lara karşı gelen sayfa
tablosu girişleri kopyalanmamaktadır? Bunun temel nedeni aslında kopyalama sürecinin hızlandırılmak istenmesidir. Çünkü
bu alanlar zaten talep edildiğinde kaynağından bulunup *küçük sayfa hatası (minor page fault)* ile elde
edilebilmektedir.
