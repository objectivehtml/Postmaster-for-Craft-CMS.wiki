### Overview

To get started using Postmaster, you need to create a new *parcel*. A *parcel* is way to send users email when content is creates, updated, deleted, or other entry specific events. So from the main Postmaster screen click *Create Parcel*

![screen shot 2014-12-08 at 2 40 56 am](https://cloud.githubusercontent.com/assets/685027/5336074/37113242-7e84-11e4-8e92-40b95c46b81b.png)


### Creating your first parcel 

The first thing you'll want to do is give your parcel a title. This is a unique word or phrase that helps your identify what this parcel is and with whom it's communicating. The next thing you'll notice is *Parcel Type*. This option allows you to override the default parcel type to do custom things. Developers can create their own parcel types, but this guide only covers how to use the default parcel type, the *Email Parcel*.

![screen shot 2014-12-08 at 2 41 27 am](https://cloud.githubusercontent.com/assets/685027/5336100/e7d76dee-7e84-11e4-9d88-6dc8346f1bcb.png)

Continue down the page and start configuring your email options. Any option in the form can be static or dynamic using the Twig template engine. Anything you can do in regular templates you can do in these fields. You entry variable is already available for you and will represent the current entry that is being saved.

![screen shot 2014-12-08 at 2 42 11 am](https://cloud.githubusercontent.com/assets/685027/5336115/27ac039e-7e85-11e4-9e3b-5936c77d70e4.png)

Now that you have defined who is receiving the emails, you need to define the templates. You get two templates, one for HTML content and another for plain text. Simply enter the paths of your templates and they will be used for parsing the message contents.

![screen shot 2014-12-08 at 2 42 56 am](https://cloud.githubusercontent.com/assets/685027/5336120/31e0741c-7e85-11e4-8af3-25e0a0090041.png)

### Validation

Once you have your templates configured, it's time to start thinking about when your email is going to send. You have quite a few options. If any of the conditionals fail to validate, the email will not get sent. The first validation rule is *Triggers*. You can define if new and/or edited entries should fire an email.

![screen shot 2014-12-08 at 2 43 04 am](https://cloud.githubusercontent.com/assets/685027/5336136/7b231ee0-7e85-11e4-8836-e404c774bb0e.png)

The next validation rule is *Events*. This tells the system when to attempt to send the email.

![screen shot 2014-12-08 at 2 43 10 am](https://cloud.githubusercontent.com/assets/685027/5336153/b2c41980-7e85-11e4-94c5-58dfc7b23446.png)

The third validation rule is *Sections*. This allows you to limit which sections will used to send the email. If the entry does not belong in one of the defined sections, it will not send.

![screen shot 2014-12-08 at 2 43 14 am](https://cloud.githubusercontent.com/assets/685027/5336164/d677fb76-7e85-11e4-9e08-4275953a9d4e.png)

The fourth validation rule is *Statuses*. If the entry does have one of the defined statuses it will not send. If no statuses are defined, this rule will be ignored.

![screen shot 2014-12-08 at 2 43 20 am](https://cloud.githubusercontent.com/assets/685027/5336169/fa225c2e-7e85-11e4-9bb1-8865e6b19e3d.png)

The last validation rule is *Extra Conditionals*. This field allows you to define arbitrary logic using the Twig template engine. If the field contents is parsed and returns `FALSE`, the email will not send.

![screen shot 2014-12-08 at 2 43 24 am](https://cloud.githubusercontent.com/assets/685027/5336189/28a4e788-7e86-11e4-8411-d5d8c0b0e222.png)

### Services

Once you have all your parcel validation rules configured, the last thing to do is set the service. The service is what actually sends the email. In some cases, the services don't send emails at all. For example, a service could send an HTTP request or an SMS text message. It's really up to the implementation of each service to determine what it can do. This guide focusses on the Craft service. Use it and it will send email using your system configuration.

![screen shot 2014-12-08 at 2 43 37 am](https://cloud.githubusercontent.com/assets/685027/5336197/565754ea-7e86-11e4-91ff-a9d9ec27b789.png)