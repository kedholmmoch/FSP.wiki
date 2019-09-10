## Sample State

{   
&nbsp; entities: {   
&nbsp;&nbsp; essays: {   
&nbsp;&nbsp;&nbsp; 1: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 1,   
&nbsp;&nbsp;&nbsp;&nbsp; title: "Title 1",   
&nbsp;&nbsp;&nbsp;&nbsp; summary: "Optional summary",   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Text of the story",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; essayReplyIds: [2, 3],   
&nbsp;&nbsp;&nbsp;&nbsp; essayPlauditIds: [4]   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 2: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 2,   
&nbsp;&nbsp;&nbsp;&nbsp; title: "Title 2",   
&nbsp;&nbsp;&nbsp;&nbsp; summary: null,   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Text of the second story",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; essayReplyIds: [],   
&nbsp;&nbsp;&nbsp;&nbsp; essayPlauditIds: [1, 2, 3]   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 3: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 3,   
&nbsp;&nbsp;&nbsp;&nbsp; title: "Title Number 3",   
&nbsp;&nbsp;&nbsp;&nbsp; summary: "Optional summary here, too",   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Text of the story",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; essayReplyIds: [1],   
&nbsp;&nbsp;&nbsp;&nbsp; essayPlauditIds: [5]   
&nbsp;&nbsp;&nbsp; }   
&nbsp;&nbsp; },   
&nbsp;&nbsp; users: {   
&nbsp;&nbsp;&nbsp; 11: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; username: "blue_macaw",    
&nbsp;&nbsp;&nbsp;&nbsp; profile_name: "Davide Martuzzi",   
&nbsp;&nbsp;&nbsp;&nbsp; profile_blurb: "Biologist and Science Writer",   
&nbsp;&nbsp;&nbsp;&nbsp; twitter_url: null,   
&nbsp;&nbsp;&nbsp;&nbsp; authoredEssayIds: [1, 3],   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 25: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 25,   
&nbsp;&nbsp;&nbsp;&nbsp; username: "blue_toucan",   
&nbsp;&nbsp;&nbsp;&nbsp; profile_name: "Tiziana Martucci",   
&nbsp;&nbsp;&nbsp;&nbsp; profile_blurb: "Mother. Musician. Magazine enthusiast.",   
&nbsp;&nbsp;&nbsp;&nbsp; twitter_url: null,   
&nbsp;&nbsp;&nbsp;&nbsp; authoredEssayIds: [2],   
&nbsp;&nbsp;&nbsp; }   
&nbsp;&nbsp; },   
&nbsp;&nbsp; replies: {   
&nbsp;&nbsp;&nbsp; 1: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 1,   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Response 1",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; essayId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; parentReplyId: null,   
&nbsp;&nbsp;&nbsp;&nbsp; replyPlauditIds: [1]   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 2: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 2,   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Response 2",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; essayId: 1,   
&nbsp;&nbsp;&nbsp;&nbsp; parentReplyId: null,   
&nbsp;&nbsp;&nbsp;&nbsp; replyPlauditIds: [3]   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 3: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 3,   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Response 3",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; essayId: 1,   
&nbsp;&nbsp;&nbsp;&nbsp; parentReplyId: 1,   
&nbsp;&nbsp;&nbsp;&nbsp; replyPlauditIds: [2]   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp; },   
&nbsp;&nbsp; follows: {   
&nbsp;&nbsp;&nbsp; 10: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 10,     
&nbsp;&nbsp;&nbsp;&nbsp; followerId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; followedId: 8,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 11: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 11,     
&nbsp;&nbsp;&nbsp;&nbsp; followerId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; followedId: 11,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp; },   
&nbsp;&nbsp; essayClaps: {   
&nbsp;&nbsp;&nbsp; 1: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 1,     
&nbsp;&nbsp;&nbsp;&nbsp; likerId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; essayId: 2,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 2: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 2,     
&nbsp;&nbsp;&nbsp;&nbsp; likerId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; essayId: 1,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp; },   
&nbsp;&nbsp; replyPlaudits: {   
&nbsp;&nbsp;&nbsp; 1: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 1,     
&nbsp;&nbsp;&nbsp;&nbsp; likerId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; replyId: 3,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 2: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 2,     
&nbsp;&nbsp;&nbsp;&nbsp; likerId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; replyId: 1,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp; },   
&nbsp; },   
&nbsp; ui: {   
&nbsp;&nbsp; loading: true/false,   
&nbsp;&nbsp; modal: null,     
&nbsp;&nbsp; filters: {     
     
&nbsp;&nbsp; }      
&nbsp; },   
&nbsp; errors: {    
&nbsp;&nbsp; login: ["Incorrect username/password combination"],   
&nbsp;&nbsp; essayForm: ["Story title cannot be blank"],     
&nbsp; },   
&nbsp; session: { currentUserId: 25 }   
}    