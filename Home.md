#Questions:
* api/Account/ExternalLogin - ?
* How connect auth server to main db? 

#Important knowlege
## common
a lot of video with explaination:
https://www.asp.net/web-api/videos/pluralsight-introduction-to-the-aspnet-web-api
## client
+ To get data in some format via API you need to set such "Accept" header in request, f.e.: 
> GET http://localhost:3333/api/Values/  
> Accept: application/json

+ To send data in some format via API you need to set such "Content-Type" header in request, f.e.: 
> POST http://localhost:3333/api/Values/  
> Content-Type: application/json  
> BODY:  
> {  
>   prop1:'data',  
>   prop2: 1  
> }

+ To get token you should send request to 
> POST http://localhost:3333/api/Token  
> Content-Type: application/x-www-form-urlencoded  
> BODY:  
> grant_type=password&username=registered_email@mail.ru&password=Aa123456_

+ To authorize you via token, you should send it in headers of request:
> Authorization: Bearer 5Fk-YcIuLzJgunsBKww_y3Smy_UWZos9Mig5nicD_v....very.long.token....

## server
+ ApiController's methods can return plain objects  
    
        // GET api/values/5
        public string Get(int id)
        {
            return "value";
        }

or return HttpResponse  

        public HttpResponseMessage Get(int id)
        {
            if (predicate)
            {
                return Request.CreateResponse<Object>(HttpStatusCode.OK, new Object());
            } 
            else
            {
                return Request.CreateErrorResponse(HttpStatusCode.NotFound, "Item not found");
            } 
        }
![ApiController Structure](http://s45.radikal.ru/i109/1703/72/241240f643e1.png)