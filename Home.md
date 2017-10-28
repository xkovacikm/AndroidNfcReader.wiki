# Database: #
DB handler /java/com.example.demeterovci.androidnfc/db/Connection.java

## DB handler creation in activity: ##
Connection db = new Connection(this);

## Methods: ##

db.addCustomer( new Customer(5,"dqdadldjf",0.0) ); // id,cislo karty, peňáze

db.getCustomerById( 5 );

db.getCustomerByCardId( "dqdadldjf");

db.getCustomers(); // vrati List<Customer>

db.updateCustomer( New Customer(...) );

db.deleteCustomer( New Customer(...) );

db.addMenu( new Customer(1,"Polievka",2.0) ) // id, nazov, cena

... vsetko ekvivalentne ako s Customermi
