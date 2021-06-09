# ER: Requirements Specification Component

TechCouncil aims to be a platform where users can post questions and share answers for everything tech-related, whether it's how to build a custom PC, what new smartphone is the best or how to install a VPN.

## A1: TechCouncil (Collaborative Q&A)

TechCouncil is a platform where users can post questions and share answers for everything tech-related, whether it's how to build a custom PC, what new smartphone is the best or how to install a VPN.

Nowadays, information is everywhere and it's hard to find an answer for a very specific question regarding tech. The search process is tedious and sometimes ends up in more questions and uncertainty. The possibility of gathering information in one platform is a strong motivational factor for this project. TechCouncil aims to troubleshoot this issue, allowing users to come across a trustworthy platform for all tech-related information. Anyone can use it: old, young, tech-savvy or techno phobic, to ask anything and answer to what they know, if they please.

TechCouncil allows users to not only make any question relating to tech, as well as answer other questions. They can also upvote or downvote questions/answers, in case they find them relevant/correct or not. If a question is pertinent for a given user, it's also possible to follow it, therefore receiving noticications when new answers are submitted. The inquirer can select one answer as the main answer for his question. The questions are inserted in pre-defined tags (for example: "smartphone", "laptop", "python3" or "macbook-air") in order to aid in the searching process. A search bar is always present for easy question lookup and there's also a main page with a feed of the most relevant questions.
The platform also supports a point system: the more upvotes a user receives, the more "wisdom points" he/she will get. The user also receives a fair amount of "wisdom points" when his/her answer is selected as the main answer for a question. When a certain amount of "wisdom points" is reached, the user is elected as an Expert user, having priority when asking/questioning by appearing in the first places and with a verified icon. An Expert User can also create new tags.

There are 4 main types of user profiles: **Guests**, that can view any questions and answers without being logged in. Whenever they please, they can log in or sign up to become registered **Users**, being able to post questions and answers, besides reading them. They can also upvote or downvote questions based on their relevance and upvote or downvote answers based on their adequacy. When answering questions, if a user reaches a threshold of upvotes, the title of **Expert User** is awarded.

**Moderators** that in addition to user permissions, can create new tags, judge tags created by the users, ban users that did not behave accordingly, delete inappropriate questions and answers. The role **Banned User** is attributed once one of the moderators bans a user. After this, the user can no longer post new content, but still has the permission to view content and edit profile information. The last user profile is the **Administrator** whose main responsibility consists of appointing or discharging moderators.


---


## A2: Actors and User stories

The product's goal is to create an environment for every tech-related question, making it easier to find information and share knowledge.

This artifact describes the actors and user stories of the project, to serve as documentation, in an agile way.

### 1. Actors

![actors](uploads/02604d7cb681c6d7ea76c4d72af1dcbb/actors.png)

<p class="description"> Figure 1: <i><b>Actors</b> diagram</i></p>

| Identifier         | Description                                                                                                                                                                                        |       Examples        |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------: |
| User               | Generic user that has access to public information.                                                                                                                                                |          n/a          |
| Guest              | Unauthenticated user that can register (sign up) itself or sign in to to the sytem.                                                                                                                    |          n/a          |
| Authenticated User | User that has logged in to the platform and can log out, edit his/her profile and view other profiles.                                                                                             |        kikojpg        |
| Regular User       | Authenticated User that has permission to ask questions and post answers, as well as downvoting/upvoting posts and even reporting them.                                                            |        kikojpg        |
| Expert User        | Regular User that reached a threshold of upvotes, whose answers are prioritized and has the ability to create new tags.                                                                                                      |      jdiogueiro       |
| Question Author       | Regular User that can delete/edit the question and elect the best answer.                                                                                                     |      jdiogueiro       |
| Answer Author        | Regular User that can delete/edit the answer.                                                                                                |      jdiogueiro       |
| Moderator          | Regular User that can create new tags, moderate existing tags by modifying or deleting them , ban users that did not behave accordingly and delete inappropriate questions and answers. |        fiambre        |
| Admin              | User that designates the platform moderators.                                                                                                                                                      |         mp01          |
| OAuth API          | External OAuth API that can be used to register or authenticate into the system.                                                                                                                   |        Google         |
| Share API          | External API that can be used to share files across platforms.                                                                                                                                        | Facebook <br> Twitter |

<p class="description"> Table 0: <i><b>Actor's</b> description</i></p>

