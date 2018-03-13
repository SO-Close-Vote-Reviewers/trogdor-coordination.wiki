These suggestions/discussion points for the new `pre-burp` process are a combination of original ideas and the outcomes of the two meetings so far. There are also some suggested changes for the current burnination process.

Feel free to make any corrections/additions.
<br><br>
### 1) Summary of Possible New Request Categories/Subcategories (might need new mod-only? tags for some/most/all)

1. Burnination
   1. <kbd>Curate-Burn</kbd>
      1. <1000? Qs for full/careful curating, requiring:
         1. Retagging
         1. Editing
         1. Migrating
         1. Culminates in mass deletion of remaining Qs (CM required?) and tag removal(/blacklisting)
   1. <kbd>Bulk-Burn</kbd>
      1. No Q limit? for bulk/mass tag removal/destruction
      1. Categorised using criteria based on (combination of):
         1. Vote count
         1. Views
         1. Other?
      1. Possibly merge with another tag if >90%? have both tags (mod required)
      1. Possibly after running a query to pick up minimal Qs to review
      1. Need to deal with spillage (untagged Qs, anything else?)
      1. Culminates in tag removal(/blacklisting) (CM required)
   1. <kbd>Mini-Burn</kbd>
      1. <50? Qs for mini-burn/one-user-burn
   1. <kbd>Micro-Burn</kbd>
      1. <5? Qs
      1. Any need to post a request? Or just do it
1. Cleanup-Only
   1. <kbd>Cleanup-Only</kbd>
      1. <?? Qs
      1. Only closing/migrating(/deleting) of Qs
      1. Tag not edited out (unless clearly inappropriate)
      1. Does not culminate in tag removal
      1. Can eventually lead to a burnination
1. Disambiguation
   1. <kbd>Disambiguation</kbd>
      1. <?? Qs
      1. Splitting a tag up into 2 (or more) tags if used for two completely different things
1. Rename
   1. <kbd>Rename</kbd>
      1. Not sure if this should be separate or under Disambiguation
1. Sweep
   1. <kbd>Sweep</kbd>
      1. Either too many Qs (will take too long)
      1. Or too ambiguous (too hard/will take too long)
      1. Or pointless (causes no harm)
1. Declined
   1. <kbd>status-declined</kbd>
      1. Fails to meet the 4 required burnination criteria
      1. Other?
<br><br>
### 2) Existing-Tag (<kbd>burnination-request</kbd>) `pre-burp` Process (reusing the request Q)

1. User posts a request using <kbd>burnination-request</kbd>
1. Other users/OP add answers suggesting a category and a reason (maybe with a standard banner/tag at the top)
1. Only one answer per category allowed
1. Other answers are permitted as per the current burnination process (e.g. disputing the satisfaction of the 4 required criteria, etc). This means the "stupid" requests get triaged and never make it to the proposal stage
1. Users vote on the question/answers
1. If the following criteria are **not** satisfied,
   1. Any of the 4 requirements
   1. ?
1. a mod does the following to "deny" the request:
   1. Adds the request to the "Master List" (see below)
   1. Adds <kbd>status-declined</kbd>
   1. Adds a canned declined-reason banner at the top
   1. Leaves the question open (allowing for the posting of a new answer to revisit the request)
1. If the following voting criteria **are** satisfied and a category is determined,
   1. ?
1. a mod does the following:
   1. Adds the request to the "Master List" (see below)
   1. Adds <kbd>status-proposed</kbd><sup><sup>new mod-only</sup></sup>
   1. Adds the appropriate category and/or subcategory mod-tags
1. The request then follows the existing burnination process (with any changes as required for the different subcategories)
1. If the proposal is declined
   1. The preceding "deny" process is followed
   1. The "Master List" is updated
1. If the proposal is completed
   1. The "Master List" is updated
1. Is there a need to reserve the acceptance of an answer for a special reason? How to enforce it if so?
1. An alternative to this process would be to spawn a new proposal Q
<br><br>
### 3) New-Tag (<kbd>tagfix-request</kbd>*) `pre-burp` Process (only spawning a new Q)

1. User posts a request using <kbd>tagfix-request</kbd>* (or whatever the new tag is)
1. The OP can post an answer suggesting which category should be used, or not if unsure 
1. Other users add answers suggesting categories and reasons (maybe with a standard canned banner/tag at the top)
1. Only one answer per category allowed
1. Other answers are permitted as per the current burnination process (e.g. disputing the satisfaction of the 4 required criteria, etc). This means the "stupid" requests get triaged and never make it to the proposal stage
1. Users vote on the question/answers
1. If the following criteria are **not** satisfied,
   1. Any of the 4 requirements
   1. ?
