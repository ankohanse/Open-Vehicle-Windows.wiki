Welcome to the Open-Vehicle-Windows wiki!

The project consists of several parts:

- Open-Vehicle-App.
  This is the main App for OVMS. You can download its latest stable version from the Microsoft Store.

- Open-Vehicle-Analyser
  TODO: Additional app to contain more detailed and technical data

- Open-Vehicle-Shell
  TODO, but this functionality might also become part of the Analyser...

- Open-Vehicle-Libnet
  Shared library with code to connect to the OVMS server. You can also use this to create your own app.

- Open-Vehicle-LibNet-Demo-*
  Examples of how to use the shared library code


Guidelines for the main App:

- The app needs to be USER FRIENDLY and understandable to non-technical users. I.e. if any of my family does not understand a certain part, then it should not be in the main app, but instead in the Analyser...

- The app needs to be GENERIC. Although not all cars models will be capable of all functions, try to keep the app as generic as possible. So no screens/buttons specific to one car model.

- No cluttering. The app is primarily aimed at desktop, laptop and tablets (although the current version will also work on Windows Mobile). Therefore, there is no need to squeeze a lot of functions and info into a single small screen, like on the Android and iOS apps. Use all of the screen and create a new screen for new topics.


Guidelines for the Analyser App:

- This one can contain all the technical stuff, like shell commands, module logs, module settings, etc...

  
