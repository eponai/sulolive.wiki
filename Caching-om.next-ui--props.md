In om.next it’s possible to overwrite the default ui->props function, which is the function that takes a component and returns it’s props. When this function has been run on the root component, the props for every ui component will have been calculated. We cache the props tree and finds a components props (if it has been calculated) with the ui path om.next provides. See:
```
eponai.client.utils/cached-ui->props-fn
```
