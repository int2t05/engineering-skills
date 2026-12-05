# Accessibility Test Automation

Use automation to catch regressions on the rendered app. Keep the project's target and applicable rules explicit, and check the installed tool version for supported rules. Exercise states after rendering, including open dialogs, expanded controls and form errors.

```js
import { AxeBuilder } from '@axe-core/playwright';

test('opens the dialog without detected axe violations', async ({ page }) => {
  await page.goto('/dashboard');
  await page.getByRole('button', { name: 'Edit settings' }).click();
  await expect(page.getByRole('dialog')).toBeVisible();
  const result = await new AxeBuilder({ page }).analyze();
  expect(result.violations).toEqual([]);
});
```

- [axe-core rule descriptions](https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md) describe individual rule coverage. Record violations and review results flagged as incomplete.
- [Storybook accessibility tests](https://storybook.js.org/docs/writing-tests/accessibility-testing) can cover component states. Full-page tests cover the surrounding navigation and composition.
- Lighthouse can track a project-specific regression signal. Keep manual keyboard, focus, status, text alternatives and assistive-technology coverage in the accessibility review.

Match CI configuration to the repository's actual runner and application startup. Test authenticated flows using a controlled session where required. Document any exclusions and verify regressions against the project’s agreed baseline.
