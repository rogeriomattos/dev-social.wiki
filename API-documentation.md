**Sessions**
- Auth
```
  POST base_url/sessions/auth

  body: {
    email: string;
    password: stirng;
  }

```

**Users**

- Create user
```
  POST base_url/users

  body: {
    name: string;
    email: string;
    password: stirng;
  }
```

- Get user
```
  GET base_url/users/:id
```
**Publications**

- Create publication
```
  POST base_url/publications

  Header {
    Authorization: token
  }
  body: {
    description: stirng;
  }
```

**Likes**

- Create like
```
  POST base_url/publications/:publication_id/likes

  Header {
    Authorization: token
  }
```

**Comments**

- Create Comment
```
  POST base_url/publications/:publication_id/comments

  Header {
    Authorization: token
  }
  body: {
    comment: stirng;
  }
```
