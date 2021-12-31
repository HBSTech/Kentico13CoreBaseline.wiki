[Post Redirect Get](https://en.wikipedia.org/wiki/Post/Redirect/Get) is a method of preventing Post-back when someone submits a form.  The form Posts to your controller, the controller performs whatever logic, then redirects to the next step or back to the original page (if there are errors). 

In MVC, this is somewhat complicated by the `ModelState` that gets populated with various validation errors and user inputs.  A solution is when a POST action is performed, to store the `ModelState` before the redirect in a buffer that persists between requests, then restore that model state after the redirect has occurred.  This is done through the `[ExportModelState]` Attribute that is provided in the baseline.

To restore this `ModelState` afterwards, I've created a `<vc:import-model-state />` view component that handles merging and restoring the Model with the `ModelState`

This allows you to to have a Page builder page that POSTs to a controller action, that controller action validate (adding validation errors), and redirect back to your page to show the errors.

You can see an example on the [Login Page Template](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC/Features/Account/LogIn/LogInPageTemplate.cshtml) and the [Login Post Action](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC/Features/Account/LogIn/LogInController.cs#L61)