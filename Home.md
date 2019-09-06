# FSP Project, Kevin Moch

## **Materia** (Medium Clone)

- [MVP List](https://github.com/kedholmmoch/FSP/wiki/MVP-List)
- [Schema](https://github.com/kedholmmoch/FSP/wiki/Schema)


## Sample State

{   
&nbsp; entities: {   
&nbsp;&nbsp; stories: {   
&nbsp;&nbsp;&nbsp; 1: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 1,   
&nbsp;&nbsp;&nbsp;&nbsp; title: "Title 1",   
&nbsp;&nbsp;&nbsp;&nbsp; summary: "Optional summary",   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Text of the story",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; storyResponseIds: [2, 3],   
&nbsp;&nbsp;&nbsp;&nbsp; storyClapIds: [4]   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 2: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 2,   
&nbsp;&nbsp;&nbsp;&nbsp; title: "Title 2",   
&nbsp;&nbsp;&nbsp;&nbsp; summary: null,   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Text of the second story",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; storyResponseIds: [],   
&nbsp;&nbsp;&nbsp;&nbsp; storyClapIds: [1, 2, 3]   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 3: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 3,   
&nbsp;&nbsp;&nbsp;&nbsp; title: "Title Number 3",   
&nbsp;&nbsp;&nbsp;&nbsp; summary: "Optional summary here, too",   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Text of the story",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; storyResponseIds: [1],   
&nbsp;&nbsp;&nbsp;&nbsp; storyClapIds: [5]   
&nbsp;&nbsp;&nbsp; }   
&nbsp;&nbsp; },   
&nbsp;&nbsp; users: {   
&nbsp;&nbsp;&nbsp; 11: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; username: "blue_macaw",    
&nbsp;&nbsp;&nbsp;&nbsp; profile_name: "Davide Martuzzi",   
&nbsp;&nbsp;&nbsp;&nbsp; profile_blurb: "Biologist and Science Writer",   
&nbsp;&nbsp;&nbsp;&nbsp; twitter_url: null,   
&nbsp;&nbsp;&nbsp;&nbsp; authoredStoryIds: [1, 3],   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 25: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 25,   
&nbsp;&nbsp;&nbsp;&nbsp; username: "blue_toucan",   
&nbsp;&nbsp;&nbsp;&nbsp; profile_name: "Tiziana Martucci",   
&nbsp;&nbsp;&nbsp;&nbsp; profile_blurb: "Mother. Musician. Magazine enthusiast.",   
&nbsp;&nbsp;&nbsp;&nbsp; twitter_url: null,   
&nbsp;&nbsp;&nbsp;&nbsp; authoredStoryIds: [2],   
&nbsp;&nbsp;&nbsp; }   
&nbsp;&nbsp; },   
&nbsp;&nbsp; responses: {   
&nbsp;&nbsp;&nbsp; 1: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 1,   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Response 1",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; storyId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; parentResponseId: null,   
&nbsp;&nbsp;&nbsp;&nbsp; responseClapIds: [1]   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 2: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 2,   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Response 2",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; storyId: 1,   
&nbsp;&nbsp;&nbsp;&nbsp; parentResponseId: null,   
&nbsp;&nbsp;&nbsp;&nbsp; responseClapIds: [3]   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 3: {   
&nbsp;&nbsp;&nbsp;&nbsp; id: 3,   
&nbsp;&nbsp;&nbsp;&nbsp; body: "Response 3",   
&nbsp;&nbsp;&nbsp;&nbsp; authorId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; storyId: 1,   
&nbsp;&nbsp;&nbsp;&nbsp; parentResponseId: 1,   
&nbsp;&nbsp;&nbsp;&nbsp; responseClapIds: [2]   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp; },   
&nbsp;&nbsp; follows: {   
&nbsp;&nbsp;&nbsp; 10: {   
&nbsp;&nbsp;&nbsp;&nbsp; followerId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; followedId: 8,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 11: {   
&nbsp;&nbsp;&nbsp;&nbsp; followerId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; followedId: 11,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp; },   
&nbsp;&nbsp; storyClaps: {   
&nbsp;&nbsp;&nbsp; 1: {   
&nbsp;&nbsp;&nbsp;&nbsp; clapperId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; storyId: 2,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 2: {   
&nbsp;&nbsp;&nbsp;&nbsp; clapperId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; storyId: 1,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp; },   
&nbsp;&nbsp; responseClaps: {   
&nbsp;&nbsp;&nbsp; 1: {   
&nbsp;&nbsp;&nbsp;&nbsp; clapperId: 8,   
&nbsp;&nbsp;&nbsp;&nbsp; responseId: 3,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp;&nbsp; 2: {   
&nbsp;&nbsp;&nbsp;&nbsp; clapperId: 11,   
&nbsp;&nbsp;&nbsp;&nbsp; responseId: 1,   
&nbsp;&nbsp;&nbsp; },   
&nbsp;&nbsp; },   
&nbsp; },   
&nbsp; ui: {   
&nbsp;&nbsp; loading: true/false   
&nbsp; },   
&nbsp; errors: {    
&nbsp;&nbsp; login: ["Incorrect username/password combination"],   
&nbsp;&nbsp; storyForm: ["Story title cannot be blank"],     
&nbsp; },   
&nbsp; session: { currentUserId: 25 }   
}   