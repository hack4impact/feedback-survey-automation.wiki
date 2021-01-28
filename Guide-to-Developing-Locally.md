## Guide to Developing Locally

**FOLLOW ALL ['Guide to Running Locally'] STEPS FIRST!**

### Set up Clasp

```shell
npm run clasp:login
```

- This will redirect to a Google Sign in screen. Sign in with avhack4impact@gmail.com
- Click 'Allow' to allow all permissions
- To confirm that you're logged in:

  ```shell
  npm run clasp:status
  ```

Now, you are ready to start developing!

### Editing Apps Scripts

When you edit Apps Scripts (located in the `src/Helpers/AppsScript` folder), the changes are NOT reflected on the deployed Apps Scripts until you push. Then, the Node CI GitHub Action automatically pushes your Apps Script changes.

Run `npm run clasp` in order to push your local changes to production without committing and pushing.

_Note_: If you need to use secret variables in the Apps Scripts, use the format `process.env.<VARIABLE_NAME>`. Make sure that the variable is defined in the `.env` file. If it is not, follow the ['Creating Environment Variables'] wiki for steps on how to create a new environment variable.

### Creating Environment Variables

See the ['Creating Environment Variables'] wiki for information on the multi-step process of creating environment variables.

['guide to running locally']: https://github.com/hack4impact/airtable-automation/wiki/Guide-to-Running-Locally
['creating environment variables']: https://github.com/hack4impact/airtable-automation/wiki/Creating-Environment-Variables
