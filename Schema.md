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
<td align="left"><s><code>email</code></s></td>
<td align="center"><s>string</s></td>
<td align="left"><s>not null, indexed, unique</s></td>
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
<td align="left"><code>image_url</code></td>
<td align="center">string</td>
<td align="left"></td>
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
* <s>index on <code>email</code>, unique: true</s>
* index on <code>session_token</code>, unique: true
* index on <code>profile_name</code>
* <code>has_many:</code> essays, replies, following readers, followed authors, liked stories, liked responses, story plaudits, response plaudits, etc. (more for bonus)



### <code>essays</code> table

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
<td align="left"><code>body</code></td>
<td align="center">text</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>summary</code></td>
<td align="center">string</td>
<td align="left"></td>
</tr>
<tr>
<td align="left"><code>user_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>published</code></td>
<td align="center">boolean</td>
<td align="left">not null, default: false</td>
</tr>
<tr>
<td align="left"><code>featured</code></td>
<td align="center">boolean</td>
<td align="left">not null, default: false</td>
</tr>
<tr>
<td align="left"><code>image_url</code></td>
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

* <code>user_id</code> references <code>users</code>
* index on <code>user_id</code>, also a foreign key
* index on <code>title</code>
* private method to prevent un-published essays from being featured essays
* <code>belongs_to:</code> author(user)
* <code>has_many:</code> replies, plaudits, etc. (more for bonus)



### <code>replies</code> table (responses/comments)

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
<td align="center">text</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>author_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>essay_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>parent_reply_id</code></td>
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
* <code>essay_id</code> references <code>essays</code>
* index on <code>author_id</code>
* index on <code>essay_id</code>
* index on <code>parent_reply_id</code>
* has an optional <code>belongs_to: :parent_reply association for nested replies (improve by nesting on one page)
* <code>belongs_to:</code> author(user), essay
* <code>has_many:</code> plaudits (bonus: bookmark(ing)s, etc.)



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
* <code>essay_id</code> references <code>essays</code>
* index on <code>[:follower_id, :followed_id], unique: true</code>
* must prevent users from following selves, thru private method



### <code>essay_plaudits</code> table (likes on stories)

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
<td align="left"><code>liker_id</code></td>
<td align="center">integer</td>
<td align="left">not null, indexed, foreign key</td>
</tr>
<tr>
<td align="left"><code>essay_id</code></td>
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

* <code>liker_id</code> references <code>users</code>
* <code>essay_id</code> references <code>essays</code>
* index on <code>[:liker_id, :essay_id], unique: true</code>
* must prevent users from liking own essays, via private method



### <code>reply_plaudits</code> table (likes on responses/comments)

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
<td align="left"><code>liker_id</code></td>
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

* <code>liker_id</code> references <code>users</code>
* <code>reply_id</code> references <code>replies</code>
* index on <code>[:liker_id, :reply_id], unique: true</code>
* must prevent users from giving plaudits to own replies, via private method


**Potential Bonus Tables:**
* Bookmark(ing)s
* Topics / Tags + Taggings
* Publications
* Editors