1. a mod does the following to "deny" the request:
   1. Adds the request to the "Master List" (see below)
   1. Adds <kbd>status-declined</kbd>
   1. Adds a canned declined-reason banner at the top
   1. Leaves the question open (allowing for the posting of a new answer to revisit the request)
1. If the following voting criteria **are** satisfied and a category is determined,
   1. ?
1. a mod does the following to "propose" the request:
   1. Adds the request to the "Master List"
   1. Adds <kbd>status-proposed</kbd><sup><sup>new mod-only</sup></sup>
   1. Spawns a new proposal Q, either as a copy or possibly a filled in template (may not be necessary for all subcategories)
   1. Adds the appropriate category and/or subcategory mod-tags to the proposal Q
   1. Adds a community wiki answer and/or a banner to the original request Q containing:
      1. A link to the "Master List"
      1. A link to the proposal Q
      1. A description of the appropriate process
      1. Other info?
1. The new proposal Q follows the existing burnination process (with any changes as required for the different subcategories)
1. If the proposal is declined
   1. The proposal Q is closed (can be reopened if the request is revisited)
   1. The preceding "deny" process is followed for the request Q
   1. The "Master List" is updated
1. If the proposal is completed
   1. The proposal Q is closed
   1. <kbd>status-completed</kbd> is added to the request Q
   1. The "Master List" is updated
1. Is there a need to reserve the acceptance of an answer for a special reason? How to enforce it if so?
1. An alternative to this process would be to reuse the request Q
<br><br>
### 4) `pre-burp` Process Template?

1. 4 criteria (fill out how the request satisfies them)
1. Number of Qs
1. Other info 
1. (Plus a template note explaining how to answer/vote)
<br><br>
### 5) Pros/Cons of the `pre-burp` Q Tag Alternatives

1. Reusing <kbd>burnination-request</kbd> (+ reusing `pre-burp` Q by adding a subcategory tag)
   1. Pros:
      1. Users familiar with existing tag
   1. Cons:
      1. Users may be confused as the tag is the same but the process is different
      1. Might be confusing as there will be a mix of `pre-burp` and burnination answers/comments
      1. Requires a full set of new mod-only category tags
1. Reusing <kbd>burnination-request</kbd> (+ spawning new Q)
   1. Pros:
      1. Users familiar with existing tag
   1. Cons:
      1. Users may be confused as the request jumps to another question.
      1. Possibly needs a new main tag for the spawned Q (<kbd>burnination-categorised</kbd>/<kbd>burnination-proposal</kbd>?)
      1. Requires a full set of new mod-only tags
1. New tag, <kbd>tagfix-request</kbd>* (+ reusing `pre-burp` Q by removing the new tag and adding a category tag)
   1. Pros:
      1. New process, new tag
   1. Cons:
      1. Users need to be taught new process
      1. Existing answers and comments probably won't make sense
1. New tag, <kbd>tagfix-request</kbd>* (+ spawning new Q with an appropriate tag)
   1. Pros:
      1. New process, new tag
      1. Spawned "Burnination" categorised requests can reuse the <kbd>burnination-request</kbd> tag and look exactly like the current requests
      1. `pre-burp` Q can be used for revisiting declined requests
   1. Cons:
      1. ?
<br><br>
### 6) * Suggestions for New Tag

1. <kbd>preburp-request</kbd>
1. <kbd>preburn-request</kbd>
1. <kbd>sanitation-request</kbd>
1. <kbd>janitor-request</kbd>
1. <kbd>incinerate-request</kbd>
1. <kbd>carpet-request</kbd> (sweeping it under the carpet)
1. <kbd>tagproblem-request</kbd>
1. <kbd>tagfix-request</kbd>
1. <kbd>fixtag-request</kbd>
1. <kbd>sanitation-request</kbd>
<br><br>
### 7) Miscellaneous `pre-burp` Process Questions/Ideas

1. Only spawn Qs if they need featuring?
1. What criteria to decide categorisation completed?
1. Do we need to <kbd>feature</kbd> the `pre-burp` Q? (No)
1. Post a new `pre-burp` Q to revisit declined requests?
1. New category/subcategory tag format? <kbd>category-</kbd>? <kbd>-request</kbd>?
1. If unsure what category a request should fall under:  
   1. Make a judgement call
   1. Do a "triage" on a sample (see below)
<br><br>
### 8) Existing Burnination Process Changes

1. <kbd>status-declined</kbd>
   1. Use to also close a request before reaching the featured stage.
   1. Should this happen automatically?
   1. What criteria should be used:
      1. Q<=0?
      1. How long after Q asked?
      1. What about recent activity?
      1. Sliding time scale?
   1. Alternatively, post an answer asking for post to be declined.
      1. Need to determine criteria for answer to be accepted/rejected.
      1. Will this affect searches for active requests?
