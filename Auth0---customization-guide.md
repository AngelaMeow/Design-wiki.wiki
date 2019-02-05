## Introduction

**Many clients would like their brand identity to be expressed on the login page for their application.** It creates a more professional and cohesive impression on their end users. But a full custom login page takes time and effort that might be better spent on delivering features that enable someone to **DO** something that they can't do today. Login doesn't enable users to do very much unless there are features available.

**Auth0** provides a complete service of login infrastructure to authenticate users into our app. So the options for a client are:

- Use Auth0 completely as it is. 

![Auth0 without customization](https://i.imgur.com/QrvxWoG.png)

- Use Auth0 themes: you'll be able to change the **logo**, **primary color**, **Auth button** and **Auth button label**. But for Auth button the only property enabled to customize is just background-color.

![Auth0 with standard customization](https://i.imgur.com/thu7OK8.png)

[Use Auth0 theme](https://auth0.com/docs/libraries/lock/v11/configuration#theming-options).

- Fully customize the login according to your design. Then you can change more specific properties like borders,  font-related properties, padding, margins, and every CSS property that you can add as a Style.

![Auth0 with full customization](https://i.imgur.com/L8HZuCQ.png)

To apply a Full customization read this [Guide](https://auth0.com/docs/libraries/lock/v11/configuration#theming-options). 
__________________

*If you need a different template and you can't use the one Auth0 or we're providing. Please go to read the [Auth0 documentation for custom user interface](https://auth0.com/docs/libraries/when-to-use-lock#custom-user-interface).*


## Guide to Full customization

To fully customize the Login according to your design, I have created some styles that override the default Auth0 theme and provides more flexibility. And this is what comes up next. 


## Full customization 

Once the tenant is created on Auth0 and everything is ready to use. Go to the **Auth0** portal and follow these steps: 


1. Go to **Hosted Pages** is one of the options on the sidebar when you enter to your Auth0 tenant.

![Hosted Pages Section on Sidebar](https://i.imgur.com/MSDxcjJ.png)


2. Turn on the **Customize login** switch. By default is going to turn off, So make sure to click it, when it's on the background turns green (see the image below) and in that way, you can follow with the following steps.

![Customize login switch](https://i.imgur.com/VSEk3bu.png)


3. Once you have completed step 2, the HTML editor is able to start editing the CSS. Make sure you're in the HTML tab. The Preview tab will allow you to see your styles applied to the login page. 

![Default Template - HTML editor](https://i.imgur.com/ox4xLET.png)


4. Open a `<style>` tag inside the `<head>` of the HTML and paste the styles that we're providing you here: 

```css
    /* Font family */
    .auth0-lock.auth0-lock {
      font-family: 'Font-family-name', sans-serif !important;
    }

    /* Page background */
    .auth0-lock.auth0-lock .auth0-lock-overlay {
      background: #FFFFFF!important;
    }

    /* Logo size */
    .auth0-lock.auth0-lock .auth0-lock-header-logo {
      height: auto!important;
      width: 100%!important;
    }

    /* Login widget */
    .content, .auth0-lock.auth0-lock .auth0-lock-widget {
      width: 360px!important;
    }
    .auth0-lock.auth0-lock.auth0-lock-opened .auth0-lock-widget {
      box-shadow: none!important;
      border: 1px solid #DDDDDD!important;
    }

    /* Login button */
    .auth0-lock.auth0-lock .auth0-lock-submit {
      padding: 10px!important;
      width: 100%!important;
      border-radius: none!important;
      margin: auto!important;
      height: 40px!important;
    }

    /* Messages - (Error & Success shared styles) */
    .auth0-lock.auth0-lock .auth0-global-message {
      width: 100%!important;
      margin: 20px auto!important;
      text-transform: none!important;
      font-size: inherit!important;
      padding: 8px!important;
    }

    /* Error message */
    .auth0-lock.auth0-lock .auth0-global-message.auth0-global-message-error {
      background: mistyrose!important;
      border: 1px solid darksalmon!important;
      color: darkred!important;
    }

    /* Success message */
    .auth0-lock.auth0-lock .auth0-global-message.auth0-global-message-success {
      background: honeydew!important;
      border: 1px solid mediumaquamarine!important;
      color: seagreen!important;
    }

    /* Auth0 Powered by - Button */
    .auth0-lock.auth0-lock .auth0-lock-badge-bottom {
      background: rgba(0,0,0,0.5)!important;
    }
```

**Important:** These styles are just a base. Feel free to edit and/or add more properties to match your UI. Each selector is labeled with a comment so you can know in advance what are you editing.

6. Save your changes by clicking the **Save button**. Switch between the **HTML** and **Preview** tabs to see how your changes look in the HTML rendered.

5. Add a **favicon** if necessary. If you're using a custom favicon on your project. Remember to include it on the Auth0 Hosted pages too. Just add a `<link>` with the favicon specifications on the HTML `<head>`.

6. Repeat all of these steps for the **Password Reset Page**. 