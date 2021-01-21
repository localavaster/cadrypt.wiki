# Linux
Step 0
Download all the files and extract to a location

Step 1
Open your terminal
run this command 

`sudo snap install flutter --classic`

This will install the Flutter SDK which is used in my program

Step 2
Optionally restart your PC and or Terminal, some had to and some didn’t, but if something is not working right, restart.

Step 3
Navigate to the extracted folder in your terminal (using CD or any equivalent)

Step 4 
Run these lines in your terminal
For the flutter config command, ensure you are using double dashes at the start with no space 

`
flutter channel dev
flutter upgrade
flutter config --enable-linux-desktop
`

then restart your terminal

Once that is done you are ready to go!

Just navigate to the folder again in terminal and run

`
flutter pub get (this only needs to be done once!)

and then whenever you want to run the program use the command below

flutter run -d linux
`
