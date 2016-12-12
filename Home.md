# <h1>UserviceConnect</h1>

UWP uygularda servis isteklerini kolaylaştıran dll kütüphanesi.

**Örnekleme**
Uygun Authenticationa göre aşağıdaki gibi örneklenir.


* Not Authentication.

`UHttpServiceAsyncRequest asyncRequest = new UHttpServiceAsyncRequest(); `

* Basic Authentication.

`UHttpServiceAsyncRequest asyncRequest = new UHttpServiceAsyncRequest("userName","password");` 
`
* Token Based Authentication.

`UHttpServiceAsyncRequest asyncRequest = new UHttpServiceAsyncRequest("accessToken");`

***

## Metotlar

### 1. GET

**Kullanım ** : `await asyncRequest.GET(string requestUrl, string contentType = "application/json")`

* Gönderilen Url adresine GET metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn : **

            UHttpServiceAsyncRequest asyncRequest = new UHttpServiceAsyncRequest();
            object response;
            response = await asyncRequest.GET("http://192.168.1.79/ExampleApi/api/Products/Gets");