**Note**: the distinction between *Authenticated User* and *Regular User* is important, given the fact that some users can be banned and lose privileges. 

### 2. User Stories

#### 2.1. User

| Identifier | Name                          | Priority | Description                                                                                                                                       |
| ---------- | ----------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| US101      | Read Questions                | High     | As a _User_, I want to read questions made by other people, so that I can find topics that can clear my own doubts.                               |
| US102      | Read Answers                  | High     | As a _User_, I want to read answers for a specific question, so that I can clarify my own doubts and see other people's point of view.            |
| US103      | Home Page                     | High     | As a _User_, I want to access the home page of the website, so that I can check the overall website functionalities and most relevant activity.   |
| US104      | Search for Question                      | High     | As a _User_, I want to be able to search for a question using a search bar, so that I can find one that is similar to the doubt I have in mind.   |
| US105      | Search for Tags                       | High     | As a _User_, I want to be able to search for a tag using a search bar, so that I can find one that is related to my interests.   |
| US106      | Search for Users                     | High     | As a _User_, I want to be able to search for a user using a search bar, so that I can find people with similar interests as mine.   |
| US107      | Filter                        | High     | As a _User_, I want to be able to filter the questions using the existing tags, so that I can find a relevant question faster.         |
| US108      | About Page                    | High     | As a _User_, I want to access the about page of the website, so that I can have an in-depth knowledge of the system and functionalities.          |
| US109      | Question Page                 | High     | As a _User_, I want to access a certain question page of the website, so that I can read possible answers to the given question.                  |
| US110      | Tag Page                 | High     | As a _User_, I want to access a certain tag page of the website, so that I can see content related to a certain tag.                  |
| US111      | View Question Date            | High     | As a _user_, I want to view the post date of a question, so that I am aware of topics that may be outdated                                        |
| US112      | View Answer Date              | High     | As a _User_, I want to view the date of an answer for a specific question, so that I am aware of answers that may contain outdated information.   |
| US113      | Sort Answers                  | Medium   | As a _User_, I want to sort the answers for a specific question, so that I look through the most popular ones or the most recent ones.            |
| US114      | View if post was edited       | Medium   | As a _User_, I want know if a question or an answer has been edited, so that I know if the content as changed since I've read it.                 |
| US115      | Contact Page                  | Low      | As a _User_, I want to access the contact page of the website, so that I can contact the system owner about problems, support, doubts, bugs, etc. |
| US116      | FAQ Page                      | Low      | As a _User_, I want to access the FAQ page of the website, so that I can clarify doubts about the system usage.                                   |
| US117      | Share content to social media | Low      | As a _User_, I want to share questions and answers to my social media, so that I can show them to my friends and interact with them.              |
| US118      | View edit history             | Low      | As a _User_, I want to view the edit history for a question or an answers, if they've been edited, so that I can see what changes were made       |

<p class="description"> Table 1: <i>User Stories for any <b>User</b></i> </p>

#### 2.2. Guest

| Identifier | Name                   | Priority | Description                                                                                               |
| ---------- | ---------------------- | -------- | --------------------------------------------------------------------------------------------------------- |
| US201      | Sign up                | High     | As a _Guest_, I want to register, so that I can login to my account.                                      |
| US202      | Login                  | High     | As a _Guest_, I want to authenticate, so that I can access privileged information.                        |
| US203      | Sign up with OAuth API | Low      | As a _Guest_, I want to register using a Google account, so that I can login to my account.               |
| US204      | Login with OAuth API   | Low      | As a _Guest_, I want to authenticate using a Google account, so that I can access privileged information. |

<p class="description"> Table 2: <i>User Stories for <b>Guest</b> Users</i> </p>

#### 2.3. Authenticated User

| Identifier | Name                   | Priority | Description                                                                                                                                                                         |
| ---------- | ---------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| US301      | Log Out                | High     | As an _Authenticated User_, I want to be able to sign out of the system, so that multiple users can access the platform on the same device.                                         |
| US302      | Remove Account         | High     | As an _Authenticated User_, I want to delete/remove my account from the system, so that I will no longer be a user of the system.                                                   |
| US303      | Save Questions         | High     | As an _Authenticated User_, I want to save a certain question that I find important, so that I can view it later.                                                   |
| US304      | Follow Tags       | High     | As an _Authenticated User_, I want to follow a certain tag, so that I can stay up to date to a topic that's important for me.                                                  |
| US305      | View User Profile | High     | As an _Authenticated User_, I want to be able to check any users' profile, including my own, so that I can access information about the user in question.                                                                                |
| US306      | Edit Profile               | High     | As an _Authenticated User_, I want to be able to edit my profile, so that I can keep my information up to date.                                                                                               |
| US307      | View Questions History     | Medium   | As an _Authenticated User_, I want to be able to check a user's question history, so that I can more easily navigate to a certain question.                                                                   |
| US308      | View Answers History       | Medium   | As an _Authenticated User_, I want to be able to check a user's answer history, so that I can verify the reliability of a answer I found.                                                                   |

