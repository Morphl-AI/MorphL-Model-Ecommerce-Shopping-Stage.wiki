This section describes how to implement Google Optimize for A/B testing the MorphL predictions integration. 

## Prerequisites
Add the MorphL script from Google Tag Manager, as described in the [Integrating Predictions - Vanilla Javascript Sample Code](https://github.com/Morphl-AI/MorphL-Model-Ecommerce-Shopping-Stage/wiki/Integrating-Predictions-in-a-Website-or-Web-App) guide.

Set the ... attribute to the following value: ...

## Implementing via Google Tag Manager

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

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-variant-step2.png" alt="Google Optimize - Add Variant" width="500">

1. Edit your variant

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-variant-step3.png" alt="Google Optimize - Edit Variant" width="500">

1. Click the square button in the top left corner. Enter `body` as the `Element Selector` and choose `Attribute` from the drop down menu.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-variant-step4.png" alt="Google Optimize - Choose Element Selector" width="700">

1. In the pop-up window, set the `Attribute as `data-morphl-assisted` and the `Value` as `1`.

<img src="https://storage.googleapis.com/morphl-docs/model-shopping-stage/google-optimize-setup/optimize-variant-step5.png" alt="Google Optimize - Set Attribute Value" width="500">

1. Click the `Save` button in the top right corner to save your settings. Click the `Done` button to exit the variant edit window.

### Step 4: Link Google Analytics

1. Click Google Analytics btn

1. Click Install Optimize and copy your Optimize container ID

![Creating Google Optimize Tag](https://storage.googleapis.com/morphl-docs/model-shopping-stage/optimize-container-id.png)

### Step 5: Create Google Optimize tag inside Google Tag Manager

Next you'll need to head over to Google Tag Manager > Create New Tag > Select Google Optimize tag type (it’s a built in tag).

Then take your Google Optimize container ID you copied in the previous step and paste into your tag settings here:

![Add Google Optimize Tag in GTM](https://storage.googleapis.com/morphl-docs/model-shopping-stage/optimize-tag.png)

You will also need to select a Google Analytics variable to assign to the tag. Please be sure that you have `allowLinker` set to true in one of the Fields to Set settings here:

![Allow Linker](https://storage.googleapis.com/morphl-docs/model-shopping-stage/allowlinker-true.png)

### Step 3: Create Variations


### Step 4: Set Variant 1 Target


