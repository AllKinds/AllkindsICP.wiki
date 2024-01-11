# Why
We believe that having good meaningful relationships is what makes people happy. 
Allkinds aims to help people discover and build all kinds of meaningful relationships. 

We want to see the world with more people having such connections.

# How
## Meaningful relationships
Well. It's a tricky question how to find a meaningful relationship. It's also not obvious what we mean by saying 'meaningful relationship'.

We consider a few assumptions while talking about such relationships:

* We assume that as much people contribute into a relationship - as deep and meaningful it will be. We think that relationships cannot be found, they can be build. Build by exchanging time, energy, putting efforts, contributing and receiving. It takes time too.
* We also assume that we have more chances to build a lasting relationship with some people more than with others. Yes, we like to learn new things, but the more people have in common (similar values, interests, cultural settings, etc.) the more chances to build a meaningful relationship
* In order to make a relationship meaningful we need to be honest both with ourselves and others
* What is also required in the most cases is physical empathy. It should be 'pleasant' to be around a person, it should 'click'.

So while we cannot find a ready to use relationship what we can do is try to find the candidate with higher chances to build such a relationship. We can also help people to meet in the real world so they can check whether there is that 'chemistry' is the case.

## Allkinds main mechanics
When we meet new people we start with asking questions. Upon answers we understand whether it makes sense to continue the relationship or not. On Allkinds it's quite the same: 
* People can anonymously ask yes/no questions on topics they consider important
* They answer their own questions and questions from people around indicating the importance of every question
* Allkinds calculates the cohesion score between any users(accounts) as a percentage of the same answers to the same questions weighted upon importances for indicated by every person
* So people can discover those who resonate more (or less), connect and eventually meet in person.

The more questions are answered the more precise search on people is.

