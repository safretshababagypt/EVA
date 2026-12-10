# EYA Website v5 — Admin portfolio demo

## Set your admin password
1. Open `config.js` in a code editor.
2. Replace `PUT_YOUR_PASSWORD_HERE` with a password you choose.
3. Save the file and upload the updated site.

Click **Admin Login** in the website header and enter that password. When Admin Mode is unlocked, department pages show the Add a new project form and Remove controls. Visitors see the portfolio only.

## Important security limitation
This is a static front-end demonstration. The password is stored in `config.js`, which is downloaded by every visitor's browser and can be inspected. Hiding controls in the interface is not real access control. Portfolio entries are also saved only in the current browser's local storage, not shared with all visitors.

**Do not use this password to protect private information.** Before making the site public for real use, implement server-side authentication (for example, an admin account with a hashed password) and store portfolio entries in a server database. Then only authenticated admin requests should be allowed to add, edit, or delete projects.

## Features
- Eight separate department pages.
- YouTube links embed as video players where supported.
- Other public links appear as project links.
- Add/remove controls appear only in Admin Mode in the interface.
- Demo-only service and join forms.
