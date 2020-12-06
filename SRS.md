## Software Requirements Specification 
## for  
##   Portable Online Grocery shop <br>
  Prepared by <br>
 Farah Tasnur meem (1811152642) <br>
 Nur Ur Rahman (1512264042) <br>
 Sayeem Mahmud( 1611231042)  <br>
 Section-5 <br>
Group- 10 <br>
 Software Engineering (CSE327) <br>
 Md. Musfique Anwar <br>
 North South University, <br>
 22 November 2020 <br>
 
# CONTENT 
1 Introduction <br>
1.1 Purpose ……………………………………………………………………………………………………………………………2  <br>
1.2 Intended Audience …………………………………………………………………………………………………2  <br>
1.3 Intended Use ………………………………………………………………………………………………………………2 <br>
1.4 Product ……………………………………………………………………………………………………………………………2 <br>
2 Overall Description<br>
 2.1 User Classes and Characteristics ………………………………………………………3 <br>
2.2 User Needs ……………………………………………………………………………………………………………………3 <br>
2.3 User Stories ………………………………………………………………………………………………………………4 <br>
2.4 Operating Environment ………………………………………………………………………………………4  <br>
2.5 Constraints …………………………………………………………………………………………………………………4  <br>
2.6 Assumptions …………………………………………………………………………………………………………………4  <br>
3 Requirements                                                <br>
3.1 Functional Requirements …………………………………………………………………………………5 <br>
3.1.1 User Registration: …………………………………………………………………………………………5  <br>
3.1.2 Shop Registration & Shop Page ……………………………………………………………5  <br>
3.1.3 Product CRUD …………………………………………………………………………………………………………6     <br>
3.1.4 Product Search ……………………………………………………………………………………………………6    <br>
3.1.5 Shop Search ….………………………………………………………………………………………………………6 <br>
3.1.6 Product Update….…………………………………………………………………………………………………7 <br>
3.1.7 Customer Verification …………………………………………………………………………………7 <br>
3.1.8 Admin View…………………………………………………………………………………………………………………7 <br>
3.2 Non-Functional Requirements ………………………………………………………………………7 <br>
3.2.1 Security Requirements …………………………………………………………………………………7 <br>
3.2.2 Ethical Requirements ……………………………………………………………………………………8 <br>
3.2.3 Performance ……………………………………………………………………………………………………………8 <br>
# Chapter -1
#  Introduction
## 1.1 Purpose 
Grocery Shop Management System is based on a concept of making grocery orders from
customers to providers. The purpose of this system is basically connect the providers and
customers in a large platform where provider can increase their sell so fast and customers can
buy their desire product from home which will also consume time and make the life easier. On
a web-based marketplace, each small business receives a greater exposure, than when
operating alone, which in turn provides a greater opportunity for increased sales. Besides,
customers also wants many option before buying any product and want to order from home. So
eventually, providers can reach to the bigger number of customers and customers can reach to
a big number of grocery shops as well through this platform instantly from anywhere.
## 1.2 Intended Audience
Our intended Audience is: <br>
• Providers <br>
• Customers  <br>
## 1.3 Intended Use
This website is intended for the customer who are willing to buy product through online want
many alternatives and want to save their time as well. Also for the providers who have grocery
shop and who are willing to increase their sale or gain more market exposure. The rest of the
SRS contains every details required for the software to work effectively. 
## 1.4 Product Scope
Grocery Shop Management System is a single platform for different grocery shops to enhance
their sale. Different grocery shop will offer their products. In this application the customer can
login, select products, quantity and proceed towards confirm order. After confirming the order
grocery provider will get a notification of order and he will start going to customers location
with the grocery container(vehicle). Payment method will be cash on delivery. This website will
give the companies a greater exposure to their products.
# Chapter 2
## Overall Description 
 ## 2.1 User Classes and Characteristics <br>
