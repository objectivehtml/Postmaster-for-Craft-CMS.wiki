### Overview

The Mailchimp service allows you to create and send email campaigns or subscribe users to lists. This service can be configured to perform either action. Each action has its own set of settings and can be configured to your needs.

1. [Create and Send Campaign](#user-content-create-and-send-campaign)
2. [Subscribe to Lists](#subscribe-to-lists)
3. [Unsubscribe from Lists](#unsubscribe-from-lists)

---

### Create and Send Campaign

This action will create and send a campaign for each subscriber list that is specified. You can send to multiple lists of subscribers with the same request.

**Campaign Title**

A value that will be used for campaign title. If this field is left blank, the subject field will be used by default.

**Google Analytics**

Enter your Google Analytics key if you want it linked to your Mailchimp campaigns.

**Track Opens**

Do you want to track the opens for this campaign?

**Track HTML Clicks**

Do you want to track the clicks for the HTML template?

**Track Plain Text Clicks**

Do you want to track the clicks for the plain text template?

---

### Subscribe to Lists

This action will subscribe the user to the lists that have been specified. There a few options to give you full control over how your users are subscribed.

**Subscriber Email**

Enter a value that will be used for the subscriber's email.

**Subscriber New Email**

If updating an existing subscriber, this is the new email. Leave the field blank to ignore this setting.

**Double Opt-in**

Do you want to send a confirmation message before users are subscribed?

**Update Existing**

Do you want to update the profile if the email is already subscribed?

**Replace Interests**

Do you want to replace the interest groups or add to them?

**Send Welcome**

Do you want to send a welcome message once the user has subscribed?

**Profile Variables**

Enter the values of the profile variables you want to assign to the subscriber.

---

### Unsubscribe from Lists

**Subscriber Email**

Enter the email address of the subscriber. If this is left blank, the From Email field will be used.

**Delete Member**

Do you want delete the member instead of unsubscribing them from the list?

**Send Goodbye**

Do you want send a goodbye email to users that unsubscribe?

**Send Notify**

Do you want send a notification email to email in the list settings to notify them a user unsubscribed?