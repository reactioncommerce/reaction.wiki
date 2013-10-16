A reactive, responsive e-commerce platform that focuses on:

* Non-monolithic service architecture
* Curated package library, hosted on github
* Core and contributed packages installed from dashboard
* Stand-alone packages (each package should be independant)

Simple add for connectors (these are packages as well)

* mixpanel
* google analytics
* mailchimp
* Package UI elements integrate smoothly into front end
* re-usable components
* Packages required passing tests to be upgraded
* Rollback if package installation fails (no broken sites)
* Packages can be stand-alone (all or just one can be used)
* Hot push code deploys 
* Gitrecieve push?
* Dashboard notification, upgrade from dashboard

#Core planned features:
##Packages
* reaction shop - reactive,realtime ecommerce
* an email capture tool - regwall,on exit
* communicate effectively - email send
* trusted social referral tracking
* stat collection - real data in real time


##Ecommerce
* Dashboard - Order Management
* Dashboard - Customer Management
* Shop Themes
	*   Theme designer
	*	Themes packages
	*	Theme upload
* Product Catalog
* Cart 
	*  Checkout	
	*  Account creation
		* Facebook Login
		* Google Login
* Payment Methods
	* 	paypal
	* 	stripe
	* 	balancedpayments
* Shipping Methods
	*   USPS
	* 	FedEx
	*	UPS
	*	Shipwire
	

##Communication
* Email send
* Email Templates, Themes, default theme
* Email connectors
	*  Mailchimp
	*  Mailgun
	*  Sailthru
	*  Bronto
	*  Amazon SES
* Text Messaging
	*  Phone # collection
	*  SMS Sending	 	


##Connectors
* mixpanel
* google analytics
* google adwords api
* mailchimp
* instagram
* faceboook
* twitter


##Core

* Dashboard
* Reaction smart package manager
* PaaS management

Some devops decisions:
Shared environment?
Developer friendly - server access
Individual Servers?
Docker.io? 

Some workflow questions:
Signup site? shared login across domain.
Enter name, company name occurs on landing site -> uses information to create instance and then rest of setup occurs there.
mycompany.reactioncommerce.com/dashboard
Directs to a new instance? creates new instance or shared 
PaaS services!

If site has front end modules enabled - served there - otherwise a landing page directs login to dashboard
