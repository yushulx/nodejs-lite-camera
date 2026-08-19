# Node.js Multi-Barcode Scanner
This is a simple barcode scanner implemented with [lite-camera](https://www.npmjs.com/package/litecam) and [dynamsoft-capture-vision-for-node](https://www.npmjs.com/package/dynamsoft-capture-vision-for-node).

https://github.com/user-attachments/assets/2364dae9-05e2-47be-bebd-59ca69e9a919


## Prerequisites
- Obtain a [30-day free trial license](https://www.dynamsoft.com/customer/license/trialLicense/?product=dcv&package=cross-platform) for Dynamsoft Barcode Reader. Update the following code in `app.js`:
    
    ```js
    LicenseManager.initLicense("LICENSE-KEY");
    ```
    

## Installation

```bash
npm install dynamsoft-capture-vision-for-node dynamsoft-capture-vision-for-node-model litecam
```

## Usage

```bash
node app.js
```

![node.js multi-barcode scanner](https://www.dynamsoft.com/codepool/img/2025/01/nodejs-multi-barcode-scanner.png)
