Calibre-web includes two files: requirements.txt and optional-requirements.txt
The two files can be edited with a text editor before installing calibre-web.
requirements.txt is the file used for the installation of calibre-web and includes the components to be installed for the proper functioning of the software.
optional-requirements.txt is the file with the optional components that are available for installation but are not installed by default.
If we want to install an optional component we have to copy it from the file optional-requirements.txt and paste it into requirements.txt. All this can be done with a text editor.
Both the requirements.txt file and the optional-requirements.txt file include basic components that in most cases are not updated to their latest version. To solve this we have to open the requirements.txt file with a text editor BEFORE installing calibre-web. Once the file is opened we can search for each component on this website:

https://pypi.org/

In the search engine of this website we are looking one by one for the components named in the requirements.txt file,or optional-requirements.txt file. As we search we will get the latest versions of each component. Once found we edit requirements.txt and change the version number of each component we want to update. Once finished we save the changes and proceed to the installation of calibre-web.