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

4. Paste the styles that we're providing you here: 

```css
<style>
    /* Font specification */
    .auth0-lock.auth0-lock {
      font-family: 'Open Sans', sans-serif !important;
    }
    /* Page background */
    .auth0-lock.auth0-lock .auth0-lock-overlay {
      background: #F3F5F7!important;
    }
    /* Logo size */
    .auth0-lock.auth0-lock .auth0-lock-header-logo {
      height: 50px !important;
    }
    /* Login box styles */
    .content, .auth0-lock.auth0-lock .auth0-lock-widget {
      width: 360px !important;
    }
    .auth0-lock.auth0-lock.auth0-lock-opened .auth0-lock-widget {
      box-shadow: 0 0 20px #E1E6F0 !important;
      border: 1px solid #E1E6F0 !important;
    }
    /* Login button */
    .auth0-lock.auth0-lock .auth0-lock-submit {
      padding: 8px 14px!important;
      width: 320px!important;
      border-radius: 4px!important;
      margin: 0 auto 40px!important;
      height: 60px !important;
    }
    /* Messages */
    .auth0-lock.auth0-lock .auth0-global-message {
      width: 300px;
      margin: 20px auto 0;
      text-transform: none!important;
      font-size: 12px;
      padding: 4px;
    }
    /* Error message */
    .auth0-lock.auth0-lock .auth0-global-message.auth0-global-message-error {
      background: #F7E8E8!important;
      border: 1px solid #EDC6C6!important;
      color: #891615!important;
    }
    /* Success message */
    .auth0-lock.auth0-lock .auth0-global-message.auth0-global-message-success {
      background: #E8F0E9!important;
      border: 1px solid #C6DBC9!important;
      color: #1B702A!important;
    }
    /* Auth0 Button */
    .auth0-lock.auth0-lock .auth0-lock-badge-bottom {
      background: rgba(0,0,0,0.35)!important;
    }
    .auth0-lock-name { display: none }
    .auth0-lock.auth0-lock .auth0-lock-header-welcome { margin-top: 24px; }
  </style>
```