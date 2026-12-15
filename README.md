I build TypeScript backends and keep them running in production. Most of my code is written with coding agents, so a large part of my engineering goes into the checks that decide when a change is actually done.

### Projects

- [imaseoul.com](https://imaseoul.com) shows visitors what is happening in Seoul today: road closures, weather warnings, crowds, performances and airport queues, each with its source and timestamp. Available in Korean, English and Japanese. Runs on Render, Turso and Cloudflare Workers.
- [meilleur-art.studio](https://meilleur-art.studio) is the site for Meilleur Ensemble, a classical music performance company. During its LP concerts, a live board on the site collects audience stories and song requests.

### Writing (in Korean)

- [에이전트가 만든 변경은 언제 끝난 것인가](writing/when-is-an-agent-change-done.md)
- [출처와 시각을 붙이는 서울 안내, imaseoul](writing/imaseoul.md)

### Open source

Pull requests merged into [gajae-code](https://github.com/Yeachan-Heo/gajae-code), a terminal coding agent:

- [Recover a session index left locked by an older broker during an upgrade](https://github.com/Yeachan-Heo/gajae-code/pull/7142)
- [Keep a run going when mid-run compaction has nothing to summarize](https://github.com/Yeachan-Heo/gajae-code/pull/6814)
- [Drop an image the API rejects instead of letting it fail every later request](https://github.com/Yeachan-Heo/gajae-code/pull/6811)
- [Read retired-session tombstones once per listing instead of once per session](https://github.com/Yeachan-Heo/gajae-code/pull/6758)
- [Add ordered credential preferences with per-account usage caps](https://github.com/Yeachan-Heo/gajae-code/pull/6749) (follow-up to [#6733](https://github.com/Yeachan-Heo/gajae-code/pull/6733))
