## Frontend Routes

The Components are organized as follows:

+ <code>Root</code>    
    + <code>App</code>    
        + <code>Header</code>    
        + (Main Components)    
        + _There isn't a single repeated footer over different pages_    

The following routes, defined in <code>App</code>, will render components after <code>Header</code>:  
+ <code>/</code> OR <code>/feed</code> (not sure what difference should be..)
    + <code>(Featured) EssayIndex</code>
    + <code>(Suggested) EssayIndex</code>
    + <code>(Network/Followed) EssayIndex</code>
    + <code>PopularEssaysSidebar</code>
+ <code>/login</code>
    + <code>SessionForm</code>
+ <code>/signup</code>
    + <code>SessionForm</code>
+ <code>/users/userId</code>
    + <code>ProfileComponent</code>
    + <code>EssayIndex</code>
        + <code>EssayIndexItem</code>
+ <code>/essays/newEssay</code>
    + <code>EssayForm</code>
+ <code>/essays/editEssay</code>
    + <code>EssayForm</code>
+ <code>/essays/essayId</code>
    + <code>EssaySubHeader</code>
    + <code>EssayImage</code>
    + <code>EssayBody</code>
    + <code>EssayReplyContainer</code>
    + <code>EssayFooter</code>
+ <code>/essays/essayId/replies</code>
    + <code>ReplySubHeader</code>
    + <code>NewReplyForm</code>
    + <code>ReplyIndex</code>

(Medium has a <code>/essay/essayId/replies/replyId</code> route where sub-replies are nested, but I think it would be optimal to have these display on the main reply page -- or all on the essay itself.)

# BONUS:

+ <code>/topics/topicId</code>
    + <code>TopicDisplay</code>
+ <code>/bookmarks</code>
    + <code>UserBookmarkIndex</code>
+ <code>/publications/pubId</code>
    + <code>PublicationDisplay</code>
