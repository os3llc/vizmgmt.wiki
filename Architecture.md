Quick layout of the proposed architecture of this solution.

# Architecture
* PostgreSQL Database
** Configuration Parameters
 -- Visits
 -- Host DB
 -- Kiosk Devices
 - Apache + PHP
 -- Management UI
 -- Web GUI
 -- REST API
 -- Visitor GUI
 - LDAP
 -- Host LDAP
 -- Visitor LDAP
 - Devices
 -- Visitor GUI
 -- iOS Application
 
## PostgreSQL Database
 - devices
 -- id (SERIAL PRIMARY KEY)
 -- name (varchar[128])
 -- public_key (text)
 -- private_key (text)
 -- location (integer REFERENCES locations(id))
 - locations
 -- id (SERIAL PRIMARY KEY)
 -- country (varchar(2))
 -- state (varchar(128))
 -- city (varchar(128))
 -- address (text)
 -- bldg (text)
 -- floor (integer)
 -- suite (varchar(128))
 -- desk (text)
 -- other (text)
 - printers
 -- id (SERIAL PRIMARY KEY)
 -- location (integer REFERENCES locations(id))
 -- name (varchar(128))
 -- mfg (text)
 -- model (text)
 - config
 -- id (SERIAL PRIMARY KEY)
 -- name (text)
 -- value (text)
 - visits
 -- vid (SERIAL PRIMARY KEY)
 -- guestdn (varchar(2048))
 -- hostdn (varchar(2048))
 -- checkin (timestamp)
 -- verified (boolean)
 -- checkout (timestamp)
 -- badged (boolean)
 
## Apache + PHP
 - Apache Modules: SSL, Rewrite, PHP
 - PHP Extensions: LDAP, PostgreSQL, GD/Image
 - Slim PHP Framework
 - Management GUI:
 -- Update Host LDAP parameters: Servers, Base/Search DN, Authentication, etc.
 -- Update Guest LDAP parameters: Servers, Base DN/OU, Search DN/OU, Authentication, etc.
 -- Configure Host Admin Users
 -- Configure Devices
 -- Configure Locations
 -- Configure Printers
 - Web GUI
 -- Verify guest identity
 -- List currently-checked-in users
 -- Manually check users out
 -- Print/Reprint badges
 -- Video Chat with Visitor GUI
 - Visitor GUI
 -- Register/Check-in
 -- Check-out
 -- Video Chat with Web GUI
 - REST API
 -- /visitor/search/:cn (GET) -> Search for visitor based on full name
 -- /visitor/info/:dn (GET) -> Get textual visitor info by LDAP DN
 -- /visitor/picture/:dn (GET) -> Get visitor picture by LDAP DN
 -- /visitor/register (POST) -> Register a new visitor
 -- /visitor/update (POST) -> Update existing visitor with new information
 -- /host/search/:first/:last (GET) -> Search for a host based on first & last name
 -- /host/search/:cn (GET) -> Search for a host based on full name
 -- /host/notify/:mail/:guestdn (GET) -> Notify host at :mail that :guestdn has checked in.
 -- /visit/checkin (POST) -> Check a visitor in
 -- /visit/verify/:vid (GET) -> Poll to see if a visit is verified based on :vid
 -- /visit/verify (POST) -> Mark a visit as verified with vid
 -- /visit/badge/display/:vid (GET) -> Display a visitor's badge based on vid
 -- /visit/badge/print/:vid (GET) -> Print a visitor's badge based on vid
 -- /visit/search/:first/:last (GET) -> Search for a visit with first & last name of visitor
 -- /visit/display/:vid (GET) -> Display a visit based on visit id.
 -- /visit/checkout (POST) -> Mark a visitor as checked out based on visit id.
 
## LDAP
 - Host LDAP Configurable to point to AD, OpenLDAP, eDirectory, etc.
 -- Query for host information
 -- Authentication for Management & Web GUI
 - Visitor LDAP Configurable to point to existing LDAP directory/ou, or use OpenLDAP
 -- Store visitor information
 
## Devices
 - Visitor GUI
 -- Registration
 -- Check In/Out
 -- Video Chat with Web GUI
 -- Support Barcode reader for quick checkout
 - iOS Application
 -- Registration
 -- Check In/Out
 -- Video Chat with Web GUI
 -- Support reading barcodes via camera
 -- Support reading driver's license via mag reader
 -- Support driver's license barcode scanner