## Guide to Running Locally

### Required Technologies

- [Git], version `>=2.x`
- [Node.JS], version `>=15.x`
- [NPM], version `>=6.x`

### Checkout Repository

```shell
git clone https://github.com/YashTotale/airtable-automation.git
cd airtable-automation
```

### Install Dependencies

```shell
npm install
```

### Set up Secret Files

- Login to Google Drive with avhack4impact@gmail.com
- Navigate to the ['Secret Files' folder] in the 'Airtable Automation' folder in Drive
- Copy Files:
  - `.env` file to your root folder
  - `serviceaccount.json` file to `src/Config/serviceaccount.json`

### Compile project

```shell
npm run compile
```

### Run

```shell
npm run make
```
