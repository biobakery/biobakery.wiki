## 1. Login to wordpress dashboard as admin
- Login as Admin in wordpress by directing to the link: (https://huttenhower.sph.harvard.edu/wp-admin)

``
If you do not have your Admin wordpress access, please feel free to ping "Sagun Maharjan" on slack.  
``

####  Create your own account with "Editor access"
- If you do not already have your own Hutlab wordpress editor account, please direct to: https://huttenhower.sph.harvard.edu/wp-admin/user-new.php
- Fill up the required information and put the role as "Editor" and hit "Add new user" button.
- Logout from the admin account and log in using the `Editor account`.

(It is not recommended to use the `admin account` for the general edits, therefore we are creating user accounts with "Editor access"-low access)

## 2. Publishing a new page
#### Step1: Cloning existing template
- Please direct to: https://huttenhower.sph.harvard.edu/wp-admin/edit.php?post_type=page
- Please right click on "Clone me" button and click "Open in new tab" option. 
- In the right sidebar, please update the `Permalink URL Slug` and `Current URI` boxes with the new `/basepath` of your choice. (Replace "template" keyword with <your_basepath>)
- Finally click on "Publish" button twice. (Note: Might ask to confirm the publish)

#### Step2: Viewing the new page
- Please direct to: http://huttenhower.sph.harvard.edu/<your_basepath>

#### Step3: Editing the new page
- Click on the `Beaver Build` option at the top menu bar. 
-  Make the necessary edits by clicking on the template blocks
- Finally click on "`Done`" and followed by "`Publish`" button to save and publish the changes. 
- Verify your changes by going to `Step 2`

## 3. Adding Media files
- Please direct to: https://huttenhower.sph.harvard.edu/wp-admin/upload.php
- Click on "Add new button"

##### Note: Maximum upload file size: 1,000 MB.
#####  Supported Files: 
- Images
- Audio
- Video
- Spreadsheets
- Archives

## 4. 301 URL Redirects

- Direct to the "301 Redirect Dashboard", by clickling the link(https://huttenhower.sph.harvard.edu/wp-admin/options-general.php?page=eps_redirects) 

- Add the new redirects and hit "save"