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

A page is literally a subpage on your website (e.g home, about, any other custom page).

On the admin dashboard, select the Pages menu item in the Frontend box.

[[images/light/admin-dashboard.png]]

On the top left corner press the add button (plus icon) to create a new page.

[[images/light/admin-page-list.png]]

💡 You can also edit an existing page by clicking the edit (pencil icon) button on a list item.

[[images/light/admin-page-create.png]]

Fill the title and the content fields of the create form and save it to create the page.

🤔 Pages are content types, they always have an associated metadata object reference. 

[[images/light/admin-page-edit.png]]

After you save the page some new icons will be visible on the toolbar.

👁 The view button (eye icon) only shows you the page details in a separate admin view. 

🪶 The Feather icon always takes you to the associated metadata object or back to the original content. 

## What's a metadata in Feather CMS? 

A metadata object contains additional **information** about a content type.

[[images/light/admin-page-meta-info.png]]

A page is a content type, when you create one a metadata reference will be created for you automatically.

### Generic meta information

This metadata object is based on your original page object, but you can update it anytime you want.

[[images/light/admin-page-meta-image.png]]

It is possible to set a custom preview image, title, excerpt (short description) and publish date for the metadata.

[[images/light/admin-page-metatags.png]]

This information will be used when you share your content on a social media platform (metatags).

### SEO related fields

The SEO box allows you to set Search Engine Optimization related properties of the referenced content.

[[images/light/admin-page-meta-seo.png]]

#### Slug
The slug is the user-friendly part of the URL, which identifies a content (in this case page)  on a website. 
The slug will be automatically generated for you, based on the page title, when you create your page. 
If you change your page title you have to take care of the slug update, since you might want to add a redirection rule as well.

#### Status
The status of a content manages its visibility and index property. The following status values are available:
- draft: only available directly through the slug, but SEO robots can see, but won't index it 
- published: public page, fully available everywhere (frontend, sitemap, etc.), robots can see and index it
- archived: page is not available anywhere, robots can't even see nor index it

⚠️ A published content is only available if the publish date is a past date. 
💡 You can schedule the availability of your contents by setting a future publication date.

#### Include in RSS?
If this property is true, the content will be included in the RSS feed. 

