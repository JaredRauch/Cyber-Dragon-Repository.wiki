So you want to integrate the backend into your UI. Here's everything you ever need to know on how to do it.

# Guest Access
The only thing a guest has access to from the database are testimonials. This is intended. Testimonials are not confidential, by nature, and we would probably want a guest to see them in order to persuade the guest to sign up for an account. 

1. To get testimonials you must call getTestimonials() from the Database object. This will return a [QSet](http://doc.qt.io/qt-4.8/qset.html) filled with Testimonial objects. 
2. Create an [iterator](http://doc.qt.io/qt-4.8/qset-iterator.html) by calling the QSet's method begin().
3. Advance the iterator through the QSet and call getText() from each Testimonial object to tget their contents. NOTE: Each time you do this, the iterator will move through the testimonials in a different order. This is intended and ok.


# Loggin In

When a user wishes to login then you must call either loginAsCustomer() or loginAsAdmin() depending on which level of access they are requesting. Both behave identically. You provide a username and password. If the login is not successful an InvalidLoginException is thrown, which must be caught by you or the program will crash. If the login is successful, then the method will return data. For customer level logins, this will be a pointer to a single Customer object. For admin level logins, this will be a pointer to a [QMap](http://doc.qt.io/qt-4.8/qmap.html) of Customer objects. To access a Customer object in the QMap you must provide their name.


# Reading and Writing Data

All data should be gotten from or entered into the objects directly, not through the Database object. The only exception is if you need to add a new customer to the database, or add new login credentials to the database. These are done directly through the Database object.


# Synchronicity

Customer objects are always in sync with the database. This means that if you call "setCity()" and then immediately call "getCity()" then the changes will be reflected. If, for some reason, you have more than one Customer object for the same customer then calling "setCity()" on one and then immediately calling "getCity()" on another will correctly display city. NOTE: I see no reason to ever copy objects returned from the database, but if you find the need to then it won't break anything.

In fact, all objects are built to behave this way and maintain synchronicity with the database. The NOTABLE exceptions to this are container objects. This includes: QMaps of Customer objects returned by loggin in as an admin, lists of Purchases returned from getPurchases() calls on Customer objects, QSets of Testimonials returned through the Databases getTestimonials() method. The objects *inside* these containers (ie Customer, Testimonial, Purchase objects) maintain synchronicity, but the *containers themselves* do not. This means if a new object is created it will not show up in the conatainer. A new instance of that container will need to be created.