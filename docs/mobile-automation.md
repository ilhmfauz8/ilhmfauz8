# Mobile automation experience

An overview of my work on Android and iOS automation for digital banking. This describes professional experience from my CV; it is not a runnable public framework or a report of a new test execution.

## The work

I led the migration from Katalon Studio to a WebdriverIO framework using JavaScript, Appium, Cucumber, and the Page Object Model. The work covered framework setup, reusable application interactions, regression coverage, and investigation of flaky tests.

The wider automation portfolio included 1,000+ test cases. Product workflows included fund transfers, QRIS, bill payments, and account management.

## Framework structure

The following diagram summarizes the framework layers described in that experience:

```mermaid
flowchart TD
    A[Cucumber scenarios] --> B[Step definitions]
    B --> C[Page Objects and shared actions]
    C --> D[WebdriverIO]
    D --> E[Appium]
    E --> F[Android and iOS devices]
    G[Self-hosted CI runner] --> D
```

| Responsibility | Contribution |
| --- | --- |
| Framework migration | Moved Katalon automation toward WebdriverIO with Cucumber and Page Objects |
| Cross-platform testing | Supported Android and iOS functional and regression coverage |
| Test reliability | Investigated flaky cases and refactored automation to improve consistency |
| Execution infrastructure | Set up on-premise mobile automation infrastructure and self-hosted runners |
| Delivery workflows | Supported scheduled, on-demand, and regression executions through internal CI/CD |
| Release quality | Supported release validation, defect investigation, and post-implementation monitoring |

## Related public work

- [Katalon API & Kafka](https://github.com/ilhmfauz8/katalon-ifg): an API and event integration example.
- [Selenium & Cucumber](https://github.com/ilhmfauz8/framework-selenium): a browser automation example using BDD features and shared interactions.
- [Karate Booking API](https://github.com/ilhmfauz8/karate-api-automation): a focused API scenario with response validation.

These examples illustrate separate testing techniques. They do not contain the banking application's private mobile automation code, credentials, or test data.

[Back to profile](../README.md)
