1. What is web API?
- It Contains business logic and used by differnect client eg: browser and mobile.
- Can be used by different platform
- They are HTTP based service that can accessed from different platforms.

2. Difference between WCF and web services?
-WCF was not for mobiles because they are not lightweight but API can be used by mobile
-WCF  works with different protocols like TCP, HTTP.
-WCF is DOT Net Based but API is open source
-WCF not lightweight but APIs are light weight
-WCF are complicated but API are easy because of configuration and code.

3. What are HTTP verbs or methods?
- GET, PUT, POST, DELETE, PETCH

4. What is Rest and Restful

- REST is set of guidelines which helps in creating a system.
REST stands for Stand for representational state transfer.
the service which use REST guidelines are restful service.

REST Guidelines:
-Separation of client and service. they should independent.
- Stateless: Server will not store anything about the latest http request the client made.
it will treat every request as new.
- Uniform Interface: Identify of resources by URL.
eg: www.abc.com/api/question
- Cacheable
- Layered System: architecture of code should be in any Layered system eg: MVC

5. Is it possible to use WCF as Restful Service?
Yes

6. How to consume web API from MVC application?
use Http client class provided by .Net
`HttpClient client = new HttpClient();`
`client.BaseAddress="";`
`client.DefaultRequestHeader.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));`
`HttpResponseMessage res = client.Get("api/geteemployee");`
`if(res.IsSucessStatusCode)`
`{`
`var EmpResponse= res.Content.ReadString().Result;`
`List<Emp> empList= JsonConvert.DeserializeObject<List<<Emp>>(EmpResponse);`
`}`

7. Difference between API controller and MVC controller
- API controller derives from APIController class
- MVC controller derives from controller class
- web api controller does not give voew support
- MVC controller gives view support

8. What is BAsic Authentication in WEB API?
- Authenticatin means verifying a user who is accessing the system or web api
- Authorizatin tab : user passes user and password on every post request.

9. What is API Key Authentication in web API
- Header: ApiKey
- API owner will share API Key with user and this key will authenticate the user.

10. What is Token Based Authentication.
11. What is OAuth?
- This is standard for token based authentication.
12. What is JWT Authenticatin?
uses token based authentication.
it contains Header(contains alg, and type), Payload(User Data) and Signature(data for token verification).
13. Where JWT token reside in the request?
- request headers
key: Authorization
value Bearer {token}
14. How to test web API?
- postman, swagger and fiddler tools
15. what are main return types supported in web API?
- VOID 204 (no content)
- HttpResponseMessage
- IHttpActionResult
- Other : create your own return type
16. Difference HttpResponseMEssage and IHttpActionResult?
17. What is content negotiation in web API?
18. What is MediaTypeFormatter class in web API?
19. What are Response Codes in web api?
- 1xx - informational- communicates transfer protocol-level information
- 2xx - Success
- 3xx - Redirection
- 4xx - Client Error
- 5xx - Server Error