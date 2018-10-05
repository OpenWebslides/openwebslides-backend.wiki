# Phase one

- Require `message` attribute on the topic content update endpoint: `PATCH /topics/:id/content`
- Implement Commit API: `GET /topics/:id/commits`

# Phase two

- Add required `previousCommitHash` attribute on  topic content update endpoint: `PATCH /topics/:id/content`
- Implement Commit API: `POST /commits` for partial updates

# Phase three

- Move frontend to partial updates
- Deprecate `PATCH /topics/:id/content`