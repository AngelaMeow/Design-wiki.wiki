## How do I know when to use this customization guide?

The answer is simple. When you're going to use the **Auth0 Hosted Pages** for authentication in a project. Those pages include: Login and Password reset. Knowing this, follow the steps listed below to customize it according to your project's UI. 

On the other side, if you need a more customized authentication process. Please go to read the [Auth0 documentation for custom user interface](https://auth0.com/docs/libraries/when-to-use-lock#custom-user-interface).


## Getting Started with the customization

Auth0 offers a few theming options to edit [check them here](https://auth0.com/docs/libraries/lock/v11/configuration#theming-options). You'll be able to change **logo**, **Primary color**, **Auth button** and **Auth button label**. But for **Auth button** the properties enabled to customized are basically just colors. 

To adapt the Login page properly to your design I have created some styles that override the default Auth0 theme and provides more flexibility for us. And this is what comes up next. 


## More advance theming 

Once the tenant is created on Auth0 and everything is ready to use. Go to the **Auth0** portal and follow these steps: 

1. Go to **Hosted Pages** is one of the options on the sidebar when you enter to your Auth0 tenant.

![Hosted Pages Section on Sidebar](https://i.imgur.com/MSDxcjJ.png)

2. Turn on the **Customize login** switch. By default is going to turn off, So make sure to click it, when it's on the background turns green (see the image below) and in that way, you can follow with the following steps.

![Customize login switch](https://i.imgur.com/VSEk3bu.png)

3. Once you have completed step 2, the HTML editor is able to start editing the CSS. Make sure you're in the HTML tab. The Preview tab will allow you to see how your style is looking on the login page.

![Default Template - HTML editor](https://i.imgur.com/ox4xLET.png)

4. Replace the Style 