There will be three types of users in the system there are Admins, Shop owners and customers.
First of all, the admin will have control and knowledge over the entire system. They can directly
monitor the customer’s tasks and shipowner’s tasks and also approve requests and products.
They can add and remove products as well. The shop owner got access to the shop information
and has privilege to update it as well. The shop owner will be able to see shops current order
request and can accept and cancel the request and also, they can see all order done information.
Along with ordering food stuff online, the customers can view their personal information and
update it in need. They can view which orders are pending and which are received.
## 2.2 User Needs
We are basically building this system in order to help people do online grocery shopping
without needing to go out for shopping in this corona pandemic which is going to be fast and
affordable.
In the recent time in online shopping systems it takes a lot of time delivering the order to the
customer as a certain delivery man goes to the shop then buy stuff and then finally deliver it
which seems like a long process and requires quite a lot of time,
Therefore, we have built a fast and affordable portable online shopping system where a vehicle
with groceries will be there in all over the residential area by which the customers can get their
ordered items faster than ever as the vehicle which is like a shop itself will reach the spot
directly.
Well first of all, Customers should need the information before they consume anything from the
system. Our Web-application shall contain detailed information about the product, price,
availability, physical shop Address. Searching Shop: Customer can search nearer available shop
by giving location can Gate all details of the shop with product availability. Give Orders: Then
using nearer shop personal id with product list customer can give Order. Customer info:
Customer can see his personal info. Order received: Till now received order of that customer will
be shown. Order running: Till now running order will be shown once the order has done then
automatically the order will be shift on received order. Update Info: Customer can update his/her
info. Logout: Customer can log out.
# 2.3 User Stories: 
1.**As a user:** I have the full control of the site <br>
  **I want** to connect provider and customers <br>
  **So that,** Maintain their activity through this site.  <br>
  **Confirmation/Acceptance:** <br>
  •Admin can see his/her own profile.<br>
  •Admin can see anyone’s profile info.<br>
  •Admin are fixed by the authorities with a user mail and password they can
  Manage the whole website. <br>

2.**As an user** I am an administrative
  **I want** to access the registration acceptability process of this website. <br>
  **So that,** I can dd or delete user registration <br>
  **Confirmation/Acceptance:** <br>
  .Admin can see all the sign up users information in details. <br>
  .Admin can see of that user’s information 
  .in details and on ( submit bar) by giving registration request user id number , 
   admin can accept the users member ship request.<br>

3.**As an user** I am an admin <br>
  **I want** to get  add customer/seller payment method.<br>
  **So that,** user can get flexibility using this web.<br>
  **Confirmation/Acceptance:** <br>
  After adding product on cart Customer can pay money through Bkash or Visa card which will be added on order details later.<br>


4.**As a User** I am a small portable grocery shop owner.<br>
  **I want** to see my shop personal info and update my shop information. <br>
  **So that,** I can be updated always to my customer. <br><br>
  **Confirmation/Acceptance criteria:** After signing up as provider with an unique email, I can see their shop personal information and easily update it 
  daily .Through having correct password confirmation I can update all thing like location, password & grocery products with price.<br><br>

5.**As a User** I am a small portable grocery shop owner.<br>
  **I want** to see my shop’s current order request. <br>
  **So that,** I can accept & cancel the request.<br><br>
  **Confirmation/Acceptance criteria:** After signing up as provider with my email, I can see my all current order requests .If I confirm or cancel the 
  request customer will get a notification.<br><br>

6.**As a User** portable grocery shop owner.<br>
  **I want** to see my all order done list & customer's bio/reviews.<br>
  **So that,** I can always be updated about my order and customer's status <br><br>
  **Confirmation/Acceptance criteria:** After signing up as provider with a unique email, I can see my all current order done list & customer related 
  data before delivery.<br><br>


7.**As a User** I might be a customer or a provider. <br>
  **I want** to sign up on the website.<br>
  **So that,** I can be able to buy or sell products.<br><br>
  <b>Confirmation/Acceptance criteria:</b> In order to sign up ,I require to have an email address, first name , last name, contact number and then 
  password then after getting verification confirmation from administrative my sign up process will be completed.<br><br>

8.**As a User** I am a customer. <br>
  **I want** to search nearer shops.<br>
  **So that,** I can get my product as soon as possible.<br><br>
  <b>Confirmation/Acceptance criteria:</b> After signing up as customer with my email, in the search shop menu, I am able to find the shop available in 
  my area. Here I can see all information’s of that shop. <br><br>

9.**As a User** I am a customer.<br>
  **I want** to give order and reviews.<br>
  **So that,** I can give order necessary goods and give my reviews on service.<br><br>
 <b> Confirmation/Acceptance criteria:</b> 
 After signing up as provider with a unique email, I can see my nearer shop. By shop id I can order products then after receiving order I can give 
 review.<br><br>

## 2.4 Operating Environment
Operating environment for the online grocery shopping is listed below:<br>
• Distributed database: MySQL.<br>
• Operating system: Windows/ Linux/ MAC.<br>
• Back-end: Php.<br>
• Front-end: HTML, CSS, JavaScript.<br>
## 2.5 Constraints:
The user needs to log in/resister first with an personal email and password of their own.A
computer or a smart phone device will be needed to access the site.
## 2.6 Assumptions
As online grocery shopping will be a web based platform, so a good internet connection will be
required to access the website. It will be assumed that the users will possess good internet
connectivity. Also, it is assumed that the user is familiar with the usage of smartphone as smart
phone access will be needed. Users will have to register using email address, so it is assumed
that the will have one. The user interface will be in Basic English, so it is assumed that the user
will have basic knowledge of English.

