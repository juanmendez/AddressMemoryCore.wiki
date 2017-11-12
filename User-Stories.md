Welcome to the AddressMemoryCore wiki!

### What's the purpose of this app?

* Allow user to enter several addresses manually, based on geolocation, or through google services
* Provide to the user the option to take a photo or select one to be part of the address.
* Enable the app to allow the user to view the address, select transportation mode and open up google maps app for directions
* Enable the user to also include a widget listing addresses to easily click and open directions in google maps app.

### Setup

We are going to break the app in two projects. The core of the app is what's available in this repository.

* create AddressMemoryCore including dependencies
* Create a core module object which is fed by the real application. No need for dependency injection.
* create AddressMemory project
* Hook AddressMemory to AddressMemoryCore 


### AddressesView

The user views all addresses and can create from here a new address or view detail information.

* Allow the user to view all addresses saved.
* User can select one address which opens another detailed view.
* Allow user to request to the app a new address.

### AddressesView
* allow user to enter a new address
* * let the user to fill in address by current geolocation
* * let the user enter address manually if offline
* * let the user pick one address from matching ones based on what she has entered so far
* * on top of the choices allow the user to pick a photo or select one from her gallery
* allow user to edit a previous address
* * user can edit address just as it is done above
* enable user to pick a photo or take one for her address

### Implementation:
* write unit tests which initially add addresses
* using MVP allow for view declaration to be an interface
* Test the MVP through a testing view which implements the interface
* After doing the tests connect AddressMemory with AddressMemoryCore 
* Do a simple espresso test checking the view is receiving addresses
* Include a RecyclerView which populates with addresses.
* In the core project allow for having an address selected to open another view.
* Go back to the app and implement the previous step.

### Core project must be free from Android
* Initially Mocking-Realm project was used directly to test the creation of `Realm` transactions
* `AddressProvider` is now an interface free of `Realm`, that functionality went into `DroidAddressProvider`
* `TestAddressProvider` is in the test environment implementing `AddressProvider`

