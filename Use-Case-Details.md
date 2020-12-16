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
3.	Exception : Stay in the same page if possible. <br>
## Title:  Check Done Orders<br>
### **Actor:** User(Admin,Customer,Provider)<br>
### **Scenario:**<br>
1.	Customer & provider can see his/her order done list. <br>
2.	For admin,they can get access to see all the done order list of this server.<br>
3.	User can see all the order related information.<br>
4.	User Input error.<br>
### **Exception:** <br>
1.	Too much user at a same time can cause server traffic.<br>
2.	User Input error.<br>

### **Precondition:**
1.	Users have devices that support internet service.<br>
2.	Users have internet connection.<br>
3.	Users are familiar with web browsing and can interact with website.<br>
4.	User has register on the system.<br>
5.	User have to logged into the system.<br>
### **Postcondition:**<br>
1.	Successful: User can get information successfully.<br>
2.	Unsuccessful: Due to server problem user can’t request. User can see an error message and system are asking for try again.<br>
3.	Exception: Stay in the same page if possible.<br>

## Title: Check personal Information <br>
### **Actor:** User(Admin,Customer,Provider)<br>
### **Scenario:**<br>
1.	User can get his/her personal information.<br>
2.	Admin can also get own and other personal information.<br>
3.	User have to logged into the system.<br>
### **Exception:**<br>
3.	Too much user at a same time can cause server traffic.<br>
4.	User Input error.<br>
### **Precondition:**<br>
1.	Users have devices that support internet service.<br>
2.	Users have internet connection.<br>
3.	Users are familiar with web browsing and can interact with website.<br>
4.	User has to register on the system.<br>
5.	User has to logged into the system for search similar medicine.<br>
### **Postcondition:**<br>
1.	Successful: User can get personal information.<br>
2.	Unsuccessful: Due to server problem user can see an error message and system will ask for try again.<br>
3.	Exception : Stay in the same page if possible.<br>
## **Title: Registration Confirmation **<br>
### **Actor:** User(Admin)<br>
### **Scenario:**
1.	User have to get access to all registration request list.<br>
2.	Then after verification user have to give access to new registered person through their id.<br>
3.	User has to be logged into the system.<br>
### **Exception:**.<br>
1.	Too much user at a same time can cause server traffic.<br>
2.	User Input error.<br>
### **Precondition:**<br>
1.	Users have devices that support internet service.<br>
2.	Users have internet connection.<br>
3.	Users are familiar with web browsing and can interact with website.<br>
4.	User have to logged into the system for consult with doctor.<br>
### **Postcondition:**<br>
1.	Successful: User can give access to new user successfully.<br>
2.	Unsuccessful: Due to server. User can see an error message and system will ask for try again.<br>
3.	Exception : Stay in the same page if possible.<br>


### **Title: Admin View ** <br> (Nur)
### **Actor:** Admin <br>
### **Scenario:**
1. Users need to register with an email and password while setting up the website then log in with admin email and password..
2. After log in, user can enter to the admin page
3. User can view all provider's and customer's profile.
4. User can view all product's price, orders, item's availability and all other necessary things for the system.
### **Exception:**.<br>
5. Too many server request can hang the server which is very tough to control.
6. Too much user at a same time can cause server traffic.
7. User Input error.
### **Precondition:**.<br>
8. Users have devices that support internet service.
9. Users have internet connection.
10. Users are familiar with web browsing and can interact with website.
11. User has to log in to the system.
### **Title: Check received Orders** <br>  (Nur)
### **Actor: Admin, Customer, Provider <br>
### **Scenario:**
12. After log in to admin panel user has to check orders.
13. User has to put his detail information during registration.
14. So their detail information will be visible in admin panel
15. Then user can check all the receive order in one place together.
### **Exception:**.<br>
16. Too many server request is not controllable for the server.
17. Too much user at a same time can cause server traffic.
18. User Input error.
### **Precondition:**.<br>
19. Users have devices that support internet service.
20. Users have internet connection.
21. Users are familiar with web browsing and can interact with website.
22. User has register on the system.
23. User have to logged into the system for request
### **Postcondition:**.<br>
24. Successful: User can order any product successfully and admin can follow up all the activity of provider & customer.
25. Unsuccessful: Due to server problem customer can’t order and admin can't check the orders as well. User can see an error message and system are asking for try again.
### ** Exception : **.<br>
26.Stay in the same page if possible.
### **Title: Payment** <br> (Nur)
### **Actor: Admin, Customer, Provider <br>
### ** Scenario:**
27. Provider and admin can view all order request according to customers need.
28. User can accept order request.
29. Then they can contact with their clients for completing payment.
### **Exception:**.<br>
30. Too many server request is not controllable for the server.
31. Too much user at a same time can cause server traffic.
### **Precondition:**.<br>
32. Provider and seller have to register to the system
33. Admin has to logged into their account to receive the request.
34. Admin has to accept the request, able to contact to the provider.
### **Postcondition:**.<br>
35. Successful: Admin can get the order request and provide it successfully.
36. Unsuccessful: Admin can’t get the request for server problem . User can see an error message and ask for try again.
37. Exception : Stay in the same page if possible.
