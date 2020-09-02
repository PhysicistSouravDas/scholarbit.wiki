<p align="center">
<img src="https://static.vecteezy.com/system/resources/previews/000/151/265/non_2x/cartoon-map-vector.png" alt="Roadmap Illustration" width="500">
</p>

Below is a list of features/goals which are either completed or will be completed. Any other user can also request for a "feature-request". Start an issue on GitHub with "feature-request" tag and explain the feature you want to seek.

### Profile
- [x] **User Profiles**
- [x] **User Profiles at a custom URL (containing their username)**
- [ ] **Ability to follow other users**
- [ ] **Ability to sort articles by users** - Articles by a user can be in user's profile can be sorted according to (Oldest/Newest/Views/Upvotes).
- [ ] **Unique profile views**

### Login and Signup
- [x] **Ability to Login via either *username* or *email***.
- [x] **Unique case-insensitive usernames and emails** - A user with username "`MyUserName`" can Login with "`myuSeRnAMe`" (or any other possibility) and no other user can take that username in different casings. Same for email.
- [x] **@gmail.com vs @googlemail.com** - A user registered with "`name@gmail.com`" can Login using "`name@googlemail.com`" (or vice-versa). And if a user is already registered using "`name@gmail.com`" then no other account can be created using "`name@googlemail.com`" (or vice-versa), preventing duplicate users in the database.
- [x] **Ability to Change Password (if Logged in)**
- [x] **Ability to Reset Password via registered email (if Current Password Forgotten)**
- [ ] **Verification of Email during registering (Sign Up)**

### Articles
- [x] **Show the time of posting Article**
- [x] **Ability to Edit/Delete Article**
- [ ] **Ability to see Edit History of Article**
- [x] **Ability to write Markdown on Articles (as on GitHub)** - Markdown enables nice formatting of texts (bold/italic/including images from URL/including links)
- [x] **Code Blocks in the article**
- [x] **Escaping of harmful HTML Tags** - If few HTML Tags are not escaped (converted to non-HTML stuff in the background, but the user sees regular HTML Tags), then there are some vulnerability Issues.
- [x] **Ability to detect URLs automatically and show them as anchor tags** - If a user types/copy-paste a URL then automatically blue link will be shown which can be clicked and visited by anyone.
- [ ] **Ability to Like/Dislike Article**
- [ ] **Ability to see list of users who liked an Article**
- [ ] **Ability to see unique views of Article**

### Comments
- [x] **Ability to comment on Articles**
- [ ] **Show the time of comments**
- [ ] **Ability to reply to a comment** - Like YouTube, anyone can reply to a specific comment (The username of the user will be included automatically at the start of the comment, so anyone will know whose comment was replied to).
- [ ] **Some Markdown in comment**

### General
- [ ] **Showing Local Time as per the visitor from different Time-Zones** - If an user from India visits the website, then all times will be in IST. If a user from Britain visits the website, then all times will be in GMT, and so on for all time-zones ([See the list of all time-zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List "Visit the article on Wikipedia")).
- [ ] **Different topics/tags** - In each article, a tag will be included by the user. Each topic will have a dedicated page, where all the articles will be listed.
- [ ] **Ability to Follow Topics**
- [ ] **Ability to sort Articles in topic page**

### Feed
- [ ] **Custom Feed for different users** - Different users will have a different feed of articles depending on the users they follow, the topics they follow etc.