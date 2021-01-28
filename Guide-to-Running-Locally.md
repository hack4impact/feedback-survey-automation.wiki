## Guide to Running Locally

### Required Technologies

- [Git], version `>=2.x`
- [Node.JS], version `>=15.x`
- [NPM], version `>=6.x`

### Checkout Repository

```shell
git clone https://github.com/hack4impact/airtable-automation.git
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

<!-- Reference Links -->

[git]: https://git-scm.com/
[node.js]: https://nodejs.org/en/
[npm]: https://www.npmjs.com/
['secret files' folder]: https://drive.google.com/drive/folders/1kcdNls8krOBnIpDNls-hBxsc3yjfPiiB
[typescript]: https://www.typescriptlang.org/
[airtable npm package]: https://www.npmjs.com/package/airtable
[google apps scripts]: https://developers.google.com/apps-script
[clasp]: https://developers.google.com/apps-script/guides/clasp
[nodemailer npm package]: https://nodemailer.com/about/
[prettier]: https://prettier.io/
[eslint]: https://eslint.org/
[markdownlint]: https://github.com/DavidAnson/markdownlint
[editorconfig]: https://editorconfig.org/
[husky]: https://typicode.github.io/husky/#/
[lint-staged]: https://github.com/okonet/lint-staged
[technical debt]: https://www.productplan.com/glossary/technical-debt/
[github actions]: https://github.com/features/actions
[ci/cd pipeline]: https://semaphoreci.com/blog/cicd-pipeline
[scheduled github action]: https://docs.github.com/en/actions/reference/events-that-trigger-workflows#scheduled-events
