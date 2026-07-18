# Spring.NET ve VB.NET ile üç katmanlı bir web uygulaması oluşturma

➡️ İlgili kurs:  
[Spring.NET ve VB.NET ile üç katmanlı bir web uygulaması oluşturma](https://stahe.github.io/tr-web3tier-dotnet-avril-2005/)

---

## Giriş

Bu belgede, **VB.NET**, **ASP.NET** ve **Spring.NET** kullanarak **üç katmanlı mimariye sahip bir web uygulaması** geliştirmenin nasıl yapılacağı açıklanmaktadır.  

Amaç, aşağıdakiler arasında net bir ayrım yaparak bir uygulamayı nasıl yapılandırabileceğinizi göstermektir:

- kullanıcı arayüzü  
- iş mantığı  
- veri erişimi  

**Spring.NET** çerçevesi, uygulamanın bileşenlerini **IoC (Kontrolün Tersine Çevrilmesi)** ilkesine göre yapılandırmak ve bir araya getirmek için kullanılır.

Bu yaklaşım, özellikle bir katmanın uygulamasını, uygulamanın diğer kısımlarını etkilemeden değiştirmeyi mümkün kılar. 

---

## Öğreticinin Hedefleri

Bu belgenin başlıca hedefleri şunlardır:

- **3 katmanlı bir web uygulaması** yazmak:
  - kullanıcı arayüzü
  - iş katmanı
  - veri katmanı
- uygulamayı **Spring IoC** ile yapılandırmak
- mimarinin esnekliğini göstermek amacıyla bir veya daha fazla katmanın uygulamasını değiştirerek **uygulamanın farklı sürümlerini** oluşturmak.  
 
---

## Kullanılan araçlar

Bu eğitimde aşağıdaki araçlar kullanılmaktadır:

- **Visual Studio .NET** — geliştirme ortamı
- **Cassini** — uygulamayı çalıştırmak için web sunucusu
- **NUnit** — birim testleri için çerçeve
- **Spring.NET** — web uygulamasının farklı katmanlarının yapılandırılması ve entegrasyonu 

---

## Belgenin seviyesi

Bu belge, **orta düzeyden ileri düzeye** kadar bir kitleye yöneliktir. Belgeyi anlayabilmek için, .NET ve web geliştirme alanındaki çeşitli kavramlara aşina olmak gerekir. 

---

## Önerilen ön koşullar

Bu öğreticiyi en iyi şekilde takip edebilmek için aşağıdaki konularda bilgi sahibi olmanız önerilir:

- **VB.NET dili**
- **ASP.NET ile web geliştirme**
- **IoC (Kontrolün Tersine Çevrilmesi)** ilkesi
- **Spring.NET** çerçevesinin temel ilkeleri 

---

## Önerilen belgeler

Gerekli bilgileri edinmek için aşağıdaki belgeler faydalı olabilir:

- *Örneklerle VB.NET diline giriş*
- *ASP.NET 1.1 ile web geliştirme*
- *.NET için Spring IoC*
- **Spring.NET**'in resmi belgeleri 

---

## Arka plan ve pedagojik yaklaşım

Bu eğitim, Java ekosistemindeki benzer bir belgeden esinlenmiştir:

**Struts, Spring ve Java ile üç katmanlı mimariler ve MVC mimarileri**

Amaç şunu göstermektir:

- **Java (J2EE)** ve **.NET** mimarileri çok benzer ilkelere dayanmaktadır;
- bir ortamda edinilen beceriler, **diğer ortamda da yeniden kullanılabilir**.  
 
--- 
 
## Sunulan mimari  
 
Geliştirilen uygulama, **üç katmanlı bir MVC mimarisi** izlemektedir:
