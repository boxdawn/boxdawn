<div align="center">
  <img src="https://avatars.githubusercontent.com/u/317308737?s=200&v=4" width="96" alt="Boxdawn" />
  <h1>Boxdawn</h1>
  <p><strong>Source of the earlier Boxdawn trace analyzer.</strong></p>
  <p>
    <a href="https://github.com/boxdawn/guard">Boxdawn guard</a> ·
    <a href="https://github.com/boxdawn">All repositories</a>
  </p>
</div>

---

## About this repository

This repository holds the source of the trace analyzer up to `0.5.24` (2026-10-27), released on PyPI through `0.5.23`.

## Boxdawn guard

What we work on now is [Boxdawn guard](https://github.com/boxdawn/guard): it checks each shell command an AI coding agent is about to run, and denies or asks about the risky ones with the reason. In Claude Code it can also bring back project files a command deleted.

```
claude plugin marketplace add boxdawn/guard
claude plugin install boxdawn-guard@boxdawn
```

## License

MIT, for the contents of this repository. Built by **[Boxdawn](https://github.com/boxdawn)**.
