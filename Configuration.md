# Runtime Configuration Options

The configuration can be changed as admin in the admin panel under "Basic Configuration" and "UI Configuration"

## Basic Configuration:
Location of Calibre database:\
The location of a valid metadata.db file as created by the Calibre program. The File has to be on a mounted drive of the server running calibre-Web (for setup with Google Drive please take a look in the corresponding chapter). You only enter the path, no special care has to be taken about spaces or Non-ASCII characters. The must not be included in apostrophes. "/" or "\" work as seperators.  The name metadata.db is not allowed as part of the path. 
Example: /folder with space

Server Port:\
Changes the port Calibre-Web is listening, changes take effect after pressing submit button. To reach the Calibre-Web instance afterwards you have to change the port manually in your browser

### (Optional) SSL Configuration

For configuration of calibre-web as SSL Server go to the Config page in the Admin section. Enter the certfile- and keyfile-location, optionally change port to 443 and press submit.
Afterwards the server can only be accessed via SSL. In case of a misconfiguration (wrong/invalid files) both files can be overridden via command line options
-c [certfile location] -k [keyfile location]
By using "" as certfile/keyfile locations the server runs as non SSL server again. The correct file path can be entered on the Config page afterwards. After the next restart without command line options the changed file paths are applied.

### Update Channel

Calibre-Web provides 2 types of update. The Stable channel updates you less frequent from stable release to stable release. All releases are tested on a good base and are made for normal day use. The stable channel is the default setting.\
The nightly mode includes new features latest bugfixes, and of course newset bugs. It's only recommended to use the nightly channel if you suffer from a certain bug fixed or if you want to be on the leading edge of technology.

### Logfile Configuration

You can set the loglevel of the integrated logfiles. Default is INFO, which is recommended for normal day use. DEBUG gives you more information, especially during converting books and sending e-mails. WARNING and ERROR are less noisy as all other settings and create almost no entries. The logfiles are rotating automatically after 10kbytes of logged information are reached. The 2 old versions are backuped.\
You can specifiy a different name and different location for the logfile. logfile.log creates a logfile with this name in the Calibre-Web folder, where c:\bücher\log.log creates a logfile with the name log.log in the "bücher" folder on drive "c:". Please make sure Calibre-Web has write access to the folder you specify.
On linux you can use "/dev/stderr" to log to standard-error or "/dev/stdout" to log to the standard output.

### Feature Configuration

Enable public registration:\
Tick to enable public user registration. Users can then register with the Calibre-Web instance on their own with a valid email adress. In the SMTP Server section valid domains for registrations can be limited.
If the additional setting "Use E-Mail as Username" is set, users can not choose their own username, the e-mail address is taken as username. 
Prerequisites: The SMTP Server setup has to be completed. 

Enable anonymous browsing:\
Tick to allow not logged in users to browse the catalog, anonymous user permissions can be set as admin ("Guest" user)

Enable Uploading:\
Tick to enable uploading of PDF, epub, FB2, TXT, Mobi, AZW, AZW3, HTML, RTF, ODT, DJVU, PRC, DOC, DOCX, MP3, M4A, M4B, CBR, CBZ, and CBT files. If imagemagick library is installed, covers can be extracted from some (PDF, epub, CBT, CBZ) of the uploaded file formats. With installed rarfile covers from cbr files can be exctracted also. If a language viewing restriction is applied while uploading the book, book language is automatically set to this language to allow the user to view the recently uploaded book. Books can also be uploaded using drag and drop. Just drag your files to the main area of calibre-web, the shelf order page is excludes, all other pages work. Uploading more than one file at a time is also possible. 

Enable remote login ("magic link"):\
Tick to enable remote login, i.e. a link that allows user to log in via a different device.

### External binaries

You can choose to use calibre's ebook converter to convert ebooks from one format to another. Please choose the corresponding option. In path to convertertool the path and name of the file ebook-converter (part of calibre) has to be entered. (On Linux usualy /opt/calibre/ebook-convert, for windows it's usually c:\program files\calibre\ebook-convert.exe). Calibre offers a lot of options to modify the behavior of the ebook-converter, the options can be entered in the E-Book converter settings.\
The Kindlegen converter is *\***DEPRECATED**\** for use with Calibre-Web, will be removed in a later version and is no longer recommended for usage with Calibre-Web.
Please enter the path and filename in the field "Path to convertertool", if you wan to use it anyway (e.g. /opt/kindlegen). Please make sure that kindlegen has the excecution flag set.

### Using Google Drive integration

Calibre Calibre library (metadata.db) can be located on a Google Drive. Additional optional dependencys are necessary to get this work. Please install all optional  requirements by executing `pip install --target vendor -r optional-requirements.txt`

To use google drive integration, you have to use the google developer console to create a new app. https://console.developers.google.com.

