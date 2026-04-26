# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
bundle install          # Install gem dependencies
rake db:migrate         # Run pending migrations
rails server            # Start development server (localhost:3000)
rake test               # Run all tests
rake test TEST=test/models/post_test.rb  # Run a single test file
rake routes             # Show all routes
```

## Architecture

Rails 4.0.2 blog app following the standard Getting Started guide. Application module is `Blog::Application`.

**Data model:** `Post` has many `Comment`s (dependent destroy). Posts require a title (min 5 chars). Comments belong to a post.

**Routing:** Root goes to `WelcomeController#index`. Posts are a top-level resource; comments are nested under posts (`/posts/:post_id/comments`).

**Authentication:** `PostsController` uses HTTP Basic Auth (`dhh` / `secret`) on all actions except `index` and `show`. `CommentsController` uses the same credentials only for `destroy`.

**Database:** SQLite3 for all environments (development, test, production). Schema has `posts` (title, text) and `comments` (commenter, body, post_id).

**Testing:** Rails default MiniTest. Test files are in `test/controllers/`, `test/models/`, and `test/integration/`. No RSpec or additional testing gems.

**No linting configured** — no RuboCop or other static analysis tools are set up.
