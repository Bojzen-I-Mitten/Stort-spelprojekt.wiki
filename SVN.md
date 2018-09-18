# Set up and connect to the SVN.

TortoiseSVN is needed: [TortoiseSVN](https://tortoisesvn.net/downloads.html)

Install the program and go to the folder where Concussion Ball is located.

Right-click the "Concussion Ball" folder and choose "SVN checkout...".

Now you are prompted with a config window. Change the "URL of repository:" path to https://desktop-8vr0q6h/svn/SSP/.
After that remove the "\SSP" from the end of the "Checkout directory:" path. You should now have something in style with "C:\Users\BTH\Documents\Stort-spelprojekt\Concussion Ball". Note that the path before "...\Stort-spelprojekt\Concussion Ball" can differ depending on where you saved the project on your computer.

If prompted with "The target folder is not empty", choose "Checkout".

Your username is your name. With a capital letter.

Contact Albin for password.


# Pull changes from the server
Right click on the "Assets" folder in "Concussion Ball".
Select "SVN Update", this will automatically update the folder with the latest changes.

# Commit changes to the server
Right click on the "Assets" folder in "Concussion Ball".
Select "SVN Commit...", this will prompt you with a window.
Select the files or folders that you want to add to the SVN server and press OK.
This will push your changes to the SVN server.