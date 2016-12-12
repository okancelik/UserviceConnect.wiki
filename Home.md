# <h1>UserviceConnect</h1>

UWP uygularda servis isteklerini kolaylaştıran dll kütüphanesi.

**Örnekleme**
Uygun Authenticationa göre aşağıdaki gibi örneklenir.


* Not Authentication.

`UHttpServiceAsyncRequest httpServiceAsyncRequest = new UHttpServiceAsyncRequest(); `

* Basic Authentication.

`UHttpServiceAsyncRequest httpServiceAsyncRequest = new UHttpServiceAsyncRequest("userName","password");` 
`
* Token Based Authentication.

`UHttpServiceAsyncRequest httpServiceAsyncRequest = new UHttpServiceAsyncRequest("accessToken");`

***

## Metotlar

### 1. GET

**Kullanım ** : `await httpServiceAsyncRequest.GET(string requestUrl, string contentType = "application/json")`

* Gönderilen Url adresine GET metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn : **

            UHttpServiceAsyncRequest asyncRequest = new UHttpServiceAsyncRequest();
            object response;
            response = await asyncRequest.GET("http://192.168.1.79/ExampleApi/api/Products/Gets");




