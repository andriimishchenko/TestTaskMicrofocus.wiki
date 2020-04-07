ui-test-task
Scenario:
1. Open https://www.booking.com/
2. Set language: "English (US)"
3. Set currency: "Euro"
4. Perform search:
- Destination: Kiev, Ukraine
- Check-in: current-month-last-day
- Check-out: next-month-first-day
- Adults: 1 adult
- Children: 1 child
- Children Age: 5 years old
- Rooms: 2 rooms
- I'm traveling for work: yes
5. Assert if results contain at least 1 option with review mark higher than "8.1" and price under "205"
EUR
Technologies
Lang: Java [MUST]
Use:
- webdriver, [MUST]
- testNg/JUnit, [MUST]
- XPath for locators [PREFFERED]
- some human readable reporting (allure, etc) [PREFFERED]
Approach:
Page Object
You may use either a generic implementation of “Page Factory” or any custom implementation of “Page
Factory” pattern (e.g. Yandex Html Elements, etc.)
Browsers: two or more browsers (ex: chrome, ff) and both on windows and nix
provide link to github and instructions how to run tests and see test results.
duration: up to 16 hours
