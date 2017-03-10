#Questions:
* api/Account/ExternalLogin - ?
* How connect auth server to main db? 

#Important knowlege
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
