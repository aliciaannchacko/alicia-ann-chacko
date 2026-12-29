# Alicia Ann Chacko

Research notes and documentation.

- `index.html` is the design. It rarely changes.
- `content.json` holds every word: the about page, the FAQ and all posts.

To add a post, add one entry to `posts` in `content.json`:

```json
{
  "section": "blog",
  "slug": "short-name-with-dashes",
  "title": "Title of the post",
  "date": "2027-01-12",
  "body": "Text in Markdown."
}
```

Design inspired by [Rahul Venugopal's site](https://rahulvenugopal.github.io/haveyoumetrahul/).
