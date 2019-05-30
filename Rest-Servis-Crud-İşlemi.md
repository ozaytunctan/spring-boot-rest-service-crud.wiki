Rest servis ile SOLID prensibi göz önünde tutularak oluşturulmuş spring boot projesidir. Bu proje basit bir şekilde ürünleri web servis ile ürün oluşturma,silme, güncelleme ve listeleme işlemlerini solid prensiplerine uygun bir şekilde uygulayan bir projedir.
    
1. Ürün işlemleri için kullanılan web servis
    * GET  isteği ile  /products,/products-name göre ürünlerin listesi verir.
    * POST isteği ile /create-product ürün eklemek için kullanılır.
    * PUT  isteği ile /update-product/{productId} ürün güncelleme için kullanılır.
    * DELETE isteği ile /delete-product/{productId} ürün silmek için kullanılır
  
