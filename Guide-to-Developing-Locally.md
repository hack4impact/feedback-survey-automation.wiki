## Guide to Developing Locally

**FOLLOW ALL ['Guide to Running Locally'] STEPS FIRST!**

### Set up Clasp

```shell
npm run clasp:login
```

- This will redirect to a Google Sign in screen. Sign in with social-impact@hack4impact.org
- Click 'Allow' to allow all permissions
- To confirm that you're logged in:

  ```shell
  npm run clasp:status
  ```

Now, you are ready to start developing!

### Apps Scripts

#### Pushing Local Changes

When you edit Apps Scripts (located in the `src/Helpers/AppsScript` folder), the changes are NOT reflected on the deployed Apps Scripts until you push. When you push, the Node CI GitHub Action automatically pushes your Apps Script changes.

If you wish to to push your local Apps Script changes to production without committing and pushing, run **`npm run clasp`**

#### Constants

If you need to use constants defined in `src/Utils/constants.ts` in your Apps Scripts, import the constants as usual but add (_code below_) somewhere near the start of each file that uses constants.

```javascript
// START CONSTANTS
// END CONSTANTS
```

#### Environment Variables

If you need to use secret variables in the Apps Scripts, use the format `process.env.<VARIABLE_NAME>`. Make sure that the variable is defined in the `.env` file. If it is not, follow the ['Creating Environment Variables'] wiki for steps on how to create a new environment variable.

### Creating Environment Variables

See the ['Creating Environment Variables'] wiki for information on the multi-step process of creating environment variables.

['guide to running locally']: https://github.com/hack4impact/feedback-survey-automation/wiki/Guide-to-Running-Locally
['creating environment variables']: https://github.com/hack4impact/feedback-survey-automation/wiki/Creating-Environment-Variables
