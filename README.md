# KNC ERCES inspections

Deploy as a separate Render Node web service. Connect the private GitHub repository through New > Blueprint and select render.yaml. Enter APP_PASSWORD privately in Render. Use a unique random password of at least 14 characters. Never commit it. Check the service plan before applying.

For manual setup choose New > Web Service, Node, npm ci, npm start, and add APP_PASSWORD. Use the Render HTTPS address, never the GitHub page, for field access. Test sign-in in a private tab before sharing the address. Send the password separately.

Open in Safari or Chrome and choose Add to Home Screen if desired. Internet is required to open the form and sign in. A service restart ends existing server sessions. Sessions expire after 12 hours. Already loaded forms remain visible until closed or signed out.

Use a dedicated, screen-locked device and browser profile. Drafts and reports stay in local browser storage, unencrypted by this app. Anyone with access to the same unlocked browser profile and password may see previous reports. Clearing site data removes them. Sign out after use. Changing APP_PASSWORD and redeploying prevents future sign-ins with the old password.

Save & email creates a PDF on the device. Copy the recipients, share the PDF to Outlook or Mail, paste both addresses, verify the attachment and send. Alternatively download the PDF, open the addressed draft and attach the saved file. Confirm sending in Sent. No Microsoft integration or central report database is used.

Test with Node 24 and npm test.
