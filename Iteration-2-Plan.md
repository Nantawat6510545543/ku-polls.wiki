## Goal
This iteration aims to improve the Polls App by adding voting controls, better navigation, formatting, security, and automated testing.

## Features
1. A poll has an end date. No voting is allowed after the end date.
2. Question has methods for 'is_published' and 'can_vote' with unit tests.
3. Improved Navigation: from any page a visitor can return to the polls list screen or view the results without voting.
4. The polls index allows visitors to navigate directly to the poll results page.
5. Improve formatting of the poll detail page and poll results page.
6. If a visitor enters the URL of an unpublished poll, they are redirected to the polls list page.
7. Sensitive configuration data is separated from code.
8. Automatic running of unit tests.
9. Automatic code coverage to measure how well unit tests cover the code.

## Milestone
1. The poll has an end date.
2. Navigation and access are improved.
3. The URLs of unpublished polls will be redirected.
4. Application has separation of sensitive configuration data for security.
5. Application has unit tests with automatic execution on GitHub.

## Acceptance Criteria
1. Start and finish dates are fields in the poll model.
2. The polling model provides procedures to determine if voting is permitted.
3. The results page has clearly improved.
4. All tests that are performed on GitHub pass.
5. Implement the externalize configuration option.

## Tasks
All tasks were recorded on the [Project Board for Iteration 2](https://github.com/users/Nantawat6510545543/projects/3/views/4).