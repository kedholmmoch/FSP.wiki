## Frontend Routes

The Components are organized as follows:

+ <code>Root</code>    
    + <code>App</code>    
        + <code>Header</code>  
            + `User Menu Drop-down Component` (logged-in only)  
        + (Main Components)    
        + _There isn't a single repeated footer over different pages_    

The following routes, defined in <code>App</code>, will render components after <code>Header</code>:  

+ <code>/#/</code> : `Home/Feed Component`
    + <code> Featured Essays Index</code>
    + <code> Popular Essays Sidebar </code>
    + <code> Suggested Essays Index</code> (Endless Feed)
    + `Half-page Footer Component`
    + `Login/Signup Modal` => `Signup/Login Form Container`
        + <code>SessionForm</code>

+ `/#/users/userId/essays` : `User Essays Index Page Component`
    + `User Drafted Essays Container`
    + `User Published Essays Container`, both for:
         + `User Essays Index`, `User Essays Index Item`
+ <code>/essays/new</code> : `New Essay Form Container`
    + `Essay CRUD Dropdown Menu`
    + <code>Essay Form</code>
+ <code>/essays/essayId/edit</code> : `Edit Essay Form Container`
    + <code>Essay Form</code>
    + `Essay CRUD Dropdown Menu`

+ <code>/essays/essayId</code> : `Essay Show Page Component`
    + `Essay Display Component` (includes title, picture, text)
    + <code>Essay Reply Container</code>
        + <code>NewReplyForm</code>
        + <code>ReplyIndex</code>
    + <code>Essay Show Page Footer</code>

+ <code>/users/userId</code> : `User Profile Component`
    + <code>Profile Headbar</code>
    + <code>EssayIndex</code>
        + <code>EssayIndexItem</code>


(Medium has a <code>/essay/essayId/replies/replyId</code> route where sub-replies are nested, but I will plan to have replies and sub-replies display on the essay itself, upon click.)


# BONUS:

+ <code> Followed Authors EssayIndex</code> (at '../#/')
+ <code>/topics/topicId</code>
    + <code>TopicDisplay</code>
+ <code>/bookmarks</code>
    + <code>UserBookmarkIndex</code>
+ <code>/publications/pubId</code>
    + <code>PublicationDisplay</code>
