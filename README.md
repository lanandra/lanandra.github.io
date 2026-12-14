# Community contributions

Source of https://lanandra.github.io, built with Jekyll and the Minimal Mistakes theme.

## Add a contribution

Create `_posts/YYYY-MM-DD-short-name.md`:

    ---
    title: "Title of the contribution"
    date: YYYY-MM-DD
    link: https://link-to-the-original
    categories: [Blog]
    tags: [Lambda, S3]
    ---
    One or two optional lines: event, role, audience.

- `categories`: one of Blog, Talk, Video, Code, Event, Mentoring
- `tags`: topics, such as services or tools
- Slides: put the PDF in `assets/slides/` and use `link: /assets/slides/file-name.pdf`
- Entries dated in the future stay hidden until a build after that date.

## Preview locally

    export PATH="$(brew --prefix ruby@3.3)/bin:$PATH"
    bundle install
    bundle exec jekyll serve

Then open http://localhost:4000.
