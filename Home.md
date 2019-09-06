# FSP Project, Kevin Moch

## **Materia** (Medium Clone)

- [MVP List](https://github.com/kedholmmoch/FSP/wiki/MVP-List)
- [Schema](https://github.com/kedholmmoch/FSP/wiki/Schema)


## Sample State

{   
&nbsp; entities: {   
&nbsp;&nbsp; stories: {   
      1: {   
        id: 1,   
        title: "Title 1",   
        summary: "Optional summary",   
        body: "Text of the story",   
        authorId: 11,   
        storyResponseIds: [2, 3],   
        storyClapIds: [4]   
      },   
      2: {   
        id: 2,   
        title: "Title 2",   
        summary: null,   
        body: "Text of the second story",   
        authorId: 8,   
        storyResponseIds: [],   
        storyClapIds: [1, 2, 3]   
      },   
      3: {   
        id: 3,   
        title: "Title Number 3",   
        summary: "Optional summary here, too",   
        body: "Text of the story",   
        authorId: 11,   
        storyResponseIds: [1],   
        storyClapIds: [5]   
      }   
    },   
    users: {   
      11: {   
        id: 11,   
        username: "blue_macaw",    
        profile_name: "Davide Martuzzi",   
        profile_blurb: "Biologist and Science Writer",   
        twitter_url: null,   
        authoredStoryIds: [1, 3],   
      },   
      25: {   
        id: 25,   
        username: "blue_toucan",   
        profile_name: "Tiziana Martucci",   
        profile_blurb: "Mother. Musician. Magazine enthusiast.",   
        twitter_url: null,   
        authoredStoryIds: [2],   
      }   
    },   
    responses: {   
      1: {   
        id: 1,   
        body: "Response 1",   
        authorId: 11,   
        storyId: 11,   
        parentResponseId: null,   
        responseClapIds: [1]   
      },   
      2: {   
        id: 2,   
        body: "Response 2",   
        authorId: 8,   
        storyId: 1,   
        parentResponseId: null,   
        responseClapIds: [3]   
      },   
      3: {   
        id: 3,   
        body: "Response 3",   
        authorId: 8,   
        storyId: 1,   
        parentResponseId: 1,   
        responseClapIds: [2]   
      },   
    },   
    follows: {   
      10: {   
        followerId: 11,   
        followedId: 8,   
      },   
      11: {   
        followerId: 8,   
        followedId: 11,   
      },   
    },   
    storyClaps: {   
      1: {   
        clapperId: 11,   
        storyId: 2,   
      },   
      2: {   
        clapperId: 8,   
        storyId: 1,   
      },   
    },   
    responseClaps: {   
      1: {   
        clapperId: 8,   
        responseId: 3,   
      },   
      2: {   
        clapperId: 11,   
        responseId: 1,   
      },   
    },   
  },   
  ui: {   
    loading: true/false   
  },   
  errors: {    
    login: ["Incorrect username/password combination"],   
    storyForm: ["Story title cannot be blank"],     
  },   
  session: { currentUserId: 25 }   
}   