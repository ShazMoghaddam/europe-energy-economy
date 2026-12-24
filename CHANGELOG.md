# Changelog

All notable changes to this project are listed here. Data refreshes that only bring in new figures are not listed;
see the pull requests labelled `data` for those.

## Unreleased

- New diagram in the README showing how the repo fits together, with a line of code behind every arrow. Bezel
  Diagram draws it from `bezel-diagram.yml`, redraws it in the same pull request when that file changes, and leaves
  a comment when it may be out of date
- bezel-charts is now pinned to exactly 1.12.0 instead of a minimum version. The checks redraw every chart
  and compare it byte for byte, so a new Bezel Charts release could fail them on unrelated pull requests.
  Future upgrades come as a Dependabot pull request, with the charts redrawn on that branch before merging
- Charts redrawn with Bezel Charts 1.12.0. The numbers are unchanged; only small drawing details differ
- The gas cuts chart's key now reads "Gas cut" and "15% goal", instead of the new library default of "Value" and
  "Target"
- New Redraw charts workflow: on Dependabot's pull requests it redraws the charts, commits them to the same
  pull request and runs the checks again. It stops without committing if anything other than the charts
  changes. It uses the shared workflow from Bezel Charts 1.12.1, so a fix there reaches every project
- Dependabot now gives bezel-charts a pull request of its own, checked monthly, and groups the other packages
  and the GitHub Actions
- The checks can be run by hand from the Actions tab
- Removed the fixed random seed from the chart scripts. Bezel Charts has drawn the same SVG every time since
  1.11.0, so it was no longer needed. The charts are unchanged
- Each chart now has a data snapshot next to it (`charts/<name>.spec.json`, from Bezel Charts 1.13.0): the
  exact data and options it was drawn from. If a future Bezel Charts release changes what a chart says, not
  just how it looks, the Redraw charts workflow stops and asks for a look instead of committing. Bezel Charts
  is now 1.13.0, which draws every chart exactly as before
- The Refresh data workflow now commits the chart data snapshots (`charts/*.spec.json`) along with the charts.
  Before, a data refresh left them out of date and the checks failed once it was merged

## v1.0.0 (2026-11-11)

Launch of Energy & the Economy, with the State of Europe's energy report and the January 2027 challenge.

- **The report.** Eleven findings and 25 charts on Europe's energy from 2010 to October 2026: what normal looked like,
  the end of Russian gas, the 2022 price shock, the 2026 war in the Gulf, household bills, gas savings, the switch to
  clean power, what governments did and the profits of the big oil companies. Every number is worked out from the data
  by `findings/build.py`, so it stays true when new figures arrive.
- **Every Bezel Charts type.** The charts use all 15 types in [bezel-charts](https://pypi.org/project/bezel-charts/) 1.10.1:
  sparkline, line, area, bars, combo, waterfall, histogram, box plot, scatter, calendar heatmap, rings, donut, gauge,
  progress and bullet.
- **The data.** `data/fetch.py` downloads household prices, gas imports and gas use from Eurostat, oil and gas prices from
  FRED, and the electricity mix from Our World in Data. Company profits, the timeline of events and a few other figures
  are entered by hand, each with a link to its source.
- **January 2027 challenge: Two shocks.** Was 2026 as big a shock as 2022? A brief, three levels and starter code.
- **Checks.** Tests for the data and the report, a link checker, and a workflow that rebuilds every chart on each pull
  request and fails if the committed charts don't match the code.
- **Automatic refresh.** A weekly workflow downloads new figures and, only if they changed, opens a pull request with
  redrawn charts and an updated report.
- MIT licence, contribution guide, submission template, security policy, Dependabot, banner and social preview.
