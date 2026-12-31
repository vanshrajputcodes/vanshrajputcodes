name: Generate Contribution Animation

on:
  schedule:
    - cron: "0 */12 * * *"

  workflow_dispatch:

  push:
    branches:
      - main
    paths:
      - ".github/workflows/snake.yml"

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Generate premium contribution animation
        uses: Platane/snk/svg-only@v3

        with:
          github_user_name: ${{ github.repository_owner }}

          outputs: |
            dist/github-contribution-grid-snake.svg?color_snake=#6366F1&color_dots=#E2E8F0,#BAE6FD,#7DD3FC,#818CF8,#6366F1
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark&color_snake=#22D3EE&color_dots=#161B22,#172554,#3730A3,#6366F1,#A78BFA

      - name: Publish animation
        uses: crazy-max/ghaction-github-pages@v4

        with:
          target_branch: output
          build_dir: dist
          keep_history: true

        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
