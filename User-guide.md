## How to install Feather CMS?

The first time you run Feather and visit your site you should see the welcome screen of the system installer.

During this phase you can't use your site, if you try to alter the URL in your browser Feather will redirect you back to the install page.

[[images/light/system-install-start.png]]

Press the start installation button and wait until the system can perform the necessary steps to get your site ready.

[[images/light/system-install-finish.png]]

After the setup is completed you can click the let's get started button to visit your new Feather CMS powered site. 

## The welcome screen

The welcome screen contains a few key areas:

 - Site logo (top left)
 - Main menu (top right)
 - Body (center, welcome content)
 - Footer top section (bottom area, Feather logo)
 - Footer copy (bottom area, powered by & copy text)
 - Footer menu (bottom)

[[images/light/welcome.png]]

You can click the start customizing button quickly enter the admin interface. You must be logged in in order to access the CMS.


## How to log in to Feather CMS?

You can click the login button in the footer menu to show the login screen.

[[images/light/login.png]]

After a clean install you can use the default root credentials to log in to your new site. 

By default the root user account has the following credentials:

- Email: `root@feathercms.com`
- Password: `FeatherCMS`

You have to enter your user credentials using the form fields and press the sign in button after you've filled the email and password fields.

After a successful login attempt should be redirected to the home page and see the both the admin and logout buttons in the footer menu.


## How to change your user credentials?

After you've logged in, click the admin menu in the footer. On the admin dashboard click the "Users" menu item inside the User box.

[[images/light/admin-dashboard.png]]

From the list of users, pick the root account and click on the edit button (pencil icon).

[[images/light/admin-user-list.png]]

In the edit user screen alter the email address of your user, and provide a new password.
You have to use a valid email address, otherwise you'll see an error message.
You should always pick a strong password or even better, use a password manager application.

💡 If you leave the password field empty, your password won't be changed.

[[images/light/admin-user-edit.png]]

Press the "Save" button to confirm the changes. 

The next time you log in you have to use the new credentials. 

## How to log out from Feather CMS?

If you are on the frontend of your site you can use the "Logout" button in the footer menu (bottom of the screen).

[[images/light/home.png]]

When you are using the CMS, you can click the "Sign out" button on the top right corner to simply log out.

[[images/light/admin-dashboard.png]]

## How to customize Feather CMS?

On the admin dashboard click the "Site settings" button inside the frontend box.

[[images/light/admin-dashboard.png]]

Under the site settings, you will see multiple options to change the look and feel of your site.

### Site logo

You can change the logo of your site by uploading a new image.

The logo should be in the following format:
- file type: PNG (with alpha channel)
- recommended image size: 768px x 256px
- recommended vertical (top bottom) safe area: 16px  
- recommended horizontal (left, right) safe area: 32px  

Sample site logo image:

[[images/feather-logo.png]]

💡 Feel free to download the sample image and replace your own logo with the original. 

When you are ready with your image give it a proper name ([my-brand]-logo.png) and save it as a PNG image.

Click the "Choose File" button under the site settings and select your image file.

Press the "Save" button on the bottom of the screen (scroll down) or you can use the top right floppy icon.

[[images/light/admin-site-logo.png]]

🤔 Don't worry if you keep seeing the Feather CMS logo in the admin, the site logo is only used on the frontend.

[[images/light/site-logo.png]]

💾 In Feather CMS you can always press the CMD+S shortcut to save the current form (under macOS).

[[images/light/admin-site-logo-remove.png]]

❌ If you want to remove the uploaded logo just click the "Remove" checkbox and save the form again.


### Site title & excerpt

Next to the site logo section under the general box you can set the title and the excerpt of the site.

The title will appear after each and every page (e.g. Home page - My site title), also used for meta title (SEO).

The excerpt is used as a default value for pages without meta description (SEO). 

## Global content filters

Content filters can be used to transform the content of a page. 

Frontend pages can take advantage of those filters, you can enable or disable them under the referenced metadata form.

You can setup global content filters by under the site settings, they will be applied to every content by default.

[[images/light/admin-site-content-filters.png]]

💡 You can still override global content filters on a local basis by updating them using the metadata edit form. 

⚠️ If you turn on a global content filter it won't be selected under the content metadata section.

## Localization

You can set the locale format and the time zone for your site under the site settings.

[[images/light/admin-localization.png]]

The **locale** format is used to format dates, and the current locale will be used as the lang attribute of the frontend HTML.

The **timezone** is used to calculate the publish date for various content types and also used to display date values.

## Design

You can alter some basic design variables under the site settings.

[[images/light/admin-design.png]]

The primary link color is a CSS color value, feel free to enter any hex value (with a # prefix) or any valid color name.

The secondary link color is a CSS color value, feel free to enter any hex value (with a # prefix) or any valid color name.

The font family can be a list of valid CSS font family names that you want to use for the entire site.

The base font size is a CSS font size value that will be the base font size for the entire site.

## Code injection

If you want to inject CSS code on a global level, you can use the CSS field under the site settings.

[[images/light/admin-css-injection.png]]

You can use all kind of media queries, selectors, basically anything that's a valid CSS code.

It is possible to add global JavaScript code through the JavaScript field under the site settings.

[[images/light/admin-js-injection.png]]

If you go to the front page and turn on the web inspector you can verify that the injected code is working.

[[images/light/code-injection.png]]

That's a quick and easy way to insert short CSS and JS snippets.

🔨 If you want to create your own theme, you should read the related developer documentation in the [wiki](https://github.com/FeatherCMS/feather/wiki/).

### Footer

You can alter the footer section under the site settings.

[[images/light/admin-footer.png]]

The footer is divided into four main areas:

- top
- copyright
- bottom
- menu

You can use a valid HTML code to setup your top and bottom areas using the right input fields.

The copyright text is constructed from the following parts: 
- copyright value
- &copy; symbol
- copyright prefix value
- current year

You can use the copyright value to change the first part of the text. 

Use the prefix input field to provide a "year from" value (e.g. "2015 - ")

[[images/light/custom-site-settings.png]]

As you can see it's very easy to create your own style with Feather CMS.

[[images/light/welcome.png]]


## How to create a new page in Feather CMS?

## How to publish a content in Feather CMS?

## What's a metadata in Feather CMS? 



## How to create a menu item in Feather CMS?


## How to setup a redirect in Feather CMS?

## How to use filters in Feather CMS?

## What are system variables?

---

# Frequently Asked Questions

## The .env file is missing, what's going on?