#### Canonical URL
If the page is a duplicate or republished from other site you can mark the [canonical](https://moz.com/learn/seo/canonicalization) source through this field.

### Content filters
You can apply one or more content filters in this section to transform your content.
Global content filters won't be selected by default, you can explicitly override them if you select a filter here.
You can also disable all filters by selecting the "Disable all filters" option (this disables both global & local filters).

[[images/light/admin-page-meta-content.png]]

### Design

In this section you can provide additional CSS and JavaScript snippets that are going to be part of your page.
Global (site) related CSS and JS snippets can work with local code pieces. 
In other words global code injection snippets will be kept and included before the content specific code snippets. 

## How to publish a page?

Edit the associated metadata, update the status to published and make sure that the publish date is a past date.

[[images/light/admin-page-publish.png]]

Save the metadata and click the preview (share icon) button on the top right corner.

[[images/light/page-preview.png]]

You can use HTML format or markdown (if you enable the markdown content filter) to build your pages.

💡 If you need additional resources for a given content, you can use the file module to upload assets.


### How to delete a page?

You can delete a page by using the delete button (trash icon) if you have permission to perform the operation.

The delete button can be accessed from:

- the list of pages (trash icon)
- the edit from (top right corner)
- the page viewer interface (top right corner)

If you click the icon you'll have to confirm the deletion first.

[[images/light/admin-page-delete.png]]

After you press the Delete button the page will be completely removed including the associated metadata reference.

🤔 You won't be able to delete metadata objects using the admin interface, you always have to remove the referenced content.


## How to create a menu item in Feather CMS?

[[images/light/admin-dashboard.png]]

On the admin dashboard, select the "Menus" option inside the Frontend box.

[[images/light/admin-menu-list.png]]

Feather supports multiple menus, by the system installer will create two menus by default:

- Main menu (used on the top right area on the frontend)
- Footer menu (osed on the very bottom area on the frontend)

🔨 You can add new menus and use them in your template, you can read more about this in the template docs.

Every menu can have multiple menu items you can show the list of items by clicking the items (link icon) button.

[[images/light/admin-menu-item-list.png]]

You can create a new item, edit or remove existing ones by using the corresponding buttons on the admin interface.

Let's create a new menu item for an imaginary (or not) page that is already published and it uses the 'example' slug.

Click the add (plus icon) on the top left corner.

[[images/light/admin-menu-item-create.png]]

The icon is an optional field, you can use any icon name from the [feather](https://feathericons.com) icon set.

The label is a required field, this is going to be the display name of the link, type in 'Example'.

The URL can be a full url including the scheme and domain, or a relative url starting with a trailing slash.

Fill the URL field with the /example/ value. This is an internal link that points to our example page.

The priority marks the order of the menu items, higher priority items will be ordered before others.

If the open in new window filed is true, links will open in a new browser tab or window.

The permission field is an optional field, you can associate a user permission for your link. 
If the user has no permission to view the link, it'll be hidden. 
(e.g. authenticated - only authenticated users will see the link)
You can learn more about roles, permission and access control in the related docs.

Save the form to create your menu item.

[[images/light/admin-menu-item-edit.png]]

You should be able to see your newly created menu item by visiting the front page.

[[images/light/menu-item.png]]

You can remove an existing menu item by clicking the delete button and confirming your intent.


## How to setup a redirect in Feather CMS?

First of all make sure that the redirect module was installed and you have the right permission to use it.

[[images/light/admin-dashboard-redirects.png]]

On the admin dashboard you should see a Redirect box, with the Redirects button, click it to show the list of redirects.

[[images/light/admin-redirects-list.png]]

You can create a new redirect by clicking the add button (plus icon) on the top left corner.

[[images/light/admin-redirects-create.png]]

The source is a relative URL that you want to redirect from. (e.g. /sample/)

⚠️ Please note that the source is not a slug, so you have to always include the slashes.

The destination can be any valid URL that you want to redirect to. (e.g. /example/)

The status code is the HTTP status code used for the redirection. 

- 301: [Moved Permanently](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301)
- 303: [See Other](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307)
- 307: [Temporary Redirect](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307)

Make sure that you always select the right status code for your needs (SEO). 

Click the Save button to create the redirect.

[[images/light/admin-redirects-create.png]]

Now if you enter the source URL into your browser Feather will redirect you to the given destination URL.

[[images/light/page-preview.png]]

In our case the http://localhost:8080/sample/ URL will redirect to the /example/ page.

You can remove an existing redirect by clicking the delete button and confirming your intent.

## How to use system variables?

System variables can be used to dynamically change various properties and features of your site.

Every module is allowed use the system variable API, you can read more about that in the developer docs.

[[images/light/admin-dashboard.png]]

To set a variable, you should click the Variables menu item in the System box on the admin dashboard.

[[images/light/admin-variables-list.png]]

You can search for a variable by name or value by using the search input field. Search for "not found".

[[images/light/admin-variables-list-not-found.png]]

The page not found variables are responsible for the text used on the not found (404) page.

[[images/light/page-not-found.png]]

For example if you don't like the monkey face, you can replace that by editing the icon variable.

[[images/light/admin-variables-edit.png]]

⚠️ The key is used to uniquely identify the system variable, you should NOT change that.

The name is a custom human friendly name for the variable, it is required, but you can alter it.

Feel free to replace the 🙉 in the value field with anything you want. 

[[images/light/custom-page-not-found.png]]

The full documentation about the system variables is available per module in the dev docs.

## How to use upload files?

If you enabled the file module and you have the right permission, you should see the File box on the admin dashboard.

[[images/light/admin-dashboard-bottom.png]]

Click on the Browser button to enter the file browser.

[[images/light/admin-file-browser.png]]

💡 Depending on your file storage driver and configuration, uploaded files will be stored:

- under the Public / assets folder (default configuration) when using the local driver
- inside an Amazon S3 bucket (you have to manually configure the credentials & bucket name)

You can group files by directories, you can create a new directory or upload files into the current working directory.

🔨 Every module should use a [module-name] directory inside the assets folder when uploading files.

⚠️ The tmp folder is a special directory, the system will use that to store temporary files, don't upload anything there.

To create a new directory press the corresponding button (folder icon with a plus sign) on the top right corner.

[[images/light/admin-file-new-directory.png]]

You can select the newly created directory in the file browser by clicking the name.

[[images/light/admin-file-directory-list.png]]

You can upload one ore many new files by clicking the upload button (up arrow icon) on the top right corner.

[[images/light/admin-file-upload.png]]

After you select the files press the "Upload files" button to start the upload process.

[[images/light/admin-file-upload-result.png]]

Uploaded files should be saved under the currently selected directory.

You can preview files by clicking the preview button (eye icon) on the top right side of a list element.

[[images/light/file-preview.png]]

Feel free to use the full URL of the uploaded image as an asset when creating a page or any other content.

You can delete a file or a folder (recursively) by clicking the trash icon and confirming your intent.