1. <kbd>status-inprogress</kbd><sup><sup>new mod-only</sup></sup>
   1. Use for in-progress burninations instead of <kbd>status-planned</kbd>
1. <kbd>status-planned</kbd>
   1. Re-purpose for approved burninations

   So the request progress would proceed according to one of the following: 
   - Proposal -> <kbd>status-declined</kbd>
   - Proposal -> <kbd>status-planned</kbd> -> <kbd>featured</kbd> -> <kbd>status-declined</kbd>
   - Proposal -> <kbd>status-planned</kbd> -> <kbd>featured</kbd> -> <kbd>status-inprogress</kbd><sup><sup>new mod-only</sup></sup> -> <kbd>status-completed</kbd>

1. Reviewing a declined request
   1. Leave Q open and:
      1. Upvote Q
      1. Add an answer
      1. Add a comment
      1. Edit Q
      1. Flag the Q
      1. But who would see/action any of the above?
      1. Adding a comment to a "please decline" answer might work.
   1. Post a New Q, possibly with a new <kbd>burnination-revisit</kbd>/<kbd>tagfix-revisit</kbd>* tag
   1. Post a Master Question where renew requests are posted as answers or comments

1. Is there a need to reserve the acceptance of an answer for a special reason? How to enforce it if so?
<br><br>
### 9) Master List of Requests

1. https://meta.stackoverflow.com/questions/tagged/burninate-request+-status-completed+-status-declined
1. Prioritize (how - by a mod? by SOCVR? by Trogdor? by voting on comments on the Master List Q)
1. Current/future requests - is there a difference?
1. Format?
   1. Spreadsheet (Google Sheets)
   1. GitHub Gist
   1. Meta post
1. Separate lists or same list for different categories?
<br><br>
### 10) Possible pre-categorisation/processing/sieving/triaging of questions?

Useful for cleanups, curate-burns

1. Format?
   1. Spreadsheet (Google Sheets)
   1. GitHub Gist
   1. Chat Rooms? (with a bot auto moving replied to posts to appropriate rooms)
   1. Custom Web App
1. Process
   1. Each Q processed by precisely 1 (2? more?) users
   1. When triaging, user flags as ok, to be closed/edited/retagged, tag-inappropraite, unsure
   1. When burnination is in-progress allow "booking out" a selection of Qs (to avoid multiple users processing same ones)
   1. When booked out Qs are actioned, flag as
      1. In CVQ
      1. Kept (editted/retagged, etc)
      1. To be Migrated
1. Features/Benefits
   1. Allows efficient loading up of the review queue, without overloading
   1. Can triage multiple requests in preparation for burninations, ie cue them up
   1. With a custom or Google Sheets or Chat Room solution, could auto track cvs
   1. Allows more efficient use of cvs:
      1. If you don't have enough cvs left to cover all the Qs, it is best NOT to vote on Qs @4cvs:
         1. If there is a excess of reviewers - makes no difference 
         1. If there are not quite enough reviewers - allows the next reviewer with enough cvs to cover to use them all
         1. If there are precisely *no* other reviewers available for the next 4 days:
            1. Only in this worst case scenario is it better to nail the Qs @4cvs
            1. However, for this case (and whenever the queue is stalling) the better solution would be to bring it to the attention of SOCVR
   1. Allows loading up the queue with the same close-reason Qs for easier reviewing
1. Problems
   1. Possible vandalism - might need to grant access on an individual basis
<br><br>
### 11) Pipelining Requests

Curate-burn +
1. "Triaging"
1. All other subcategories except Cleanup-Only
1. Cleanup-Only needs special care not to flood the CVQ
<br><br>
### 12) Miscellaneous Miscellaneous

1. Blacklisting tags
   1. Reserve closing of a `pre_burp` Q for blacklisted tags only? 
1. "DO NOT USE" on tags
   1. How to deal with it being ignored?
1. Leveraging robo-reviewers
1. SEDE query to return priority candidates
   1. http://data.stackexchange.com/meta.stackoverflow/query/493425/burninate-priority-list
   1. Max 100-200 Qs?
   1. Bad (low vote count) Qs?
<br><br>
### 13) Wish List - never happening (or maybe in 6 to 8 years)

1. Make CVQ votes not count against daily cv total.
1. Make CVQ votes on current burnination tag not count against daily cv total.
1. Make cvs on current burnination tag not count against daily cv total!
1. Double the number of CVQ reviews allowed on current burnination tag
<br><br><br>
![](https://i.stack.imgur.com/Zm85C.png)
<sub><sub>Image courtesy of Shog9</sub></sub>
