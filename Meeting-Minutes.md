## Meeting one (17/09)

Our team is going to build a modern web app on your rented servers in the zone environment. 
The main goal of the web app is to be a data entry tool for women's support centres. The tool will streamline the data entry and move it towards being more easily manageable and less error prone. 

For that goal we shall design a web application, runnable on laptops and tablets. 

We shall create a user system that can: 
* have per user access controls
* admin accounts for managing read/write rights and creating/deleting users
* authenticate users using username/password combination (and maybe smart-id in the future)
* be in Estonian

We shall allow easy search for victims based on their national ID, name, phone number and e-mail address. 

For the main goal of the application, data entry, we will create a system that can handle accidental browser closures, internet loss and accidental submissions. The form will be limited in expressiveness to avoid input errors. All the data that the system collects will be exportable as csv or as a predefined report. 

We established that the main users of the web application will be counsellors and their admins.

The established communication channels are email, meetings or Viber.

The database must handle approximately 50 000 rows, with more increasing each year. 