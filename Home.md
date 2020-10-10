```
POST /api/auth/signup
{
  username: string
  password: string
}
```

```
POST /api/auth/login
{
  username: string
  password: string
}
```

```
POST /api/auth/isLoggedIn
```

```
GET /api/diary/diaries

response
[
  {
    id: number
    weather: string | null
    content: string | null
    emotion: 'angry' | 'sad' | 'tired' | 'flustered' | 'happy' | 'love' | 'joy' | null
    image: string | null
    movies: [
      {
        title: string
        year: string
        poster: string
      }
    ]
  }, 
  ...
]
```

```
GET /api/diary

response
{
  id: number
  weather: string | null
  content: string | null
  emotion: 'angry' | 'sad' | 'tired' | 'flustered' | 'happy' | 'love' | 'joy' | null
  image: string | null
  movies: [
    {
      title: string
      year: string
      poster: string
    }
  ]
}
```

```
PATCH /api/diary/:diaryId
{
  weather?: string 
  content?: string
  emotion?: 'angry' | 'sad' | 'tired' | 'flustered' | 'happy' | 'love' | 'joy'
  movies?: [
    {
      title: string
      year: string
      poster: string
    }
  ]
}
```

```
POST /api/diary
{
  diaryId: number
  image: file
}

headers: {
  'Content-Type': 'multipart/form-data'
}
```

```
GET /api/rakuten/getWeather
```

```
GET /api/rakuten/getEmotion?query={content}
```

```
GET /api/rakuten/getMovies?title={title}
```