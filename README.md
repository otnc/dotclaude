# ~/.claude

Claude Code のユーザー設定 (`~/.claude`) を管理するリポジトリ。追跡するのは自分で書いた設定だけで、ログイン情報、会話ログ、履歴、キャッシュは `.gitignore` で除外している。

## 追跡しているもの

- `CLAUDE.md`: すべてのプロジェクトで読み込まれるグローバル指示。正は英語版
- `.for-user/`: `CLAUDE.md` の和訳と、ほかのマシンに skill を入れるときの引継書
- `settings.json`: 権限、モデル、プラグイン、hook などのユーザー設定
- `hooks/japanese-guard.py`: 応答が英語主体なら日本語で書き直させる Stop hook。[minorun365/claude-code-japanese-guard](https://github.com/minorun365/claude-code-japanese-guard) の `4434ef4` をベースに、差し戻し時に会話で指定された口調を保つよう改変している。Windows の Python は標準入出力が cp932 になり日本語が化けるので、`settings.json` では `python3 -X utf8` で起動する
- `scripts/`: このリポジトリを保守するためのスクリプト

## ほかのマシンで使う

Linux のマシンでは、Claude Code を初めて起動する前に `git clone <repo> ~/.claude` で clone する。WSL では clone せず、`~/.claude/CLAUDE.md` に `@/mnt/c/Users/<user>/.claude/CLAUDE.md` の1行だけを書いて Windows 版を読み込む。skill の入れ方は `.for-user/handover-contabo-skills.md` にある。

## グローバル skill

skill は skills CLI (vercel-labs/skills) で `~/.agents/skills` に入れ、このリポジトリには含めない。次のブロックは、Windows の `~/.agents/.skill-lock.json` の最新の内容をそのまま写したもの。skill を追加、削除、更新したら、`node scripts/update-readme-skill-lock.mjs` を実行してこのブロックを書き換える。

このスクリプトは skills CLI と同じ順に lock ファイルを探す。環境変数 `XDG_STATE_HOME` があれば `$XDG_STATE_HOME/skills/.skill-lock.json`、なければ `~/.agents/.skill-lock.json` を読み、`:::skills-lock.json` の行と `:::` の行のあいだを書き換える。別の lock ファイルを使うときは `--lock <path>` を付ける。`--check` を付けると書き換えずに比べるだけで、古ければ終了コード 1 を返す。

:::skills-lock.json
```json
{
  "dismissed": {
    "findSkillsPrompt": true
  },
  "lastSelectedAgents": [
    "amp",
    "cline",
    "codex",
    "cursor",
    "droid",
    "fx",
    "gemini-cli",
    "github-copilot",
    "kilo",
    "kimi-code-cli",
    "opencode",
    "pi",
    "warp",
    "zed",
    "claude-code"
  ],
  "skills": {
    "afk": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:49.545Z",
      "skillFolderHash": "7d20ff2cfbb3d3cbdf53ca907a6f1c5d42270319",
      "skillPath": "skills/afk/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.177Z"
    },
    "agents-sdk": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-09-27T05:07:30.534Z",
      "skillFolderHash": "da899c547bbc081a3cb86795173df128ca8242ec",
      "skillPath": "skills/agents-sdk/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:14.692Z"
    },
    "ajimi-review": {
      "installedAt": "2026-11-15T16:47:14.679Z",
      "skillFolderHash": "b626fabba1318841f2f8f0c7f53458f7a3f4f7e1",
      "skillPath": "skills/ajimi-review/SKILL.md",
      "source": "otnc/skills_ajimi-review",
      "sourceType": "github",
      "sourceUrl": "https://github.com/otnc/skills_ajimi-review.git",
      "updatedAt": "2026-11-15T16:47:14.679Z"
    },
    "basin": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-11-23T13:17:23.506Z",
      "skillFolderHash": "fedb15678e38dfc69ffd3aad3e6412d38e252f77",
      "skillPath": "skills/basin/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.406Z"
    },
    "better-accessibility": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:49.597Z",
      "skillFolderHash": "5a29a4a675bd4ba81b71f25fb8f53d4f4ada364a",
      "skillPath": "skills/better-accessibility/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.268Z"
    },
    "better-colors": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:49.633Z",
      "skillFolderHash": "4c234411a7630f92adc7c76b0e5a7f0139ead02c",
      "skillPath": "skills/better-colors/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.352Z"
    },
    "better-interface": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:49.697Z",
      "skillFolderHash": "847d9718632d31b68ee6c3cbe7ff65e9e6fd214a",
      "skillPath": "skills/better-interface/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.411Z"
    },
    "better-layout": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:49.793Z",
      "skillFolderHash": "314f8df3cd9449d8fd883cfb8416d379e52ca957",
      "skillPath": "skills/better-layout/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.478Z"
    },
    "better-motion": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:49.883Z",
      "skillFolderHash": "5aeaba244f7e0aa75714c89cb26669dfffe76198",
      "skillPath": "skills/better-motion/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.653Z"
    },
    "better-typography": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:49.934Z",
      "skillFolderHash": "f71acf8f765e80d22975050d3641e562e53ce955",
      "skillPath": "skills/better-typography/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.747Z"
    },
    "better-ui": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:49.989Z",
      "skillFolderHash": "63e8d5f561db4dd8b021a3f01ed3a5c709749a87",
      "skillPath": "skills/better-ui/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.825Z"
    },
    "better-writing": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:50.116Z",
      "skillFolderHash": "295208afabf133d3033b3367c825f575bdebfc42",
      "skillPath": "skills/better-writing/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.882Z"
    },
    "break": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:50.183Z",
      "skillFolderHash": "fbff652214f0016c85bc279d2c37343c13bd07f5",
      "skillPath": "skills/break/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.934Z"
    },
    "build-design": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:50.235Z",
      "skillFolderHash": "a2aac4090d264bb2d25b8d9cb9a27fa1b143e779",
      "skillPath": "skills/build-design/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:16.975Z"
    },
    "cf-cli": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-11-23T13:17:23.545Z",
      "skillFolderHash": "0d6118b868e68067f6f4000426cb77e379f6aa7e",
      "skillPath": "skills/cf-cli/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.437Z"
    },
    "cloudflare": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-09-27T05:07:30.558Z",
      "skillFolderHash": "da230a3aaaa8e60d0c263495fe5a7179bb806377",
      "skillPath": "skills/cloudflare/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.123Z"
    },
    "cloudflare-app-bootstrap": {
      "commit": "5108325ecceabc899c761e07aa617b09c02445ee",
      "installedAt": "2026-11-23T13:17:23.625Z",
      "skillFolderHash": "d4aa8e9b65f11fb57fc553530be846bc283c018c",
      "skillPath": "skills/cloudflare-app-bootstrap/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-11-23T13:17:23.625Z"
    },
    "cloudflare-email-service": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-09-27T05:07:30.579Z",
      "skillFolderHash": "cd2b6e8f792a9fe7abd9f058c2adf2519a572ed2",
      "skillPath": "skills/cloudflare-email-service/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.177Z"
    },
    "cloudflare-one": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-09-27T05:07:30.603Z",
      "skillFolderHash": "6acbb509c7c616967907b7acfdf2170b94224062",
      "skillPath": "skills/cloudflare-one/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.210Z"
    },
    "cloudflare-one-migrations": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-09-27T05:07:30.633Z",
      "skillFolderHash": "a8e088a2655d2296b260cb5cd6a37a7202dd1c20",
      "skillPath": "skills/cloudflare-one-migrations/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.234Z"
    },
    "durable-objects": {
      "commit": "5108325ecceabc899c761e07aa617b09c02445ee",
      "installedAt": "2026-09-27T05:07:30.646Z",
      "skillFolderHash": "d6a4d7ccb05288d44da0cfc27ce13976bdf44df9",
      "skillPath": "skills/durable-objects/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-11-23T13:17:23.787Z"
    },
    "explain-interface": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:50.302Z",
      "skillFolderHash": "d5d1ad73bac1be096e8b04d001e7d44722bc6624",
      "skillPath": "skills/explain-interface/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:17.048Z"
    },
    "find-skills": {
      "commit": "cf40f6eb937e8ec9212250622e95d59b276f6802",
      "installedAt": "2026-09-27T05:06:19.622Z",
      "skillFolderHash": "6cb366873ddff7901347c9518a34e9c0a828eaa0",
      "skillPath": "skills/find-skills/SKILL.md",
      "source": "vercel-labs/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/vercel-labs/skills.git",
      "updatedAt": "2026-12-27T13:06:14.553Z"
    },
    "fix-unnatural-line-breaks": {
      "installedAt": "2026-09-27T05:09:41.939Z",
      "skillFolderHash": "4fc911c070b481b8088345b694c689b1e645e11b",
      "skillPath": "skills/fix-unnatural-line-breaks/SKILL.md",
      "source": "otnc/skills_fix-unnatural-line-breaks",
      "sourceType": "github",
      "sourceUrl": "https://github.com/otnc/skills_fix-unnatural-line-breaks.git",
      "updatedAt": "2026-09-27T05:09:41.939Z"
    },
    "frameworks-on-cloudflare": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-11-23T13:17:23.819Z",
      "skillFolderHash": "d11a34b62a3dcd7b3a9e3ad595f3076b15e729fc",
      "skillPath": "skills/frameworks-on-cloudflare/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.482Z"
    },
    "gateway-workers": {
      "commit": "5108325ecceabc899c761e07aa617b09c02445ee",
      "installedAt": "2026-11-23T13:17:23.859Z",
      "skillFolderHash": "6681de825f02298be8650c632bbe0ebe88648868",
      "skillPath": "skills/gateway-workers/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-11-23T13:17:23.859Z"
    },
    "hush": {
      "installedAt": "2026-10-01T04:40:46.126Z",
      "skillFolderHash": "a69f15a7d7b27bf23bf617f09ec941180d7ac709",
      "skillPath": "skills/hush/SKILL.md",
      "source": "ro80t/hush",
      "sourceType": "github",
      "sourceUrl": "https://github.com/ro80t/hush.git",
      "updatedAt": "2026-10-01T04:40:46.126Z"
    },
    "hush-fix": {
      "installedAt": "2026-10-01T04:40:46.171Z",
      "skillFolderHash": "30e9bf70e58716be8ba731c14f08ea6e2cdd8e2d",
      "skillPath": "skills/hush-fix/SKILL.md",
      "source": "ro80t/hush",
      "sourceType": "github",
      "sourceUrl": "https://github.com/ro80t/hush.git",
      "updatedAt": "2026-10-01T04:40:46.171Z"
    },
    "hush-review": {
      "installedAt": "2026-10-01T04:40:46.199Z",
      "skillFolderHash": "3fc79d507d8e7ea69aea1fb2a4545b6aae94d021",
      "skillPath": "skills/hush-review/SKILL.md",
      "source": "ro80t/hush",
      "sourceType": "github",
      "sourceUrl": "https://github.com/ro80t/hush.git",
      "updatedAt": "2026-10-01T04:40:46.199Z"
    },
    "i-have-adhd": {
      "commit": "658a9d0ff51e087300d864d8fa3569426337f997",
      "installedAt": "2026-10-08T14:38:59.323Z",
      "skillFolderHash": "e7eccf21fb5f410ad08e5ae2c04838b21530f0ba",
      "skillPath": "skills/i-have-adhd/SKILL.md",
      "source": "ayghri/i-have-adhd",
      "sourceType": "github",
      "sourceUrl": "https://github.com/ayghri/i-have-adhd.git",
      "updatedAt": "2026-12-27T13:06:15.692Z"
    },
    "interface-review": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:50.380Z",
      "skillFolderHash": "eaac3ae3efc6b7ab7f07e20be80b5ea79d4a5528",
      "skillPath": "skills/interface-review/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:17.101Z"
    },
    "japanese-style": {
      "installedAt": "2026-11-15T16:47:01.964Z",
      "skillFolderHash": "1946d5316f5a98a9e4a01868161697b0624462a8",
      "skillPath": "skills/japanese-style/SKILL.md",
      "source": "otnc/skills_japanese-style",
      "sourceType": "github",
      "sourceUrl": "https://github.com/otnc/skills_japanese-style.git",
      "updatedAt": "2026-11-25T16:26:08.403Z"
    },
    "k2": {
      "commit": "5108325ecceabc899c761e07aa617b09c02445ee",
      "installedAt": "2026-11-23T13:17:23.895Z",
      "skillFolderHash": "2b53e7f1213b9c722b6919db291ffe6e209262a3",
      "skillPath": "skills/k2/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-11-23T13:17:23.895Z"
    },
    "maketest": {
      "installedAt": "2026-11-16T01:10:19.181Z",
      "skillFolderHash": "843b47faa24b4fe0509bb2028928c5a0d6f9d303",
      "skillPath": "skills/maketest/SKILL.md",
      "source": "otnc/skills_maketest",
      "sourceType": "github",
      "sourceUrl": "https://github.com/otnc/skills_maketest.git",
      "updatedAt": "2026-11-16T01:10:19.181Z"
    },
    "natural-japanese": {
      "installedAt": "2026-09-27T05:09:46.309Z",
      "skillFolderHash": "241c4686386f82ceeb049ab72aec93f5106446fb",
      "skillPath": "skills/natural-japanese/SKILL.md",
      "source": "coji/natural-japanese",
      "sourceType": "github",
      "sourceUrl": "https://github.com/coji/natural-japanese.git",
      "updatedAt": "2026-11-08T01:14:45.829Z"
    },
    "nextjs-on-cloudflare": {
      "commit": "5108325ecceabc899c761e07aa617b09c02445ee",
      "installedAt": "2026-11-23T13:17:23.938Z",
      "skillFolderHash": "0b869493e493e9abf87ebaeffb6408293bbea8ae",
      "skillPath": "skills/nextjs-on-cloudflare/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-11-23T13:17:23.938Z"
    },
    "report-skills": {
      "installedAt": "2026-09-27T05:09:50.793Z",
      "skillFolderHash": "703b2e970d13fe30f9b21be8b229aa78f6e2ef69",
      "skillPath": "skills/report-skills/SKILL.md",
      "source": "mizuamedesu/ReportSkills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/mizuamedesu/ReportSkills.git",
      "updatedAt": "2026-09-27T05:09:50.793Z"
    },
    "sandbox-migrate-to-next": {
      "commit": "5108325ecceabc899c761e07aa617b09c02445ee",
      "installedAt": "2026-09-27T05:07:30.682Z",
      "skillFolderHash": "8e7817b0fb40dbfadcfabd5580d2fafd72cddf74",
      "skillPath": "skills/sandbox-migrate-to-next/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-11-23T13:17:23.972Z"
    },
    "sandbox-next": {
      "commit": "5108325ecceabc899c761e07aa617b09c02445ee",
      "installedAt": "2026-09-27T05:07:30.720Z",
      "skillFolderHash": "9ec0d4a11e188ca3f296d8b7e2944ac5b1bb153f",
      "skillPath": "skills/sandbox-next/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-11-23T13:17:24.009Z"
    },
    "sandbox-stable": {
      "commit": "5108325ecceabc899c761e07aa617b09c02445ee",
      "installedAt": "2026-09-27T05:07:30.750Z",
      "skillFolderHash": "e29af782c357094dcdd063792b7ed7ae354620a6",
      "skillPath": "skills/sandbox-stable/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-11-23T13:17:24.047Z"
    },
    "state-machine": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:50.448Z",
      "skillFolderHash": "85e3195a44586de4190f58b50ac229f1dedf6018",
      "skillPath": "skills/state-machine/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:17.152Z"
    },
    "stop-ai-slop-jp": {
      "installedAt": "2026-09-27T05:09:55.222Z",
      "skillFolderHash": "e09d32796f253a62693885757cea484c275d06f2",
      "skillPath": "SKILL.md",
      "source": "iKora128/stop-ai-slop-jp",
      "sourceType": "github",
      "sourceUrl": "https://github.com/iKora128/stop-ai-slop-jp.git",
      "updatedAt": "2026-09-27T05:09:55.222Z"
    },
    "token-saver": {
      "installedAt": "2026-09-27T05:08:06.604Z",
      "skillFolderHash": "3fd1845e68086cec3a5440696f5abce165621a18",
      "skillPath": "skills/token-saver/SKILL.md",
      "source": "otnc/skills_ai-agent-saving-tech",
      "sourceType": "github",
      "sourceUrl": "https://github.com/otnc/skills_ai-agent-saving-tech.git",
      "updatedAt": "2026-09-27T05:08:06.604Z"
    },
    "token-saver-claude-code": {
      "installedAt": "2026-09-27T05:08:06.629Z",
      "skillFolderHash": "8f58d5e9d914c9e5ed34181d15fa49a277d2f10f",
      "skillPath": "skills/token-saver-claude-code/SKILL.md",
      "source": "otnc/skills_ai-agent-saving-tech",
      "sourceType": "github",
      "sourceUrl": "https://github.com/otnc/skills_ai-agent-saving-tech.git",
      "updatedAt": "2026-09-27T05:08:06.629Z"
    },
    "turnstile-spin": {
      "commit": "5108325ecceabc899c761e07aa617b09c02445ee",
      "installedAt": "2026-09-27T05:07:30.791Z",
      "skillFolderHash": "9f5565017c4cecc4067c0dd60567655e87a30ca6",
      "skillPath": "skills/turnstile-spin/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-11-23T13:17:24.094Z"
    },
    "typescript-design": {
      "installedAt": "2026-09-27T05:10:00.732Z",
      "skillFolderHash": "58a79e1ad64514c3591b248b57c5b00930975c1b",
      "skillPath": "skills/typescript-design/SKILL.md",
      "source": "fa0311/typescript-design-skill",
      "sourceType": "github",
      "sourceUrl": "https://github.com/fa0311/typescript-design-skill.git",
      "updatedAt": "2026-09-27T05:10:00.732Z"
    },
    "upskill": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:50.522Z",
      "skillFolderHash": "8ed674f310bce71e8e8c0a6884e246a741120e38",
      "skillPath": "skills/upskill/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:17.206Z"
    },
    "use-modern-go": {
      "installedAt": "2026-11-08T01:15:02.336Z",
      "skillFolderHash": "fa7815e20c8ce17aa4adcec063a084c3b58feef8",
      "skillPath": "plugin/skills/use-modern-go/SKILL.md",
      "source": "JetBrains/go-modern-guidelines",
      "sourceType": "github",
      "sourceUrl": "https://github.com/JetBrains/go-modern-guidelines.git",
      "updatedAt": "2026-11-08T01:15:02.336Z"
    },
    "variant": {
      "commit": "0c1a63218beb7600046ab5e8b5bd6b6518468a36",
      "installedAt": "2026-11-25T15:15:50.602Z",
      "skillFolderHash": "414adfcacae80f513972d859b16c4b62e7497a9f",
      "skillPath": "skills/variant/SKILL.md",
      "source": "jakubkrehel/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/jakubkrehel/skills.git",
      "updatedAt": "2026-12-27T13:06:17.279Z"
    },
    "web-perf": {
      "commit": "5108325ecceabc899c761e07aa617b09c02445ee",
      "installedAt": "2026-09-27T05:07:30.828Z",
      "skillFolderHash": "f50f5e7f34021937059dbda12e8f990006ab0fd1",
      "skillPath": "skills/web-perf/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-11-23T13:17:24.131Z"
    },
    "workers-best-practices": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-09-27T05:07:30.860Z",
      "skillFolderHash": "072d5652eb54872cb12be665e03b372ac8ff4fcc",
      "skillPath": "skills/workers-best-practices/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.276Z"
    },
    "workers-development": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-11-23T13:17:24.202Z",
      "skillFolderHash": "1020003cfb974d8eddcb5efcd1a1f05d1cb1fc5b",
      "skillPath": "skills/workers-development/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.517Z"
    },
    "workers-profiling": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-11-23T13:17:24.236Z",
      "skillFolderHash": "576eaacf0e63db0a7b652beeeef57c13980af68a",
      "skillPath": "skills/workers-profiling/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.555Z"
    },
    "wrangler": {
      "commit": "632f781b4a1f889050af7dbf70e83375135ba1ad",
      "installedAt": "2026-09-27T05:07:30.888Z",
      "skillFolderHash": "a54a927ec27636754195222ccb60e762eb5c768a",
      "skillPath": "skills/wrangler/SKILL.md",
      "source": "cloudflare/skills",
      "sourceType": "github",
      "sourceUrl": "https://github.com/cloudflare/skills.git",
      "updatedAt": "2026-12-27T13:06:15.305Z"
    },
    "yomiyasu": {
      "commit": "c39bffbcac7461f8d93c4f7c0c379d691ad947bc",
      "installedAt": "2026-10-24T15:29:11.745Z",
      "skillFolderHash": "f59cc8e382e7c836387b92287b874d94eb779c9f",
      "skillPath": "skills/yomiyasu/SKILL.md",
      "source": "nanaism/yomiyasu",
      "sourceType": "github",
      "sourceUrl": "https://github.com/nanaism/yomiyasu.git",
      "updatedAt": "2026-12-27T13:06:15.901Z"
    }
  },
  "version": 3
}
```
:::