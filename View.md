# Login
All necessary login-details can be found at Login/E-Mail.

When you login with Hans or admin click on an article and you can use the user who lend the article (left from book now button) with the password : password.

# Fist start

At first call localhost:8080/ or localhost:8080/index to access the index.
There you receive an overview over all active articles, which are offered at the moment. You are allowed to filter those items by categories or search via the search bar.

Now Sign-Up or LogIn to go further. Our developer account is Hans (username: 'Hans', password: 'password').
When logged in, you can access via the top right dropdown menu different user-related pages.
![](https://raw.githubusercontent.com/hhu-propra2/abschlussprojekt-makeitlookeasy/master/documentation/wiki.images/UserDropDown.png)

# After login

Clicking on "Bank Account" you get an overview over all transactions and are able to charge money to propay.
Clicking on "Add Item" you can add a new item either for sale or for rental.
Clicking on "Profil" you can update your profile data.
Clicking on "Log out" you can log out.
Clicking on "Overview" you get to an overview over all your articles. 
There you can update and delete those articles. The green or red circles show, whether you want to have an article for rent or if you need if on your own.
![](https://raw.githubusercontent.com/hhu-propra2/abschlussprojekt-makeitlookeasy/master/documentation/wiki.images/myOverviewMenuBar.png)
In the now appeared menu bar you can also switch to other overviews.
At "borrowed" you see all items you have borrowed from other users.
At "returned" you see all your items, that should have been returned recently. There you have to decide, to either open a conflict for an item or to accept the return.
At "requests" you see all requests to items. You can either decline or accept those. Accepting is only possible, if the item is not already rented in the requested time.
At "sold" you see all items you sold.

In Case you are logged in as an admin (username: 'admin', password: 'password'), you also have the possibility to click on "conflicts".
There you see all existing conflicts and you are able to decide whether the receiver or the owner should get the deposit.

# Warning

![](https://github.com/hhu-propra2/abschlussprojekt-makeitlookeasy/blob/master/documentation/wiki.images/warningBooking.png)

This warning can be caused by several problems : 
 * Not enough money
 * Article is already rented
 * End/start date is in the past
 * End date is before start date
 * You try to book your own article

NOTE: In order to change the booking date one must **FIRST** change the end-date before it is possible to change the start-date. Otherwise it is **not possible** to change the start date.

# Bugs caused by initializer 
There is a bug caused by the initializer which we just found out some minutes before the deadline.
The calendar shows, that an article is booked, although you can book it.
When you create your own article, go to another account and book it. And then go back to the first account and accept it, you can't book the article. And the calendar shows that the article is booked.

# Chatboard
You can access the chatboard with localhost:8080/chatBoard when you are logged in.
Then you can chat with an other person by typing his username into the field. The chat doesn't safe
the massages!