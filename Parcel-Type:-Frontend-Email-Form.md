### Overview

This parcel type is triggered by [front-end email forms](https://github.com/objectivehtml/Postmaster-for-Craft-CMS/wiki/Frontend-Email-Form). You can use the fields in the form to define who the sender and recipient is, or you can statically define each value. Use the Extra Conditionals field if you want to setup multiple parcels for frontend email forms to parse which one would send for a specific parcel.

**Extra Conditionals**

What extra conditionals should be used to validate this parcel? Return false is you want to prevent the email from sending.

---

### Variables

**email**

The `Postmaster_EmailFormModel` instance with all the information from the email form.

**post**

A JSON object of POST data from the form. All POST data is available.