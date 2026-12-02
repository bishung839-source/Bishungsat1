name: BishungSat daily update

on:
  schedule:
    - cron: "0 5 * * *"   # every day, 05:00 UTC
  workflow_dispatch:       # lets you run it by hand from the Actions tab

permissions:
  contents: write

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install earthengine-api
      - name: Pull new alerts from Earth Engine
        run: python scripts/run.py
        env:
          EE_KEY: ${{ secrets.EE_KEY }}
          EE_PROJECT: ${{ secrets.EE_PROJECT }}
      - name: Save results
        run: |
          git config user.name "bishungsat-bot"
          git config user.email "bishungsat-bot@users.noreply.github.com"
          git add docs/data/alerts.json
          git diff --cached --quiet || (git commit -m "Update alerts" && git push)