# What
Allkinds is web3 social network dapp and a composable protocol built on the [Internet Computer](https://internetcomputer.org/).
[Allkinds.xyz](https://allkinds.xyz) is a running MVP of the project.
> Allkinds allows individuals to discover like-minded people.

## Product
At the moment Allkinds implemented as a webapp.

### How it works, interface overview.
The interface of Allkinds is quite simple. People find each other through this algorithm: 
* People anonymously ask yes/no questions about what they consider matters 
* They answer their own questions and respond to the questions from people around
* Allkinds calculates the cohesion between two individuals as a percentage of the same answers to the same questions weighted on importances from both individuals
* Every individual can see the list of other members sorted by cohesion score and can connect with any member
* Once connected two individuals can compare answers and learn a lot about each other
* They also exchange contacts (here will be a messenger in future).
 
![Allkinds_screens](https://github.com/AllKinds/AllkindsICP/assets/66759698/7aa071b9-2cde-44bb-8d8a-49e3d3fa3bc8)


### Core ideas

#### Digital Personality Identity
When we talk about digital identities in the web3 world in most cases we think about something like KYC, maybe your digital signature, medical records, working history, some badges, achievements, confirmations on having completed something and so on.
Digital Personality Identity (DPI) on other hand is totally about individual's opinions on different topics. It represents individual's values, interests, insights. It's personality. 

As users ask and answer questions, they construct their personality profiles by creating and marking up data. 
The more answers - the more precise and detailed DPIs get.

Users have the ability to review, modify, or delete their profiles. They can update their answers, adjust the importance
assigned to questions, and add new questions as well.
What's more important - DPI profile can be compared against any other profile. Thus people can discover those who resonate more.

##### DPI with NLP
Using NLP engine can enhance the system with this benefits:
* by semantically understanding questions and answers we can create an additional dimension of data for DPIs thus making it even reacher
* recommendation system for questions would allow giving people more relevant questions to their DPIs. It would also allow to eliminate duplicate questions
* show cohesion scores on different categories of questions

There definitely will be more cases on how using ML algorithms can enhance the system.

#### DPIs for other entities
As we resonate with some we also resonate with, for example, places. We like this particular cafe for something in it more than the other one. DIY bar with open mic is not the same as a pub where one can come and support it's local football team. A place can have it's own DPI that represents it's values and qualities and attract those people who resonate with this place.

There are a few entities that we've been working already, but new ones are welcome in future.

Any member of Allkinds can create the following entities:

##### Allkinds.Teams
Team is a group of people united mostly on a business purpose. It can be a business, a startup, a department within a company and so on.
> Allkinds.Teams allows team members see how they resonate with their colleagues and create more meaningful connections within the team. 
These are the main characteristics of a Team:
* It's not listed (private) and requires an invitation link to join
* Created data (questions) 
* Any team member can:
  * see aggregate stats on answers to the questions he responded to
  * see the team common stats (number of members, questions, answers, connections)
  * not create invites

##### Allkinds.Tribes
Tribe is an any group of people united by.. something. We all belong to different tribes. To our family, friends, basketball players we play on the same court and so on.
> Allkinds.Tribes allows people within a group learn each other deeper.
These are the main characteristics of a Tribe:
* Tribe can be private (invitation only) or public
* Tribe can not be owned, it's not administered/ other than by member
* Tribe can not issue invites.

##### Allkinds.Places
A Place can be any physical entity with a geolocation that can be confirmed by the creator of a Place. It can be a cafeshop, hostel, bar, restaurant, a bench in the park, even a city.
> Allkinds.Places allows people to discover Places that resonate with them more. Places at the same time get 'the right' audience.
These are the main characteristics of a Place:
* Place has a geographical location
* One can join a Place thus Places has it's own community (Tribe)
* Place can change answers and remove questions for it's DPI
* Place can remove members from the Place
* Place can create an Event
* Place can issue invites.

##### Allkinds.Events
Event is a short event that happens in particular time at particular Place. It can be something like a conference, a hackathon, a coding boot camp, a gig, a fair-market, open air festival, you name it.
> Allkinds.Events allows its members to discover and meet 'the right people' quickly. It also allows people to express themselves on the topic of the Event.
These are the main characteristics of an Event:
* Event has start and end date
* Event can be open or private
* Event's creator can remove members from the Event and delete it's own questions (TBD)
* Event can be removed by it's creator
* Event can happen at a registered Place or have a proved geolocation
* Event can issue invites.

### Social graph features

For the nearest future we consider these the main necessary features:

#### Invitation system
We plan to use invitation only system for Allkinds. 
As for now we consider an invitation system with a limited number of invites every member has within a particular season. Once an invite is accepted the invitee gets a reward. Invites can be issued by people and Places.

Invitation system might help with the following:
* Increase the chances to build a community of early adopters that will be interested and engaged in shaping the future of the project
* In general build a strong community
* Organic growth is possible and welcome
* It can reduce the amount of bots

#### Messenger 
Probably you have already a few messengers. What you might experience is that the most of it are too 'noisy' with different contacts, channels, groups, etc.
Allkinds can provide a fully distributed secure messenger with your meaningful and trustful connections only (at the current MVP members share any contact if they want).

#### Wallet
While all members of Allkinds mint Kins by asking and answering questions they should be also able to freely transfer it to any other member. Thus the Wallet allows to send and receive coins to and from any members and interact with other wallets, etc.

#### Geolocation
Allkinds aims to help people meet each other in the real world.
Geolocation features open a set of great features for it:
* Questions should be sorted on locations or their authors
* Members can share their locations
* It enables discovering new connections in the real world
* Allkinds will reward members for meeting in the real world
* It enables Places entity.

### Proposals
While building a solution for people we want them to be able to shape it. This can be implemented through proposals where people create them and vote. In case of Allkinds the interface with questions can make it more accessable for people. (TBD).

_We are looking for a help regarding this topic. Please reach out if you would like to contribute._

### Tokenomics within the product
> While interacting with the solution people can perform two type of actions:
* add value to the system
* use computational power of the system.

The main purpose of the internal tokenomics is to build a sustainable solution.

##### Adding value
###### Asking questions
Questions on Allkinds are one of the most valuable assets. It represents what matters for a particular individual. It’s a meaningful piece of information created by a real human. 
Asking a question requires a creative effort. It require self-reflection, contemplation, thinking.

Thus every time a person asks a question he creates a valuable asset and mints a token. 

###### Answering a question
Once an individual answers a questions he expresses an opinion of a real person. Thus he creates a new valuable asset - personal opinion on a particular question and mints a token.

###### Inviting a new member
While opinions on questions expressed by even anonymised people are still valuable assets itself, what is the main driving power of the community is it’s people. By inviting a new person we bring a new creative force to the system, an individual that can create many new insights and connections. That’s of course should be rewarded (though maybe the number if invites should be limited - we are really looking for a help here - please get in touch if interested in helping).

###### More opportunities
While we can’t for-see how people will be able to contribute to the system in future we want to implement a composable protocol that will adopt when needed.


##### Using the system resources
Any time people interact with the system it requires some amount of resources. Here is a list of the most consuming operations that can be 'charged'. People can spend coins on:
* Search operations
* Create different entities (Place, Tribes, Events, etc.)
* Use for indicating importance (these coins go to the author of the question)

These operations are implemented at the moment:
| Action | +/- Coins |
| --- | --- |
| Welcome bonus | +100 |
| Create a question | +50 |
| Answer a question | +5 |
| Indicate importance | Importance |

### Protocol
We see Allkinds also as a protocol that is accessible by external services. Whether it's cohesion between you and a company on LinkedIn, between two Tinder users or a cohesion within a tribe of a crypto startup - Allkinds adds a new angle - cohesion in terms of personal values.

We see these main features for the protocol:
* registration/authentication with Allkinds account (based on the [the Internet Identity](https://identity.ic0.app/))
* maintaining DPIs with its social graph
* accessibility of DPIs through API
* composable architecture.

### DAO
We see Allkinds a pure DAO owned and managed by it's members.
_We are also looking for people who can help with this part of the project. Please, reach out._

### Kin token
We are planning on issuing a (All)Kin(s) token. 
As it was mentioned already essentially Kin coin is backed up a valuable asset - person's opinion on something. Allkinds members might be able to sell it in future as aggregate data preserving privacy if they decide so.

_We are absolutely looking for a help here. Please, reach out if you want to contribute._

## Global vision
It doesn't matter how many people will find and build a great relationship 20 or 20 million. Even one worths trying if it has a potential to make people truly happy.

Ultimately Allkinds introduces a new standard of data about people - its' personality.
We see the world where more and more people maintains his own Digital Personality Identity profile and applies it whenever the cohesion in terms of values is essential.

Allkinds aims to be a self-sustainable not for a profit platform owned and managed by its members.

Allkinds coin can be considered as a cryptocurrency where people mint it by creating valuable pieces of information. They can also freely exchange coins between each other.


## Project
### Roadmap
* Launch Allkinds.Teams with a few companies, get feedback - January, 2024
* Demo and launch Allkinds.Tribes MVP for the Dfinity Community and others, get feedback - January-February, 2024
* Extend core team to 5-6 people, develop mobile apps adding these features:
  * Messenger, notifications
  *  Geolocation features
  *  Invitation system
  *  Fully working tokenomics
  * Proposals
  * [SNS](https://internetcomputer.org/docs/current/developer-docs/integrations/sns/) ready
* Launch SNS - June, 2024
* Launch and promote Allkinds Season #1 through personal invites from the core team - June, 2024
* Launch Allkinds Season #2 publicly - December, 2024
* Launch Allkinds protocol - 2025

### Github
Here you can find the entire Allkinds code here: [https://github.com/AllKinds/AllkindsICP](https://github.com/AllKinds/AllkindsICP)

### Core team
At the moment Dima Matison and Martin Sigloch work on the project constantly. While Dima covers Product/UX/UI and CEO roles Martin codes the entire project.
Denny Weiss helps the project as a mentor.
There are few more people helping the project from time to time.

#### We are looking for a help
As there is a lot of great work ahead we are looking for more people to join the core team or help independently.
Specifically these areas are very much needed:
* Mobile developers
* Motoko developers
* UX/UI designer
* Tokenomics designer
* DAO consultant
* Community manager
* Copyrighter
* Product Owner

Please reach out to Dima: matison@gmail.com, telegram: dimatison

# FAQ for Allkinds members
<details>
<summary>Expand</summary>
* How do I know that my answers will not get public?
* Why yes/no questions only? Can I ask other types of questions?
* What does Importance do?
* What is Cohesion score?
* How Allkinds moderates questions?
* How do I report a question? What happens next?
</details>




