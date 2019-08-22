This section describes how to implement Google Optimize for A/B testing the MorphL predictions integration. 

## Prerequisites
Add the MorphL script from Google Tag Manager, as described in the [Integrating Predictions - Vanilla Javascript Sample Code](https://github.com/Morphl-AI/MorphL-Model-Ecommerce-Shopping-Stage/wiki/Integrating-Predictions-in-a-Website-or-Web-App) guide.

Set the ... attribute to the following value: ...

## 1. Configure A/B test on Google Optimize

### Step 1: Create and Configure Optimize Account

1. Go to: [https://optimize.google.com/](https://optimize.google.com/) and create a new account
1. Add a new container

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-create-container.png" alt="Google Optimize - Create container" width="500">

### Step 2: Create Optimize Experience
1. From your new container, add a new experience. Choose `A/B test` for the experience type.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-create-experience-step1.png" alt="Google Optimize - Create Experience" width="600">

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-create-experience-step2.png" alt="Google Optimize - Create Experience" width="600">

### Step 3: Add Optimize Variants

1. Add new variant. The `Original` will be added automatically.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-variant-step1.png" alt="Google Optimize - Add Variant" width="600">

2. Enter a new name for your variant

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-variant-step2.png" alt="Google Optimize - Set Variant Name" width="500">

3. Edit your variant

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-variant-step3.png" alt="Google Optimize - Edit Variant" width="700">

4. Click the square button in the top left corner. Enter `body` as the `Element Selector` and choose `Attribute` from the drop down menu.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-variant-step4.png" alt="Google Optimize - Choose Element Selector" width="700">

5. In the pop-up window, set the `Attribute` as `data-morphl-assisted` and the `Value` as `1`.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-variant-step5.png" alt="Google Optimize - Set Attribute Value" width="500">

1. Click the `Save` button in the top right corner to save your settings. Click the `Done` button to exit the variant edit window.

### Step 4: Link Google Analytics and Generate Script

1. From your Optimize experience settings, click the `Link to Analytics` button.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-link-google-analytics.png" alt="Google Optimize - Link Google Analytics" width="700">

2. From the pop-up window, select your Google Analytics account and the view that you want to link with.

3. From the pop-up window that appears, copy your Optimize container ID

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-container-id.png" alt="Google Optimize - Link Google Analytics" width="700">

### Step 5: Set Objectives

...

### Step 6: Target Returning Users

...

## 2. Configure Optimize in Tag Manager

Once you have the information above, follow these steps to configure Optimize in Tag Manager:

### Step 1: Add Optimize Tag

1. Sign in to Tag Manager and select an account.
1. Click `Tags > New`.
1. Click `Tag Configuration` > `Google Optimize`.
1. Enter your `Optimize container ID`. Take your Google Optimize container ID you copied in the previous step and paste into your tag settings here.
1. Select a `Google Analytics Settings` variable.
1. Click `Save` and save the tag without triggers.

### Step 2: Trigger optimize tag

1. Open the Analytics page view tag for the Analytics property linked to your Optimize container.
1. Click `Tag Configuration > Advanced Settings > Tag Sequencing`.
1. Check the box to fire a tag before this tag fires. Under the `Setup Tag` heading, click the menu and select the desired Optimize tag.
1. Configure the Optimize tag to fire once per page, then save it.
1. Publish your Tag Manager container for the changes to take effect.