<p class="description"> Table 3: <i>User Stories for <b>Authenticated</b> Users</i></p>

#### 2.4. Regular User

| Identifier | Name                   | Priority | Description                                                                                                                                                                         |
| ---------- | ---------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| US401      | Ask a Question         | High     | As an _Authenticated User_, I want to be able to ask a question, so that I can clarify a doubt I have in mind.                                                                      |
| US402      | Answer Questions       | High     | As an _Authenticated User_, I want to answer any question, so that I can provide an insight based on my knowledge to the ongoing discussion.                                        |
| US403      | Upvote Question        | High     | As an _Authenticated User_, I want to be able to upvote a question, so that I can show that I found it as a non-trivial question which tackles a common source of misunderstanding. |
| US404      | Downvote Question      | High     | As an _Authenticated User_, I want to be able to downvote an answer, so that I can show that I found it off-topic, ill-formed and irrelevant.                                       |
| US405      | Upvote Answer          | High     | As an _Authenticated User_, I want to be able to upvote an answer, so that I can show that it contained useful, clear and well-written information.                                 |
| US406      | Downvote Answer        | High     | As an _Authenticated User_, I want to be able to downvote an answer, so that I can show that it was not useful or contained incorrect information.                                  |
| US407      | Report                     | High     | As an _Authenticated User_, I want to be able to report on inappropriate content (questions, answers, usernames), so that I can have a safe browsing experience within the system.                            |

<p class="description"> Table 4: <i>User Stories for <b>Regular</b> Users</i></p>

#### 2.5. Question Author

| Identifier | Name                          | Priority | Description                                                                                                                                       |
| ---------- | ----------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| US501      | Best Answer              | High   | As a _Question Creator_, I want to be able to select the best answer to my question, so that other people can see it highlighted and find the best information faster.                                                       |
| US502      | Delete Question            | Medium   | As a _Question Creator_, I want to be able to delete any of my questions, so that I can ensure that a question I found off-topic and with low quality is not visible on the website.                  |
| US503      | Edit Question              | Medium   | As a _Question Creator_, I want to be able to edit any of my questions, so that I can correct some mistakes I found after publishing the question.                                                         |

<p class="description"> Table 5: <i>User Stories for <b>Question Authors</b> </i></p>

#### 2.6. Answer Author

| Identifier | Name                          | Priority | Description                                                                                                                                       |
| ---------- | ----------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| US601      | Delete Answer              | Medium   | As an _Answer Creator_, I want to be able to delete any of my answers, so that I can ensure that a answer that could lead to misinformation and with low quality is not visible on the website.           |
| US602      | Edit Answer                | Medium   | As an _Answer Creator_, I want to be able to edit any of my answers, so that I can correct some mistakes I found after publishing the answer and also restructure it accordingly to new technology. |

<p style="text-align: right;"> Table 6: <i>User Stories for <b>Answer Authors</b></i></p>

#### 2.7. Expert User

| Identifier | Name                   | Priority | Description                                                                                                                                            |
| ---------- | ---------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| US701      | Expertise Shown        | High     | As an _Expert User_, I want my expertise to be visually recognized, so that my activity is perceived as important.                                     |
| US702      | Priority in Answers    | High     | As an _Expert User_, I want my answers to appear first for a given question, so that my opinion has more reach and influence. |
| US703      | Tag creation    | Medium     | As an _Expert User_, I want to be able to create tags when submitting questions, so that my expertise adds to the addition of more useful tags.|
| US704      | More significant votes | Medium   | As an _Expert User_, I want the ratings I give to be more relevant, so that my expertise has consequences on the website.                              |
| US705      | Flag posts             | Low      | As an _Expert User_, I want to be able to flag posts, so that I can suggest removal of questions/answers to moderators.                                |

