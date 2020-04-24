The Wizard control enables users to define ordered component sequences, which will be shown only one at a time. These are usually useful when collecting complex data from the user, which is not easy to do in a single page.
The wizard supports two modes - simple navigation through the pages (back and forth) as well as a final `completion` stage, where user can define an action after the user goes through all the pages.

The Wizard control also supports state transition between pages, making data entered in one page available to the rest of the pages.

To simplest way to create a wizard, is to use the `WizardPage` control for each page as follows:

```razor
<Wizard>
  <WizardPage>
    This is the first page of the wizard
  </WizardPage>
  <WizardPage>
    This is the second page of the wizard
  </WizardPage>
</Wizard>
```

## Appearance / Styling
While out-of the box the wizard has no defined styles, it is fully customizable.
The internal layout of the Wizard control is as follows:

```razor
<div class="@WizardPageContainerClassName">
  // pages render here
</div>
<div class="@FooterContainerClassName">
  <button class="@BackButtonClassName">@BackButtonTitle</button>
  <button class="@NextButtonClassName">@NextButtonTitle</button>
  <button class="@FinishButtonClassName">@FinishButtonTitle</button>
</div>
```

As shown above, all the CSS class names and button titles are configurable.

### Styling reference
| Setting | Required | Default value | Description |
| --- | --- | --- | --- |
| WizardPageContainerClassName | no | null | Specifies the CSS class name of the `div` container where pages are rendered |
| FooterContainerClassName | no | null | Specifies the CSS class name of the `div` container where the navigation buttons are rendered |
| BackButtonClassName | no | null | Specifies the CSS class to apply to the backward navigation button |
| NextButtonClassName | no | null | Specifies the CSS class to apply to the forward navigation button |
| FinishButtonClassName | no | null | Specifies the CSS class to apply to the wizard completion button. Note, this setting is applicable only if the wizard supports completion |
| BackButtonTitle | no | Back | Specifies the label of the backward navigation button |
| NextButtonTitle | no | Next | Specifies the label of the forward navigation button |
| FinishButtonTitle | no | Finish | Specifies the label of the wizard completion button |