1. After login create a project:

![Dashboard](images/gdrive/dashboard.png)

2. Choose a name and save the project:

![Create project](images/gdrive/create_project.png)

3. Activate the API for the created project by clicking on enable APIs and services or API library

![Activate API](images/gdrive/activate_api.png)

4. Choose Google Drive API from the listed Apps

![API Library](images/gdrive/library.png)

5. Enable the Google Drive API by clicking on enable

![Enable Gdrive](images/gdrive/gdrive_enable.png)

6. Click on Configure consent screen:

![Configure Consent screen](images/gdrive/consent_screen.png)

8. Enter\
your e-mail adress,\
the applications name,\
the domain name of your application \
and add scope for '../auth/drive':

![Setup Credentials](images/gdrive/setup_credentials_oauth.png)

Save your changes.

8. Click on create credentials in the following screen:

Choose OAuth Client ID from the selection.

![API enabled Dashboard](images/gdrive/create_credentials.png)

9. Choose the app type: Web-application, enter in the field 'Authorized redirect URIs' the complete domain adress with the callback path: CALIBRE_WEB_URL/gdrive/callback\
E.g.: For a https connection to example.com where Calibre-Web is located in the folder 'test' you have to enter:
https://example.com/test/gdrive/callback
The address has to be public, localhost, http://internalServername or similar wont work. The field can't be empty.

![Web application](images/gdrive/web_app.png)

10. Google is now presenting your client ID and your client secret. We just close the popup, we download the informations.

![Setup Finished](images/gdrive/setup_finished.png)

11. Now we download the informations in json format by clicking on the download button on the overview page

![Download credentials](images/gdrive/finished_overview.png)

12. Download json file and place it in `calibre-web` directory, with the name `client_secrets.json`

13. Final step is the verification of your domain. 

![Download credentials](images/gdrive/domain_verification_start.png)
 
14. First you need to add your domain (this is the adress, if you want to access your server from the internet) to the **google search console**:

![Domain verification](images/gdrive/verify_domain.png)

15. Please follow the steps there for verifiying the domain address 

The one one the right is the easiest for self hosted domains. 
After entering your domain name, download the html file and make it accessible under the address http[s]://[your-domain-name]/[filename] 

16. Afterwards you can enter your domain to the screen from step 14 and activate your domain 

![Domain verification](images/gdrive/domain_verified.png)



The Drive API should now be setup and ready to use, so we need to integrate it into Calibre-Web. This is done as described below:\

1. Open config page (here shown during initial setup, can also be done later)
2. Enter the location that will be used to store the metadata.db file locally, and to temporary store uploaded books and other temporary files for upload ("Location of Calibre database"). The metadata.db file has to exist and should be consitent with the books stored on Google Drive.
3. Tick Use Google Drive\
![Inital config](images/gdrive/inital_config.png)

4. Click the "Submit" button. If done during inital config, please login to Calibre-Web and go to admin section, Basic config. Login should be done to the outside adress of your instance, because you are redirected from Google to this address during authentication process.

5. Now select Authenticate Google Drive
![Authenticate Google](images/gdrive/authenticate_gdrive.png)

6. This should redirect you to Google. You are warned the app isn't verified and you have to show advanced options and click on the "Go to ... unsafe" button. After allowing it to use your Drive, it redirects you back to the previous config page of your Calibre-Web instance.
![Google login](images/gdrive/google_login.png)

![Allow authenticate](images/gdrive/google_allow.png)

7. Select the folder that is the root of your calibre library on Gdrive ("Google drive Calibre folder")
![Select Google Drive folder](images/gdrive/google_return.png)

8. Click the "Submit" button
9. Google Drive should now be connected and be used to get images and download Epubs. The metadata.db is stored in the calibre library location. Upon Upload of new books the calibre library folder acts as temporary folder before the final upload to Google Drive.

