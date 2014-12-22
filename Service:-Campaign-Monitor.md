### Overview

This service allows you to use Campaign Monitor to create and send email campaigns and subscribe users to lists. This service can be configured to perform either action. Each action has its own set of settings and can be configured to your needs.


1. [Create and Send Campaign](#user-content-create-and-send-campaign)
2. [Subscribe to Lists](#subscribe-to-lists)
3. [Unsubscribe from Lists](#unsubscribe-from-lists)

---

### Create and Send Campaign

**Campaign Name**

Enter a unique name for your campaign. If this field is not unique, your campaign will not be created. You can always append `{{ "now"|date("Y-m-d H:i:s") }}` to your Campaign Name to ensure the value is always unique.

**Confirmation Email**

Enter the email address of the user to receive the confirmation email that the campaign has been sent.

**Segment Id's**

Enter any segment id you wish to use for your campaign. If you do not enter any segment id's this field will be ignored.

---

### Subscribe to Lists

**Subscriber Name**

Enter the name of the subscriber. If this is left blank, the From Name will be used.

**Subscriber Email**

Enter the email address of the subscriber. If this is left blank, the From Email will be used.

**Resubscribe User**

If the user has been previously deleted or made inactive, then set this property to true to ensure they are resubscribed to the list.

**Custom Variables**

Enter the names values of the custom fields you want to assign to the subscriber.

---

### Unsubscribe from Lists

**Subscriber Email**

Enter the email address of the subscriber. If this is left blank, the From Email field will be used.