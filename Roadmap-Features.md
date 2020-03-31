On this page, we discuss ideas for features that we want to implement. Please create an issue+branch and reference it here if you are working on something.

### User Management
- [x] Create a User/Password login system
- [ ] Create User access tiers (admins, labelers)
- [ ] Restrict access to labeling by labelers via assignment

### Task Management
- [x] Add paging or filtering to task stats (current loads *all* labeled items on one page, which can be slow or problematic for embedded content like YouTube videos)
- [ ] Set up a rudimentary dashboard for admins to:
    * [ ] Create / delete / archive tasks
    * [ ] Assign labelers to tasks
    * [x] Check task status
    * [ ] Get basic task statistics (optional): 
        + number of objects labeled
        + intercoder reliability
        + labeler feedback (optional, but could be neat so labelers can submit quick comments for feedback on the task/interface)
        + Time spent labeler x tasks


### Label Object Display
- [ ] Support the "back" button, so coders can go back and change a label
    + Is the task-stats page that lets users modify their labels sufficient for this?
- [ ] Specific to Twitter: More appealing display of tweets that are not available via the oEmbed API
- [ ] Create nice default html templates for labeling targets from common Platforms (Twitter, Reddit, Facebook, Youtube,...)

### Data Access
- [ ] Avoid current necessity of direct commandline access to the database (risk of data loss, people w/o sql/commandline knowledge will have a harder time)
- [ ] Data backup
- [x] Data export
    + Currently supports JSON exporting

### Documentation
- [ ] document features for the lab (users)
- [ ] improve development documentation