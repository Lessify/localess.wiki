# Welcome to the Localess wiki!

<h1 align="center">
<br/>
  <img width="200" src="img/logo.png" alt="Localess"/>
  <br/>
  Localess
<br/>
</h1>

The **Localess** helps to store internationalization in form of key-values.
The application is design to be deployed in **Firebase**. 

<img src="img/app_animation.gif" alt="Localess Video" style="border: 2px black solid">


![System Design](img/app_animation.gif)

# Supporting Localess & Lessify Project
Localess is part of the Lessify Project, is an open source project with its ongoing development made possible entirely by the support of Sponsors.
If you would like to become a sponsor, please consider:

# System Design
**Localess** is using Firebase products to run the application. 

![System Design](img/system-design.png)

Lessify UI is design to manage data in firestore, authentication and storage via Firebase SDK.
Generated data used by exposed API's is store in Storage to make it even faster to access and GCP CDN will cache it for even faster response.

## Deployment
**Localess** is using Google Cloud Platform products to build and deploy the application.

![Deployment](img/deploy.png)
