<p align="center">
  <a href="https://github.com/raskell-io/awesomeify">
    <img src=".github/assets/banner.png" alt="Awesomeify, a list generator: Turn GitHub searches into awesome lists." width="100%">
  </a>
</p>

<p align="center">
  <em>Index GitHub repositories and generate static awesome-list sites.</em>
</p>

Awesomeify reads repositories from GitHub search queries and from existing awesome lists, stores them
in SQLite with an activity score, and generates a static, searchable site (with Pagefind) where the lists
are grouped by language and topic.

## Usage

```bash
awesomeify index --query "stars:>100 language:rust"   # index from a GitHub search
awesomeify index --seed seeds/awesome-lists.toml      # or from existing awesome lists
awesomeify generate --output ./dist --active-only     # write the static site
awesomeify serve --port 3000                          # preview it locally
awesomeify stats                                      # what is in the database
```

With [mise](https://mise.jdx.dev/), `mise run full` indexes, generates and builds the search index in one go.

## License

MIT