#### Google Drive Optional configuration
If your Calibre-Web is using https, it is possible to add a "watch" to the drive. This will inform us if the metadata.db file is updated from outside and allows us to update our calibre library accordingly.
Additionally the public adress your server uses (e.g.https://example.com) has to be verified in the Google developer console. After this is done, please wait a few minutes, then

10. Open config page
11. Click enable watch of metadata.db
12. Note that this expires after a week, so you need manually refresh it

## UI Configuration:

Title:\
The title of the instance of Calibre-Web can be changed (usefull if you are having more than on instance running). The name is shown in  the upper left corner of the webpage.

Books per page:\
Limits the number of book covers shown on one page (and the number of books loading during the infinite scrolling mode). To prevent the infinite scrolling mode set the "Books per page" to a number displayed on one page in your browser. In this case you will see pagination informations on the bootom of the page (only valid for the Standard Theme) 

No. of random books:\
Limits the number of books showning up in the random books section. To deactivate the feature untick the "Show random books in detail view" on the user's settings page.

No. of Authors to Display before hiding:\
If books having many authors, cover view pages can be very confusing. Therefore it's possible to limit the number of authors shown in this case. Entering a zero deactivates this feature and all authors are shown.

Theme:\
Currently Calibre-Web supports two theme, the Standard ligh one, and the dark Caliblur! plex like theme.

Regular expression for ignoring columns and Link read/unread status to Calibre column:\
If you having a bool custom column in Calibre you can use it as a "global" read/unread status (only usefull in single user environments) In this case you can select this column in the Link read status. After saving the Read/Unread selection on each book is read from this column and also saved to this field in the calibre-database. Furthermore you should Enter this column name to the "Regular expression for ignoring columns", so the column isn't showing up twice in Calibre-Web.\
Example: `.\*` would exclude all custom columns, `Read` only the column with the name column, `^My\scol.\*` all Columns starting with `My col`.
The filtering is based on the columns name (headline in german Calibre) and not the column lookup 

Regular expression for title sorting:\
Calibre stores internally the title and a "sorted title". Title often starting with articles like "A" in english, or "Die/Der/Das" in german, which make no sense to sort after, therfore all of the listed words in these field are ignored for sorting the title. The default is taken from a german Calibre program. For french it should be something like "^(Le|La)\s"

Link Read/Unread Status to Calibre Column:\
In a single user Calibre installation you can use a boolean custom column to keep track of your read and unread books. Calibre-web can do the following. You can link the Calibre status to the read/unread status in Calibre-Web. As mentioned above this only works in a SINGLE USER use-case. If you are having more than one user in Calibre-Web this will cause trouble, because the read/unread status is used for all users, so if one user ticks a book as read, all users will see this book as read. In a multiuser Calibre-Web use case it's absolutly manatory not to use this feature.\
How to use the feature?
1. Open Calibre (the Desktop program) and create a boolean custom column name it accordingly (e.g. Read Status)
2. Calibre will ask you for a restart to apply the change. Afterwards please close Calibre
3. For safety reasons it's recommended to restart Calibre-Web
4. Log in to Calibre-Web as admin and go to Admin->UI configuration->View Configuration
5. The field "Link read/unread status to Calibre column" should now offer a selection of all boolean custom columns of the corresponding Calibre library, select the appropriate entry and save
The read/unread status is now identical in Calibre and Calibre-Web

Visibility Restrictions based on Calibre Custom Column:\
You can add restrictions based on Custom Columns if you want to hide certain books from some users (like your kids). In this setting you define the Custom Column where the restriction shall be based on. If you see None as only option, you have no text content Custom Columns in your Calibre Lib.
The restrictions are on per user base, to change the restrictions of exisiting users, goto `edit user` and than you can edit the restrictions for this specific user.


### Default settings and visibilitys for new users

The options selected in this section define the access rights and visibilitys new users having upon registering, and the default settings for newly created users by the admin (can be changed during initial creation, or later by admins).
The visibilitys (except Visibility Restriction settings) can be changed by the users themselves later on. The Guest user (User for anonymous access) is an except from this, only admins can change the visibilities for the Guest user. 

Visibility Restrictions based on Calibre Custom Column:\
You can allow and deny the visibility of books based on the content of the Custom Colum selected by `View Restriction based on Calibre Custom Column` setting.  You can define a default Visibilitys in the `Default Visibilitys for New Users` section. Admins can change their own visibility restrictions on their own user settings page. You can restrict the visibility to only certain entries in this column (like user is only allowed to view books with entry "Kids") by allowing this Column entry, or exclude certain entries (like user is not allowed to view books with entry "Adult"). Allowing and dening content based on Custom Columns can be combined and can also be combined with restricts based on tags.

Visibility Restrictions based on Tags:\
You can allow and deny the visibility of books based on `tags`. You can define a default Visibilitys based on tags in the `Default Visibilitys for New Users` section. Admins can change their own visibility restrictions on their own user settings page. You can restrict the visibility to only certain tags (like user is only allowed to view books tagged as "kid") by allowing this tag, or exclude books with certain tags (like user is not allowed to view books with tag "Adult"). Allowing and dening content based on Custom Columns can be combined and can also be combined with restricts based on tags. 

### eBook Viewer and eBook Download

The integrated eBook viewer is available for pdf, epub, txt and cbr, cbz and cbt files. The option is showing up if user has the right to `View Ebooks`. If you are upgrading from older versions, it might be possible that the admin user lost the right to download or view books.

### Using Goodreads integration

This menu is only showing up if the optional dependencies "goodreads" and "python-Levenshtein" are installed. You need to create an API key with goodreads (www.goodreads.com) to use the feature. Currently showing authors informations are supported (view books by author)
![Goodreads](images/goodreads.png)
