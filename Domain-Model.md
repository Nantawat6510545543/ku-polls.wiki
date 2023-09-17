# Defining the Domain Model

The concept of a Domain Model revolves around encapsulating the fundamental principles, entities, and interconnections within the scope of an application's domain. It serves as an abstract representation of the tangible and intangible elements, processes, and regulations that define the problem space.

#  Domain Model in the Context of ku-polls
![](https://media.discordapp.net/attachments/792408182893969449/1152663276715507802/268004819-8a99f96c-1671-4a2c-83d3-0c317762c2f3.png?width=1025&height=214)

The ku-polls project's domain model is vividly illustrated in the accompanying image. It outlines four primary entities as follows:

- `User`: The User entity embodies the user accounts permitted to participate in polls. It is built upon the foundation of Django's User model, offering a structured framework for user management.

- `Vote`:This entity represents a user's vote for a specific 'Choice'. It intricately records both the user casting the vote and the choice they opt for.

- `Choice`: Here, we have an entity that signifies the options or selections users can choose from within a poll question. Intrinsically linked to a 'Question', it features attributes like 'choice_text' and diligently keeps track of the votes it accumulates, facilitated by the interconnected 'Vote' model.

- `Question`: This entity embodies a poll query that users can actively participate in. Additionally, it boasts function  to determine whether the question is open for voting or has already concluded.

# Interrelations Among Entities

The interplay among these entities is essential to comprehend the dynamics of the domain model:

- A `Question` can encompass multiple `Choices`, establishing a one-to-many relationship.
- A `Choice` is inherently linked to a single parent `Question`.
- `Vote` are inextricably tied to both a specific `Choice` and a particular  `User`, effectively capturing the identity of the voter and the choice they endorsed.
- A `User` can cast multiple `Votes` across a diverse array of `Choices` and `Questions`, reflecting their active participation in the polling system.
