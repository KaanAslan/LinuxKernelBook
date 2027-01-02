==================
**exec İşlemleri**
==================

İşletim sistemlerinde program dosyalarını yükleyip çalışır hâle getiren alt sistemlere *yükleyici (loader)*
denilmektedir. Bu bölümde çalıştırılabilir dosyaların çekirdek tarafından yüklenip çalışır hâle getirilmesi süreci
üzerinde duracağız. Bölümün başında POSIX'in ``exec`` fonksiyonlarını anımsatacağız, daha sonra ELF formatını 
inceleyeceğiz, sonra da ``exec`` işlemlerinin çekirdek gerçekleştirimlerini açıklayacağız.

exec POSIX Fonksiyonları
========================

