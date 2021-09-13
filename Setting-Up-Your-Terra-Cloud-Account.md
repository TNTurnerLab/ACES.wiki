## Setting up a Google Cloud Platform account

To start, you’ll need a Google Cloud account.    You can go [here](https://accounts.google.com/signup/v2/webcreateaccount?flowName=GlifWebSignIn&flowEntry=SignUp) to sign up for one if you don’t currently have a Google account.  Next, link this account to Google Cloud Platform (GCP), link [here](https://cloud.google.com/).   If you haven’t linked your account to GCP, you’ll get a free $300 credit.  Log in to the Google Cloud Platform and activate your account by clicking on the Activate button and setting up a billing account. 

### Important Note
You’ll need to enter in some form of payment information to create a billing account, even if you are just planning on using the free $300 credit. You’ll have a billing account called “My Billing Account” which is where your free $300 dollar credit is balanced.   

### Linking your GCP account to Terra

After activating the account, you’ll then need to link Terra to your GCP billing account.  To do this, go to “Billing Accounts” tab and click on the box next to “My Billing Account” and click on “ADD MEMBER” box on the right. 
![](https://github.com/TNTurnerLab/ACES/blob/master/images/billing_setup.png)


Then add terra-billing@terra.bio to the “New Principals” box and select the role as Billing -> Billing Account User in the “Select a role” drop-down box.  Hit save. 

![](https://github.com/TNTurnerLab/ACES/blob/master/images/billing_terraemail.png)



You should see a new member Role/Principal as “Billing Account User”.  If you click the down arrow you should see either  terra-billing@terra.bio or terra-billing@firecloud.org.  Either is fine.   

![](https://github.com/TNTurnerLab/ACES/blob/master/images/billing_finishedsetup.png) 

### Setup a Billing Project on Terra

From there go to the [Terra homepage](https://app.terra.bio/), sign in with the same Google account that you used for the GCP.  Click on the drop-down menu by clicking on your name, then go to “Billing” and hit the “+ CREATE” button to make a new billing project.  Name it and make sure to select “My Billing Account” under “Select billing account” menu.   

![](https://github.com/TNTurnerLab/ACES/blob/master/images/setup_billingaccount.png)

After the billing project is setup, you're good to go!