<p class="description"> Table 7: <i>User Stories for <b>Expert</b> Users</i></p>


#### 2.8. Moderator

| Identifier | Name         | Priority | Description                                                                                                   |
| ---------- | ------------ | -------- | ------------------------------------------------------------------------------------------------------------- |
| US801      | Moderator Area                    | High     | As a _Moderator_, I want to access the Moderator Area of the website, so that I can perform moderation tasks. |
| US802      | Remove tags from question | High     | As a _Moderator_, I want to be able to add/remove tags from questions, so that tags are useful for filtering. |
| US803      | Manage tags | High     | As a _Moderator_, I want to moderate existing tags by modifying or deleting them, so that tags have a purpose and are valid. |
| US804      | Delete posts | High     | As a _Moderator_, I want to be able to remove questions/answers, so that inadequate content is never shown. |
| US805      | Ban users    | High     | As a _Moderator_, I want to be able to ban users, so that inproper behavior doesn't go unpunished. |

<p class="description"> Table 9: <i>User Stories for <b>Moderators</b></i></p>

#### 2.9. Administrator

| Identifier | Name    | Priority | Description                                                                                 |
| ---------- | ------- | -------- | ------------------------------------------------------------------------------------------- |
| US901      | Moderator election | High     | As an _Admin_, I want to add/remove moderators, so that I can manage the platform properly. |

<p class="description"> Table 10: <i>User Stories for <b>Administrators</b></i></p>

### 3. Supplementary Requirements

#### 3.1. Business rules

| Identifier | Name                     | Description                                                                                                                                                                                    |
| ---------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BR01       | Verified users           | Moderators, Admins and Expert Users are _Verified Users_.                                                                                                                                      |
| BR02       | Question tags validity              | The contents of a question must respect the tags associated to it.                                                                                                                                      |
| BR03       | Banning users            | Admins and Moderators can ban Users.                                                                                                                                                           |
| BR04       | Banning policy           | _Users_ must be banned only in cases of continuous or serious violations of the community guidelines and not out of spite.                                                                     |
| BR05       | Banned user privileges         | _Banned Users_ lose the ability to post  or edit questions and answers, downvoting or upvoting questions and answers and reporting other users.                                                                |
| BR06       | Deleting answers        | Deleted answers will remove all thread replies associated with it.                                                                                     |
| BR07       | Deleting questions       | Deleted posts will remove all thread replies associated with it.                                                                                                                                |
| BR08       | Deleting account         | Deleted accounts will have author name hidden, but all of their questions/answers will remain in the database.                                                                                 |
| BR09       | Self vote                | A Regular User can vote on their own comments or posts.                                                                                                                                                |
| BR10       | Self report              | A Regular User can't report him/herself.                                                                                                                                                                |
| BR11       | Report review            | A Moderator can review previews reports to users                                                                                                                                               |
| BR12       | Voting policy            | A Regular User can only vote on a question or answer once. Upvote/Downvote/None are the possible values.                                                                                              |
| BR13       | Edited mark              | Questions or answers that have been edited after posting will be highlighted as such.                                                                                                         |
| BR14       | Default photos           | If a Regular User or notification is not connected with a photo, they will have a default photo. The posts need to have a banner image.                                                                |
| BR15       | Upvotes and downvotes    | The specific amount of upvotes and downvotes of a post or comment are only visible by admins, if that content is reported. In all other cases, only the upvote/downvote difference is visible. |
| BR16       | Question tags number | A question must be associated with between 1 and 5 tags.                                                                            |
| BR17       | Question and Answer date | The date for an answer to a specific question must be after the date for the posting of that question.                                         |
| BR18       | Answering own Questions  | A Regular User can answer his/her own question: useful in the case where no one found an answer for it except for the inquirer.                                                                |
| BR19       | Best Answer Selection  | Selecting the best answer is a permanent action and cannot be reverted.                                                                |
| BR20       | Report Moderators  | Moderators and their content cannot be reported                                                                 |

#### 3.2. Technical requirements

