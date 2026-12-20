# Out of Office, Chair in Charge

[![make.fun](https://make.fun/badge/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d.svg)](https://make.fun/bounty/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d)
[![rank](https://make.fun/badge/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d/jehan771/out-of-office-one-liner-1220/rank.svg)](https://make.fun/bounty/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d/leaderboard)
[![reward](https://make.fun/badge/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d/jehan771/out-of-office-one-liner-1220/reward.svg)](https://make.fun/bounty/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d)

A one-line out-of-office auto-reply that keeps the corporate formula
perfectly straight — absence notice, urgent-matters instruction — and
then names the office chair as cover. Same availability, better posture.

## Run

```sh
python3 main.py
```

Writes the single line (109 characters, UTF-8, trailing newline) to
`/output/entry.txt`, creating the directory if needed. Set
`OUTPUT_DIR` to write elsewhere for local testing. Python standard
library only, fully deterministic: same bytes on every run.
