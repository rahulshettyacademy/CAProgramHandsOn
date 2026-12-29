# EventHub Real-Time Project – Playwright Solutions

Solutions for all 8 scenarios of the EventHub real-time project, written in the style of the course framework: page objects handed out by `POManager`, JSON test data in `utils/`, `customtest` fixtures, an `APiUtils` class and tags in the test titles.

| Folder | What it is |
| --- | --- |
| `javascript/` | Finished JavaScript framework, Scenarios 1 to 7 |
| `typescript/` | Same framework migrated to TypeScript, Scenario 8 |
| `.github/workflows/` | GitHub Actions workflow, Scenario 7 |

## Run it

1. Register your own account at https://eventhub.rahulshettyacademy.com/register
2. Put your email and password in `javascript/utils/loginTestData.json`: both values in `valid`, and the same email with a wrong password in `invalid`. For the TypeScript project do the same in `typescript/utils/loginTestData.json`.
3. Install and run:

```bash
cd javascript
npm install
npx playwright install
npx playwright test
```

Use a practice account only. This file is committed with the framework, so anyone who can see your repository can read the password.

## Where each scenario is solved

| Scenario | Spec | Framework code |
| --- | --- | --- |
| 1. Bootstrap and login | `tests/login.spec.js` | `playwright.config.js`, `LoginPage`, `HomePage`, `POManager`, `loginTestData.json` |
| 2. Events catalog and filters | `tests/events.spec.js` | `EventsPage`, `eventsTestData.json` |
| 3. Book and verify | `tests/booking.spec.js` | `EventDetailPage`, `MyBookingsPage`, `BookingDetailPage`, `bookingTestData.json` |
| 4. Fixtures and storage state | `tests/signedInSession.spec.js` | `fixtures/fixtures.js`, `utils/globalSetup.js` |
| 5. Create by API, verify in UI | `tests/hybrid/apiBooking.spec.js` | `apiBooking` fixture, `utils/APiUtils.js`, `apiBookingTestData.json` |
| 6. Mock the home page | `tests/network/homeEvents.spec.js` | `mockEvents.json` |
| 7. Selected runs and pipeline | tags in every spec | `package.json` scripts, `playwright.config1.js`, `.github/workflows/playwright.yml` |
| 8. TypeScript | everything in `typescript/` | `types/types.ts`, `tsconfig.json` |

This is one growing framework, so you see the final state. The Scenario 1 to 3 specs already use the Scenario 4 fixtures. Before Scenario 4, each spec started like this:

```js
const poManager = new POManager(page);
await poManager.getLoginPage().goTo();
await poManager.getLoginPage().validLogin(data.email, data.password);
```

After Scenario 4 the spec only asks for `signedInPOManager`.

| Fixture | Gives the test |
| --- | --- |
| `poManager` | Page objects on a signed-out page |
| `signedInPage` | Page of a new context opened from `.auth/state.json` |
| `signedInPOManager` | Page objects on that signed-in page |
| `testData` | Its own copy of the JSON data |
| `apiBooking` | Token, booking id and reference; cancels the booking in teardown |

`booking.spec.js` also imports `dataset`, because Playwright creates the test titles before any fixture runs.

## Run commands (Scenario 7)

Run these inside `javascript/` or `typescript/`. For TypeScript, use the `.ts` file names.

| Run | Command |
| --- | --- |
| Whole suite | `npx playwright test` |
| One spec file | `npx playwright test tests/login.spec.js` |
| One test by title | `npx playwright test -g "Invalid login shows an error"` |
| Only smoke | `npx playwright test --grep @smoke` |
| Everything except smoke | `npx playwright test --grep-invert @smoke` |
| One browser | `npx playwright test --project=firefox` |
| Headed | `npx playwright test --project=chromium --headed` |
| Debug mode | `npx playwright test tests/login.spec.js --project=chromium --debug` |
| UI mode | `npx playwright test --ui` |
| Another configuration | `npx playwright test --config playwright.config1.js` |
| Another base URL, Mac/Linux | `BASE_URL=https://eventhub.rahulshettyacademy.com npx playwright test` |
| Another base URL, Windows PowerShell | `$env:BASE_URL="https://eventhub.rahulshettyacademy.com"; npx playwright test` |
| Last HTML report | `npx playwright show-report` |

`BASE_URL` changes only the UI address. The API address is in `utils/APiUtils.js`.

npm scripts: `npm test`, `npm run smoke`, `npm run regression`, `npm run APITests`, `npm run UITests`, `npm run report`. The TypeScript project also has `npm run typecheck`.

## Parallel execution (Scenario 7)

Measured with `npx playwright test --project=chromium --workers=4` (11 tests), changing only `fullyParallel` in `playwright.config.js`:

| Setting | Total time | What happened |
| --- | --- | --- |
| `fullyParallel: false` (default) | 63 seconds | Files ran in parallel, tests inside a file ran in sequence on one worker. The three `booking.spec.js` tests ran one after another for 57 seconds, while the other three workers were finished after 17 seconds. |
| `fullyParallel: true` | 34 seconds | The three booking tests started together on three workers. All workers stayed busy, and tests of the same file started and finished in a mixed order. |

The slowest file decides the total time in default mode; the slowest test decides it in fully parallel mode. This is safe here because every test creates and cancels its own booking. Your times will differ with your machine and network.

## GitHub Actions

Upload this folder as the root of your repository, so `.github/workflows/` stays at the top. The workflow runs smoke, then regression, on every push and pull request, and uploads both reports even when a test fails. It runs the `javascript` folder; change `working-directory` and the artifact `path` to run `typescript`.

The pipeline fails until `loginTestData.json` has a real practice account.

## If a test fails

- **"Sold Out" or too few seats:** seats are counted per account. A test that failed halfway can leave its booking behind. Open My Bookings and click **Clear all bookings**.
- **API booking fails:** the featured event ids may have changed. Open World Tech Summit, take the number from its URL and update `eventId` in `utils/apiBookingTestData.json`.
- **Do not run both projects at the same time** on one account; they share the same seats.