| Identifier | Name            | Description                                                                                                                                                         |
| ---------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TR01       | **Usability**       | The system should be simple, intuitive and user-friendly.                                                                                                           |
| TR02       | **Security**        | The system shall not allow unauthorized access through the use of an authentication system.                                         |
| TR03       | **Scalability**     | The system must be prepared to deal with the growth in the number of users and their subsequent actions.                                                                       |                                                                           |
| TR04       | Web application | The system should be implemented as a Web application with dynamic pages (HTML5, JavaScript, CSS3 with Bootstrap v5.0 and PHP).                                                         |
| TR05       | Database        | The PostgreSQL 13.2 database management system must be used.                                                                                                         |
| TR06       | Robustness      | The system must be prepared to handle and continue operating when runtime errors occur.                                                                             |
| TR07       | Ethics          | The system must respect the ethical principles in software development, making sure that personal data is treated adequately. |

The three most critical TRs are the ones highlighted: **Usability**, because users must feel comfortable and at ease while using our platform, in order to focus only on information sharing; **Security**, because data privacy is of utmost importance; and **Scalability**, so that a great number of questions and answers can be shared simultaneously, at all times.

#### 3.3. Restrictions

| Identifier | Name      | Description                                                                                                                   |
| ---------- | --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| C01        | Team size | The development team should have no more than four elements.                                                                 |

---

### A3: User Interface Prototype

TechCouncil goal is to be a platform where users can post questions and share answers for everything tech-related.

This artifact presents the main pages that compose the User Interface and the relations between them, through a sitemap, as well as some of the main possible interactions between the user and the website, through wireframes.

#### 1. Interface and common features

The two following images highlight the common interface features in both the desktop and mobile versions, respectively.

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![interface](uploads/8382d39bce83056db8083a2329953fa1/interface.png) | ![interface_responsive](uploads/55844888d452fc92af6468b0c139e89b/interface_responsive.png)

<p class="description"> Figure 2: <i>Interface and common features</i></p>

The highlited features are:
* 1 - Header
* 2 - Search (with dropdown in the mobile version)
* 3 - Main content
* 4 - Navigation area
* 5 - Footer


#### 2. Sitemap

![Sitemap](uploads/2c86e23792ebb90afbbe11e4db5530e2/Sitemap.png)

<p class="description"> Figure 3: <i>Sitemap diagram</i></p>

#### 3. Wireflows

![wireflow](uploads/8cc271e282c7eb0befd7b9aee554d357/wireflow.jpg)
<p class="description"> Figure 4: <i>Main interaction wireflows</i></p>

