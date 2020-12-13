# Use Case details
## Title: Sign up and log in  <Farah>
### Actor: Customer, Provider, system
### Scenario:
1.	Users need to sign up first with personal email and password.
2.	Users get email and password confirmation.
3.	After signing up, users need to log with that personal email and password.
4.	Users can view the login page.
### Exception:
1.	Too many server requests are not controllable for the server.
2.	Too much user at a same time can cause server traffic.
3.	Handling too many users requests at the same time can slow down server.
4.	User Input error.
5.	Incorrect password
### Precondition:
1.	Users have devices that support internet service.
2.	Users have internet connection.
3.	Users are familiar with web browsing and can interact with website.
### Postcondition:
1.	Successful: Users can sign up and log in
2.	Unsuccessful: Due to server error or heavy traffic, users can’t open the web page after signing up or getting logged in.
3.	Unsuccessful: Because of putting wrong password, users might not get access to the web page.
4.	Exception: Stay in the same page if possible.
## Title: Search  Shop <farah>
### Actor: Customer,providor
### Scenario:
1.	In the web page user will be able to see an option for searching shop in their area.
2.	The shop list contains all information of shops including shopcodes
3.	Users can give orders using that shop code.
### Exception:
6.	Too many server request is not controllable for the server.
7.	Too much user at a same time can cause server traffic.
8.	User Input error.
### Precondition:
4.	Users can read and write English.
5.	Users have devices that support internet service.
6.	Users have internet connection.
7.	Users are familiar with web browsing and can interact with website.
### Post condition:
1.	Successful: Users can find shops available in their area and all information of that shop in the shop list
2.	Unsuccessful: User can’t access to the shop list not  can find shops available in that area
3.	Exception : Stay in the same page if possible.
## Title: Check Running Orders  <farah>
### Actor: Admin, Customer, Provider
### Scenario:
1.Users can check running orders
### Exception:
1.	Too many server request is not controllable for the server.
2.	Too much user at a same time can cause server traffic.
3.	User Input error.
### Precondition:
1.	Users can read and write English.
2.	Users have devices that support internet service.
3.	Users have internet connection.
4.	Users are familiar with web browsing and can interact with website.
### Postcondition:
1.	Successful: Users can check running orders
2.	Unsuccessful: Due to server problem the users cant check running orders
3.	Exception : Stay in the same page if possible.
