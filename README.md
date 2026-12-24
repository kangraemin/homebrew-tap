# Homebrew Tap for Claude Inspector

Installs [Claude Inspector](https://github.com/kangraemin/claude-inspector), a Mac app that visualises how Claude Code builds its prompts, with one Homebrew command.

> **한국어 요약:** Claude Code의 프롬프트 구성을 보여 주는 맥 앱 Claude Inspector를 Homebrew로 설치하는 저장소예요.

## Install

```bash
brew tap kangraemin/tap
brew install --cask claude-inspector
```

Homebrew picks the right download for Apple silicon or Intel and checks it against the SHA-256 value in [the cask file](Casks/claude-inspector.rb). The cask currently installs version 1.2.1.

## Update

```bash
brew upgrade --cask claude-inspector
```

## Uninstall

```bash
brew uninstall --cask claude-inspector
brew uninstall --zap --cask claude-inspector   # instead, to also remove settings and cache
```

Questions about the app itself belong in the [Claude Inspector repository](https://github.com/kangraemin/claude-inspector).