The full wireflow can be viewed at the [InVision Project](https://projects.invisionapp.com/freehand/document/QF3CsF33D). It contains a list of the main interactions, without trivial use cases, with descriptions for each one.

### 4. Interfaces

|      User Interface links    |
:-------------------------|
|[UI01 Home](#ui01-home)|
|[UI02 About](#ui02-about)|
|[UI03 FAQ](#ui03-faq)|
|[UI04 Login](#ui04-login)|
|[UI05 Register](#ui05-register)|
|[UI06 Ask a question](#ui06-ask-a-question)|
|[UI07 Search results page](#ui07-search-results-page)|
|[UI08 Question page](#ui08-question-page)|
|[UI09 Tag page](#ui09-tag-page)|
|[UI10 Profile](#ui10-profile)|
|[UI11 Profile settings](#ui11-profile-settings)|
|[UI12 Tag moderation](#ui12-tag-moderation)|
|[UI13 User moderation](#ui13-user-moderation)|
|[UI14 404](#ui14-404)|

#### UI01 Home

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![home](uploads/720c064955866ceaad0ab736af7a727d/home.png) | ![home_responsive](uploads/ade3e2dedd9f06f5a5eaaab342581360/home_responsive.png)

Figure 5: [Home page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/). Contains the main content of the website.

#### UI02 About

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![about](uploads/51c510f45cc4d959986ecf0f31e1d109/about.png) | ![about_responsive](uploads/f1c097223671d7033c7a718e1f73ee78/about_responsive.png)

Figure 6: [About page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/about.php). Succinclty describes the website and the development team.

#### UI03 FAQ

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![faq](uploads/27ee6347e326a8d09b7cb82c1f69bd6b/faq.png) | ![faq_responsive](uploads/613d8111dc86a93675cf290b64cb6ef1/faq_responsive.png)

Figure 7: [FAQ](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/faq.php). Aims at answering the most common question posed by the user.

#### UI04 Login

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![login](uploads/2cb49ed2631b1127248e26cadffed7e2/login.png) | ![login_responsive](uploads/5359521ab6954d4ef38e53401d2581bb/login_responsive.png)

Figure 8: [Login](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/login.php). Allows the user to login in the website.

#### UI05 Register

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![register](uploads/18868f9de092e94c18ccd428e27387db/register.png) | ![register_responsive](uploads/4b518fdb82cbd7851efaf37accdc7c6b/register_responsive.png)

Figure 9: [Register](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/register.php). Allows the user to register in the website.

#### UI06 Ask a question

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![ask](uploads/1df1dbc6ddf29f434167ed3c69707977/ask.png) | ![ask_responsive](uploads/da5d005921bda6d75a5aa87c2594a256/ask_responsive.png)

Figure 10: [Ask a question page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/ask.php). User can formulate a question with title, description and can also associate it with existent tags.

#### UI07 Search results page

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![search](uploads/b61e989f57baf87cc23757c158e1c3ed/search.png) | ![search_responsive](uploads/539b7f6040e1225164e5be104dfc507d/search_responsive.png)

Figure 11: [Search results page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/search.php). User can see the results to his search and filter them by type (questions, answers, users).

#### UI08 Question page

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![question](uploads/24259b14b58124bc4c0b6ccd785a83ca/question.png) | ![question_responsive](uploads/4f45026b330e3d920cad156da8abd3b6/question_responsive.png)

Figure 12: [Question page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/question.php). Shows all content associated with a question.

#### UI09 Tag page

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![tag](uploads/c54d92eeb1c9bd40a2d14a2069c943b9/tag.png) | ![tag_responsive](uploads/5aa5255b97b518ec8aa2e38042abb3ca/tag_responsive.png)

Figure 13: [Tag page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/tag.php). Shows all content associated with a tag, as well as a brief description of what it stands for.

#### UI10 Profile

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![profile](uploads/94340242fe38d1538aa07acfc91f69c8/profile.png) | ![profile_responsive](uploads/a207ca8cff5f8ba3c8b697e4976f6089/profile_responsive.png)

Figure 14: [Profile page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/profile.php). Shows user information and all content associated with him.

#### UI11 Profile settings

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![profile-settings](uploads/d040904fd8ab37994323f51186ae963a/profile-settings.png) | ![profile-settings_responsive](uploads/8744a2a91bff77b79c70733f2278a40f/profile-settings_responsive.png)

Figure 15: [Profile settings page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/profile-settings.php). Allows user to edit his profile information.

#### UI12 Tag moderation

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![moderator_tags](uploads/d7b74630da4c2effd9fcbec50cd59159/moderator_tags.png) | ![moderator_tags_responsive](uploads/a8e2e68b7c7f331f9937569bb271b904/moderator_tags_responsive.png)

Figure 16: [Moderator page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/moderator.php). Page where moderators can manage the website's tags.

#### UI13 User moderation

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![moderator_users](uploads/e8b072be2923a9f503967b40bdb7083e/moderator_users.png) | ![moderator_users_responsive](uploads/3eebc674d6ec3adee0722acf9623c9f7/moderator_users_responsive.png)

Figure 17: [Moderator page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/moderator.php). Page where moderators can ban/unban users.

#### UI14 404

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![404](uploads/f01d989339c7bc21d201e4bb4d133821/404.png) | ![404_responsive](uploads/922c958758fe7d5887948e3f3d9af7ab/404_responsive.png)

Figure 18: [404 page](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/404.php). Page users are redirected to if the content they are looking for is not found.

#### UI15 Recover password

Desktop             |  Mobile
:-------------------------:|:-------------------------:
![recovery](uploads/2f8c89627c13b60874b11e78f43c3e08/recovery.png) | ![recovery_responsive](uploads/cc1db4af38abd04e81b44f35a7c9876b/recovery_responsive.png)

Figure 19: [Recover password](http://lbaw2132-piu.lbaw-prod.fe.up.pt/pages/recovery.php). Page where users can recover their passwords.

---

### Revision history

Changes made to the first submission:
1. Updated business rules 
2. Added recover password ui
3. Updated BR06
4. Changed 104 to 'Search for Questions' and added 105 - 'Search for Tags' and 106 - 'Search for Users'
5. Added US110 - Tag Page
6. Added US801 - Moderator Area
---

### GROUP2132, 15/03/2021

- Francisco Friande, up201508213@fe.up.pt
- Francisco Gonçalves, francisco.jpg@fe.up.pt
- João Romão, up201806779@fe.up.pt
- Miguel Pinto, up201706156@fe.up.pt (Editor)