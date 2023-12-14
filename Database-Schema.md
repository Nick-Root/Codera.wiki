![tablesetup](https://github.com/Nick-Root/Codera/assets/135935639/7e9f09f4-f7eb-42cc-ab32-2e7cf7539f8d)

``` js 

Table Users {
  id Integer Pk
  firstname String
  lastname String
  username String
  email String
  hashedPassword String
}

Table Questions {
  id Integer Pk
  ownerId Integer 
  question String
  topicId Integer
  createdAt TimeStamp
  updatedAt TimeStamp
}


Table SavedQuestions {
  id Integer Pk
  questionId Integer
  userId Integer
  saved Boolean
}

Table Comments {
  id Integer Pk
  userId Integer
  questionId Integer
  comment String
  createdAt TimeStamp
  updatedAt TimeStamp
}

Table Topics {
  id Integer Pk
  topic String
  questionId Integer
}

Ref: Questions.topicId <> Topics.id
Ref: Questions.ownerId > Users.id

Ref: Topics.questionId > Questions.id

Ref: SavedQuestions.userId > Users.id
Ref: SavedQuestions.questionId > Questions.id

Ref: Comments.userId > Users.id
Ref: Comments.questionId > Questions.id


```


