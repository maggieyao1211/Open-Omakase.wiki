Welcome to the Open-Omakase wiki!
Project: Open Table Clone - Open Omakase
Summary: 
OpenTable is an online restaurant-reservation service app. The service allows users to search for restaurants and reservations based on such parameters as dates, times, cuisine, and price range.

Key Feature Set:
1. Create and search restaurants
2. Users can sign up and log in on the app, and make reservations by dates, times
3. Users can rating/comments on the restaurant page.
4. Users can Discover/explore restaurants by cities/areas


***

***

MVP List

1.Hosting on Heroku(08/14/2020. 

2.New account creation, login, and guest/demo login (08/16/2018, 2 days)
> Users can sign up, sign in, log out
> Users can use a demo login to try the site
> Users can't use certain features without logging in (ratings and reviews)

3.Create and search restaurants(08/18/2018, 2 days)
> Create restaurant by name, location, list of available time, price 
> Search restaurant by date, time, location, and price range 
> Redirect to the restaurant list page

4.Discover and explore restaurant of the destination (08/20/2018, 2 days)
> Click the destination name and redirect to the restaurant list of that city

5.Take Out Now section (08/22/2018, 2 days)
> Show some of the restaurant name and pictures randomly.

6.Reservation(08/24/2018, 2 days)
> After user select the restaurant, it will redirect to that restaurant page, which contains the description, user reviews, and you can click the 'Reservation' button or 'take out/ delivery' button.

7.Production README (08/25/2018, 0.5 days)


***

***

Schema 
Postgres Database Schema
users
column name	data type	details
id	integer	not null, primary key
username	string	not null, indexed, unique
email	string	not null, indexed, unique
password_digest	string	not null
session_token	string	not null, indexed, unique
created_at	datetime	not null
updated_at	datetime	not null
index on username, unique: true
index on email, unique: true
index on session_token, unique: true
