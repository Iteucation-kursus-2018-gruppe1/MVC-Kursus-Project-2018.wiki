# Welcome to the MVC-Kursus-Project-2018 wiki!

Ønskeseddel Application (Proposed)
Initial Investigation
## Introduction

Formålet er at løse problemet med at holde styr på egne og andres ønskers. Samtidig er det sværet at koordinere ønsker mellem flere gave givere så man undgår at det bliver givet dubletter.
Problemet forsøges løst ved at lave appilication hvor en bruger kan oprette og tilføje ønsker til en ønskeseddel. Den kan så deles til andre brugere der kan se ønskerne og som samtidig har mulighed for at afkrydse hvilke gaver de har købt, den indformation deles andre brugere men ikke men ønskeseddlens indehaver.
I senere versioner bliver det kontoleret om ønskeseddlens indehaver har givet tilladelse til at anvende listen.

### 1. Ønskeseddel oprettelse
Title

### 2. Ønskeseddel deles


### 3. Ønskeseddel Vises Til Bruger


### 4. Ønskeseddel Vises til gave givere
-Kan afkrydses
MVC Model
Developers will create a model with the following model classes. For each model class, properties have been listed and descriptions given.
Table 1: MVC Model
Model  Class	Description	Properties	Data Types
User	ID: auto increment
Name: provided by user required
Password:provided by user required (6 char)	ID
Name
Password	int
String
String
Ønske	Id:auto increment 
Author ID : Ønsker ID
Title:provided by user required
Description:provided by user optional
Status: Default ukøbt	Id
Author
Title
Description
Status	int
int
String
String
Bool
			
MVC Controllers
Developers will create the following controllers. For each controller, actions have been listed and descriptions given.
Table 2: MVC Controllers
Controller	Action	Description
User	deleteUser
Login
Logout
Register	
		
		

MVC Views
Developers will create the following views. Each view has been listed together with the controller it is associated with. 
Table 3: MVC Views
Controller	View	Description
User	deleteUser
Logout
default
liste
andreØnskeseddel	

default:Egen Ønskeseddel
liste:liste over all andre brugere
andreØnsker:Ønsker
Home	LogIn
Register	
		

General Description of the Photo Sharing Web Application
Use Cases
Use Case 1: 
Use Case 2: Adding a Comment to a Photo
Use Case 3: Adding a Photo
Use Case 4: Deleting a Photo
Technical Requirements