# Linux Installing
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

flutter channel dev

flutter upgrade

flutter config --enable-linux-desktop

then restart your terminal

Finally, the last step, In your terminal navigate to the extracted folder of cadrypt and run this command once


`
flutter pub get
`

# Linux Running

Thats it! now whenever you want to launch the program, just navigate to the cadrypt folder and run this command

For future releases, you will not have to do the above steps again

`
flutter run -d linux
`