# Chapter 3
## Requirements
## 3.1 Functional Requirements
## 3.1.1 User Registration
There shall be two different options in the homepage: Registration, and Login. To log into the system or
buy any goods from the system, A user must finish his or her registration first.
Initial Requirement
The user both shop owner and customer must provide the first name, last name, email address, user name
retype password and password. Furthermore, the user must confirm their email and password.
Nevertheless, if there have many usernames in one name, then the user needs to change his or her
username. The registration information is stored on the database and in future the user will be logged in
by providing email and password.
## Confirmation
There should be a few confirmation or pop up notification in the page. For example,
**Success –** registered account and refer to login page.<br>
• Registration completed successfully.<br>
**Failure –** display message:<br>
• “Email address in wrong format”.<br>
• “Your passwords did not match, please try again”.<br>
• "Please give your email first".<br>
• "You did not submit your password".<br>
• "You should choose your username”.<br>
 “This user name is already exists ” <br>

## 3.1.2 Shop Registration & Shop Page
The shop owner will have to register as user first, the user registration procedure in shown above and can
get access after within some seconds by adimin. Once the user registration is done and logged in to the
system then the shop will automatically registered including name .<br>
## Requirements & Description
The user must provide his shop’s name, address, contact number and category of products that can be
purchased from the shop. Moreover, the shop owner should provide shop license for security purposes.
Once the registration is done the information will be stored in the data base and a shop page will be
opened. Here, the user can add his product details, pictures, price and stock. The user (shop owner) can
add multiple products and all the information will be stored in the database. This information can be
edited and removed any time by the shop owner. Stock updates will have to be given by the owner
regularly. Once a product stock finishes, the system will automatically show in the window the product is
stocked out to the customer. The shop page will view shop details and products to the customer. When the
shop owner will log in the shop page will show edit information, add product, edit product and remove
product in his dashboard panel.<br>
## 3.1.3 Product CRUD
<b> Description </b>
Enabling the shop owners to add product to the platform is an essential function of the software. While
doing so they should be given the opportunity to update and delete their products if necessary. That’s why
we need a CRUD operation on the product entity.
## 3.1.4 Product Search
There will be a search function in the homepage, where the user can search his desired product and shop,
he wants to look at. The search function will take the input from user and filter out the product or shop
and will view it to the user. Similar product to the searched product will be also shown. If any product is
not available than the page will pop out “Product not found” or “Shop not found”. Customer can give
review after shopping.
## 3.1.5 Shop search
<b> Description </b>
Customer can search nearer shop through searching with location then can get all the information of the
shop.
## 3.1.6 Product Update
 **Description**Shop owner can update his information including product stock with price at any time.
**Operations**<br>
• Add Product<br>
• Remove Product<br>
• Update Quantity.<br>
## 3.1.7 Customer Verification
 **Description** When to register as customer first, the customer register and can get access after within some seconds by
admin. Whenever any transaction is going to take place involving this website, the shop owners must
verify the customer. If the customer is not verified, there can be fraud usage.<br>
**Operation**<br>
The shop owner will search for the customer profile. After finding them profile, the shop owner will send
a verification email or number to the customers contact number or email. As soon as the customer is
verified, the transaction can be completed.<br>
**Stimulus/Response Sequences**<br>
Both user customer/shop owner can get the order running, order done of their profile at a time and get the
response instant. <br>
## 3.1.8 Admin View
## Description
Admin can get the view of all transaction, profiles, reviews and information of both customer and shop.
##  3.2 Non Functional Requirements
## 3.2.1 Security Requirements
<b> Security requirements of the system: </b>
1. Encrypt users’ private information
2. Encrypt payment information
3. Showing the right content to the right audience. 
## 3.2.2 Ethical Requirements
<b> Ethical requirements of the system: </b>
1. Giving all shop owners equal and fair chance to promote and sell their products.
2. Giving customers their deserved amount of points.
3. Keeping customer purchase history private.
## 3.2.3 Performance
<b>Based on the performance the requirements of the system: </b>
1. Fast Response Time for User Login the average response time for user login after entering user name
and password should be no more than 3 sec and the maximum response time should be 10 seconds.
2. Maximum people should be able to concurrently visit the website.
