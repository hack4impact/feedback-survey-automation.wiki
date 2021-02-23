## Guide to Running Locally

### Required Technologies

- [Git], version `>=2.x`
- [Node.JS], version `>=15.x`
- [NPM], version `>=6.x`

### Checkout Repository

```shell
git clone https://github.com/hack4impact/feedback-survey-automation.git
cd feedback-survey-automation
```

### Install Dependencies

```shell
npm install
```

### Set up Secret Files

- Login to Google Drive with social-impact@hack4impact.org
- Navigate to the ['Secret Files' folder] in the 'Development' folder in the 'Feedback Survey Automation' folder in Drive
- Copy Files:
  - `.env` file to your root folder
  - `credentials.json` file to your root folder
  - `.clasp.json` file to your root folder

### Compile project

```shell
npm run compile
```

### Dry Run

```shell
npm run make
```

<!-- Reference Links -->

[git]: https://git-scm.com/
[node.js]: https://nodejs.org/en/
[npm]: https://www.npmjs.com/
['secret files' folder]: https://drive.google.com/drive/u/2/folders/1bQmGI75CJZfiS8ulRjO5NpijfVEbi6x8
