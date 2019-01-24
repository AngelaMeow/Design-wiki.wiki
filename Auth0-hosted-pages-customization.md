## How do I know when to use this customization guide?

The answer is simple. When in your project you're going to use the ** Auth0 Hosted Pages** for authentication. Those pages are: Login and Password reset. Knowing this, follow the instructions to customize it according to your project's UI. 

On the other side, if you need a more customized authentication process. Please go to read the [Auth0 documentation for custom user interface](https://auth0.com/docs/libraries/when-to-use-lock#custom-user-interface).


## Getting Started with the customization

#### Auth0 Theming

Auth0 offers a few theming options to edit. With this you can set up the **logo**, **Primary color**, **Auth button** and **Auth button label**  
<https://auth0.com/docs/libraries/lock/v11/configuration#theming-options>

For the Button the properties enabled to customized are basically colors. 

To adapt the Login page properly to your design I have created some styles that override the default Auth0 theme and provides more flexibility for us. And this is what comes up next. 

#### Custom-extreme Theming 

Once you or the developers have created the tenant and Hosted pages on Auth0. You can go to the **Hosted Pages** section on Auth0 management portal and follow these few steps: 