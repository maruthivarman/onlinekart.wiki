# Backend :

## Model class:
* User 
* Role
* product
* Category
* Supplier
* Cart
* Shipping Detail
* Order Confirmation
* payment

## DAO and its Implementation:
It is a object/interface, which is used to access data from database of data storage. It abstracts the retrieval of data from a data resource such as a database. The concept is to "separate a data resource's client interface from its data access mechanism."

* Data Access Object Interface - This interface defines the standard operations to be performed on a model object(s).

* Data Access Object concrete class - This class implements above interface. This class is responsible to get data from a data source which can be database / xml or any other storage mechanism.

* Model Object or Value Object - This object is simple POJO containing get/set methods to store data retrieved using DAO class.