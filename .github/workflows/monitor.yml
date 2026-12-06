name: Marukyu matcha stock monitor (v5, one job per product)
on:
  workflow_dispatch:
    inputs:
      dry_run:
        description: 'Dry run (log the notification instead of sending it to the GAS webhook)'
        type: boolean
        default: true
  schedule:
    # Every 30 minutes, at :07 and :37. Changed 2026-10-30 from '*/30'
    # (:00 and :30): GitHub documents that scheduled runs can be delayed or
    # dropped under high load, with the start of each hour the busiest time,
    # and recommends scheduling at a different minute. Observed on this repo
    # 2026-10-29/30: gaps of 3-7 hours between scheduled runs instead of 30
    # minutes. The new minutes are NOT guaranteed to fix that (scheduling is
    # best-effort). Each run is one independent job per product plus
    # one capture-taiwan job and one aggregate job.
    - cron: '7,37 * * * *'

# Added 2026-10-30: never let two runs overlap (e.g. a late scheduled run
# plus a manual run). Overlap could make two aggregate jobs read the same
# stock_state.json and race on the commit/push. cancel-in-progress is false
# so a run that is already working is never killed halfway; a newer run
# simply waits for it.
concurrency:
  group: marukyu-monitor
  cancel-in-progress: false

jobs:
  capture:
    # One job per product, confirmed necessary 2026-09-15: a single job
    # visiting more than one product page in the same browser session gets
    # Cloudflare-blocked after the first page, regardless of delay between
    # navigations. Separate jobs get separate runner VMs (and, confirmed,
    # separate outbound IPs), and each gets its own "first request" pass.
    strategy:
      fail-fast: false
      matrix:
        slug: [unkaku, choan, eiju, kinrin, chigi-no-shiro, isuzu, aoarashi, kiwami-choan, wako, tenju, yugen, wakatake, seiya-no-shiro]
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: |
          python -m pip install playwright beautifulsoup4 lxml
          python -m playwright install --with-deps chromium
          sudo apt-get update
          sudo apt-get install -y xvfb
      - name: Capture this product
        env:
          MARUKYU_STORAGE_STATE: ${{ secrets.MARUKYU_STORAGE_STATE }}
          PRODUCT_SLUG: ${{ matrix.slug }}
          PYTHONUNBUFFERED: '1'
        run: xvfb-run -a python capture_one.py
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: product-${{ matrix.slug }}
          path: diagnostic-output/${{ matrix.slug }}.json
          if-no-files-found: warn
          retention-days: 3

  capture-taiwan:
    # Separate single-page job for the real Taiwan-shipping signal (see
    # capture_taiwan.py). Deliberately kept OUT of the `capture` matrix
    # above: loading a second page in the same job/session gets
    # Cloudflare-blocked (same reason the matrix is one-job-per-product).
    # Requires "Tama Homare - 40g bag" to already be sitting in the
    # monitored account's cart (https://www.marukyu-koyamaen.co.jp/
    # english/shop/products/1127040c6) and the account's saved billing
    # address to stay a Taiwan address — checkout redirects away from an
    # empty cart, and the signal tracks whatever country the billing
    # address is.
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: |
          python -m pip install playwright beautifulsoup4 lxml
          python -m playwright install --with-deps chromium
          sudo apt-get update
          sudo apt-get install -y xvfb
      - name: Capture Taiwan shipping status from checkout
        env:
          MARUKYU_STORAGE_STATE: ${{ secrets.MARUKYU_STORAGE_STATE }}
          PYTHONUNBUFFERED: '1'
        run: xvfb-run -a python capture_taiwan.py
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: product-taiwan-shipping
          path: diagnostic-output/taiwan-shipping.json
          if-no-files-found: warn
          retention-days: 3

  aggregate:
    needs: [capture, capture-taiwan]
    if: always()
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Download all product results
        uses: actions/download-artifact@v4
        with:
          pattern: product-*
          path: product-results
          merge-multiple: true
      - name: Aggregate, diff against stock_state.json, notify if restocked
        env:
          GAS_WEBHOOK_URL: ${{ secrets.GAS_WEBHOOK_URL }}
          MONITOR_SECRET: ${{ secrets.MONITOR_SECRET }}
          DRY_RUN: ${{ github.event_name == 'workflow_dispatch' && github.event.inputs.dry_run || 'false' }}
          PYTHONUNBUFFERED: '1'
        run: python aggregate.py
      - name: Commit updated stock_state.json
        if: always()
        run: |
          if [ -n "$(git status --porcelain stock_state.json)" ]; then
            git config user.name "marukyu-stock-monitor"
            git config user.email "actions@users.noreply.github.com"
            git add stock_state.json
            git commit -m "Update stock_state.json [skip ci]"
            git push
          else
            echo "stock_state.json unchanged, nothing to commit."
          fi
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: aggregate-evidence
          path: diagnostic-output/
          if-no-files-found: ignore
          retention-days: 3
