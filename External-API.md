# External API

##1. Gmail SMTP (Email Service)
### 1.1 What is it?
**Google's email delivery system uses Simple Mail Transfer Protocol**

I used it in the project to send an email to the orphanage managers to inform them that there were volunteers offering services that matched the services the orphanage needed to work with.
```
const orphanage = await matchRepo.getOrphanageInfo(request.orphanage_id);
  if (orphanage && matches.length > 0) {
    await sendEmail({
      to: orphanage.contact_email,
      subject: 'New Volunteer Match Found',
      html: `<p>Dear ${orphanage.name},</p>
        <p>${matches.length} volunteer(s) have been matched for your request.</p>
        <p>Service: ${request.service_type}</p>
        <p>Needed on: ${request.needed_date}</p>
        <p>HopeConnect Team</p>`
    });
  }

  return matches;
};

```
![Email ](https://github.com/Hala-f-Habash/Support-Orphans/blob/main/uploads/EmailRequest.png)
