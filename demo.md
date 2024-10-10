# Wiki - Magento 2 Module Lokalise Translation

## Overview

This module integrates the Lokalise translation platform with Magento 2, enabling automatic synchronization of translations from Lokalise to Magento store views. The integration simplifies managing translations for multilingual stores and ensures consistent, accurate translations across your Magento store.

---
## Installation

Follow these steps to install the Magento 2 module for Lokalise translation:

1. **Install via Composer:**
   Run the following command:
   
   `composer require anasstouaticoder/magento2-module-lokalise-translation`
  
   `bin/magento module:enable AnassTouatiCoder_LokaliseTranslation`
 
   `bin/magento setup:upgrade`
   
   `bin/magento cache:flush`
## Configuration
### Generating Lokalise API Token
As an example we are translating Native magento Text from English to French (en_US => fr_FR)

![image 11](https://github.com/user-attachments/assets/b50b5469-9f9c-4be5-9360-6a5d5d059f59)


To connect your Magento 2 store with Lokalise, you first need to generate an API token from the Lokalise dashboard.
- Log in to your Lokalise account
![image 1](https://github.com/user-attachments/assets/c82428a9-f1b8-49c0-909a-4fd345c3c084)

- Click on Project Name

![image 4](https://github.com/user-attachments/assets/dbdbb13e-3f47-43e3-9ebc-b140849c3e1f)

- Go to settings

![image 5](https://github.com/user-attachments/assets/9bea04c2-03b2-424a-af2a-e7cdc8e44260)

- Get Project ID

![image 6](https://github.com/user-attachments/assets/fdea6e39-1219-4659-83c4-c6bb0a1a06a3)

- Get API Token
- Navigate to your Profile

![image 2](https://github.com/user-attachments/assets/9dde69f6-a06e-438f-ad1d-6847e7a77e2e)



- Generate an API Token Scroll down to the "API Tokens" section. Click on "Generate New Token", select **read only API token** and click "Generate". Copy this token as you will need it to configure the module in Magento.
![image 3](https://github.com/user-attachments/assets/0d8c04fe-3faa-4f81-b9ab-7f14f3927a29)

### Setting up the Module in Magento
- Go to the Magento Admin Panel
![image 7](https://github.com/user-attachments/assets/59262773-5a60-4d54-b531-10c3dd1ecb30)

- Configure Lokalise API Settings
Under the "Lokalise Translation" section, add the following details:
1. Enable : Yes
2. API Key: Paste the API token generated from the Lokalise dashboard.
3. Project ID: Enter the Project ID from Lokalise.

![image 8](https://github.com/user-attachments/assets/825595a6-7b15-4252-b559-dc1848525e06)

4. Locale Mapping: Map Magento locale codes to corresponding Lokalise languages.

![image 9](https://github.com/user-attachments/assets/9cc2a22c-e3d1-4861-a345-351163837afc)

5. Save the configuration.
6. Purge Magento Cache.
![image 10](https://github.com/user-attachments/assets/1015e517-caa5-4168-92e8-c6bc29f0039a)

## How to Use the Module
Once configured, the module automatically synchronizes translations from Lokalise based on the store view’s locale ex: fr_FR.

Viewing Translations:
After refreshing a page, you can view translated texts directly on the Magento storefront. Here's an example of a store page with translated content:

![images](https://github.com/user-attachments/assets/c9517ff2-a5e1-4a5a-abe6-b38ba5db98f8)

## FAQs
- Q: What happens if a language is not defined in Lokalise keys?
- A: If a language is missing in Lokalise, the module will fall back to Magento’s default translations or display the original text.

- Q: How do I troubleshoot synchronization issues?
- A: Ensure that your API token and project ID are correct and that the required language keys exist in Lokalise. You can also check Magento logs file  for any error messages, the log file is located at Magento root/var/log/at_lokalise.log.

- Q: How do I apply changes I made in Lokalise Translation in Magento?
- A: You can apply changes by purging the Translation Cache either in the Magento back office or via CLI using the command: $ bin/magento c:f translate.

## Support
For any issues or questions, please open a GitHub issue or contact me at [anass1touati@gmail.com](mailto:anass1touati@gmail.com).

