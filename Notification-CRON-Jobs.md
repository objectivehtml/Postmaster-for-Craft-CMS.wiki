### Overview

Notifications are primarily meant to be sent with CRON jobs. Notifications can be setup in a couple different ways to get the desired effect. The way you choose will be determined by what best suites your needs. Notifications can be sent all at once by a single request, or each notification can be managed by unique requests.

Notifications will only be sent when their *schedule* determines it's the correct time. Each schedule has it's own unique settings and can send requests at specific times and after a specified duration of time have passed. Other times you may want to send the notification anytime a request has been sent and want to rely on the CRON job itself for the scheduling.

**Ping Url's**

To attempt to send all notifications at once use the following url:

`http://yoursite.com/postmaster/notifications/marshal`

To attempt to send only a single notification use the following url:

`http://yoursite.com/postmaster/notification/{{ id }}/marshal`

*Obviously replace `{{ id }}` with the actual notification id you want to send.*