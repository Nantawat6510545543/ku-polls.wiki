# Functional Requirements:
## 1. Poll Creation:
- 1.1. Polls can have defined start and end dates or can remain open indefinitely.
- 1.2. Authorized users can create polls featuring multiple-choice questions.

## 2. Poll Response:
- 2.1. Logged-in users have the ability to answer poll questions within the designated open timeframe.
- 2.2. Users can modify their responses as long as the poll is still ongoing.

## 3. Poll Visibility:
- 3.1. Poll questions are concealed until the specified start time of the poll.

## 4. Viewing Results:
- 4.1. Once the poll commences, the results become visible to all participants.
- 4.2. Only authorized users have the privilege to cast votes.

## 5. Voting Restrictions:
- 5.1. There's an option to restrict voting to users who possess KU login credentials.

# Non-Functional Requirements:
## 1. Security and Authentication:
- 1.1. The creation and participation in polls are exclusive to authorized users.
- 1.2. User information is stored in a secure manner.

## 2. Usability:
- 2.1. The interface prioritizes user-friendliness to ensure easy interaction.
- 2.2. Clear error messages are provided in the case of rule violations.

## 3. Scalability:
- 3.1. The system is designed to effectively manage a substantial number of users and polls without encountering performance issues.

## 4. Accessibility:
- 4.1. The interface adheres to established accessibility standards to ensure inclusivity.