This document describes the Tag Manager settings that are required for:

* **Integrating the MorphL predictions script on an existing website.**
* **A/B test predictions using Google Optimize.**

## 1. Configure MorphL Script in Tag Manager

### Step 1: Add Custom HTML tag
1. Sign in to Tag Manager and select an account.
1. Click `Tags > New`.
1. Click `Tag Configuration` > `Custom HTML`.
1. Copy & paste your [MorphL script sample](https://github.com/Morphl-AI/MorphL-Model-Ecommerce-Shopping-Stage/blob/feature/model-v2/integrations/get-predictions-sample-code.html).
1. Add your settings in the script, as described in the [Integrating Predictions - Vanilla Javascript Sample Code](https://github.com/Morphl-AI/MorphL-Model-Ecommerce-Shopping-Stage/wiki/Integrating-Predictions-in-a-Website-or-Web-App) section.
1. Click `Save` and save the tag without triggers.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/tag-manager/tag-manager-script-tag.png" alt="GTM - Create script tag" width="600" />

### Step 2: Trigger tag

1. Open the Analytics page view tag for the Analytics property linked to your container.
1. Click `Tag Configuration > Advanced Settings > Tag Sequencing`.
1. Check the box to fire a tag after this tag fires. Under the `Cleanup Tag` heading, click the menu and select the desired `Custom HTML` tag.
1. Configure the tag to fire once per page, then save it.
1. Publish your Tag Manager container for the changes to take effect.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/tag-manager/tag-manager-script-trigger.png" alt="GTM - Trigger script tag" width="600" />

## 2. (Optional - A/B test) Configure Optimize in Tag Manager

Once your [Google Optimize container has been created](https://github.com/Morphl-AI/MorphL-Model-Ecommerce-Shopping-Stage/wiki/Setting-Up-Google-Optimize-for-A-B-Testing-MorphL-Predictions), follow these steps to configure it in Tag Manager:

### Step 1: Add Optimize Tag

1. Sign in to Tag Manager and select an account.
1. Click `Tags > New`.
1. Click `Tag Configuration` > `Google Optimize`.
1. Enter your `Optimize container ID`. Take your Google Optimize container ID you copied in the previous step and paste into your tag settings here.
1. Select a `Google Analytics Settings` variable.
1. Click `Save` and save the tag without triggers.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/tag-manager/tag-manager-optimize-tag.png" alt="GTM - Add Optimize tag" width="600" />

### Step 2: Trigger Optimize tag

1. Open the Analytics page view tag for the Analytics property linked to your Optimize container.
1. Click `Tag Configuration > Advanced Settings > Tag Sequencing`.
1. Check the box to fire a tag before this tag fires. Under the `Setup Tag` heading, click the menu and select the desired Optimize tag.
1. Configure the Optimize tag to fire once per page, then save it.
1. Publish your Tag Manager container for the changes to take effect.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/tag-manager/tag-manager-optimize-trigger.png" alt="GTM - Trigger Optimize tag" width="600" />