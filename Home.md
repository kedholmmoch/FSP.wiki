# FSP Project

## **Medium**

## MVPs

* Stories
* Commenting on stories
* Follows and feed
* Likes
* Bonus: Topics/categories
* Bonus: Bookmarks
* Bonus: Tags
* Bonus: Publications and Editors


## Database Schema

### <code>users</code> table

<table>
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>username</code></td>
<td align="center">string</td>
<td align="left">not null, indexed, unique</td>
</tr>
<tr>
<td align="left"><code>email</code></td>
<td align="center">string</td>
<td align="left">not null, indexed, unique</td>
</tr>
<tr>
<td align="left"><code>password_digest</code></td>
<td align="center">string</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>session_token</code></td>
<td align="center">string</td>
<td align="left">not null, indexed, unique</td>
</tr>
<tr>
<td align="left"><code>profile_name</code></td>
<td align="center">string</td>
<td align="left">not null, indexed</td>
</tr>
<tr>
<td align="left"><code>profile_blurb</code></td>
<td align="center">string</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>twitter_url</code></td>
<td align="center">string</td>
<td align="left"></td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
</tbody>
</table>

* index on <code>username</code>, unique: true
* index on <code>email</code>, unique: true
* index on <code>session_token</code>, unique: true
* index on <code>profile_name</code>
* <code>has_many:</code> stories, responses, following readers, followed authors, clapped stories, clapped responses, story claps, response claps, etc. (more for bonus)


### <code>stories</code> table

<table>
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>title</code></td>
<td align="center">string</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>summary</code></td>
<td align="center">string</td>
<td align="left"></td>
</tr>
<tr>
<td align="left"><code>author_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
</tbody>
</table>

* <code>author_id</code> references <code>users</code>
* index on <code>author_id</code>
* index on <code>title</code> (?)
* <code>belongs_to:</code> author(user)
* <code>has_many:</code> comments, claps, etc. (more for bonus)


### <code>responses</code> table (comments)

<table>
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>body</code></td>
<td align="center">string</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>author_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>story_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>parent_response_id</code></td>
<td align="center">integer</td>
<td align="left">optional: true, foreign key</td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
</tbody>
</table>

* <code>author_id</code> references <code>users</code>
* <code>story_id</code> references <code>stories</code>
* index on <code>author_id</code>
* index on <code>story_id</code>
* index on <code>parent_response_id</code>
* has an optional <code>belongs_to: :parent_response association for nested comments (improve by nesting on one page)
* <code>belongs_to:</code> author(user), story
* <code>has_many:</code> claps (bonus: bookmark(ing)s, etc.)


### <code>follow(ing)s</code> table (users following users)

<table>
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>follower_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>followed_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
</tbody>
</table>

* <code>follower_id</code> and <code>followed_id</code) both reference <code>users</code> (reflexive association)
* <code>story_id</code> references <code>stories</code>
* index on <code>[:follower_id, :followed_id], unique: true</code>
* must prevent users from following selves, thru private method


### <code>story_claps</code> table (likes on stories)

<table>
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>clapper_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>story_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
</tbody>
</table>

* <code>clapper_id</code> references <code>users</code>
* <code>story_id</code> references <code>stories</code>
* index on <code>[:clapper_id, :story_id], unique: true</code>
* must prevent users from liking own stories, via private method


### <code>response_claps</code> table (likes on comments)

<table>
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>clapper_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>response_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
</tbody>
</table>

* <code>clapper_id</code> references <code>users</code>
* <code>response_id</code> references <code>responses</code>
* index on <code>[:clapper_id, :response_id], unique: true</code>
* must prevent users from liking own comments, via private method


**Potential Bonus Tables:**
* Bookmark(ing)s
* Tags + Taggings
* Topics
* Publications


## Sample State

{   
  entities: {   
    stories: {   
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