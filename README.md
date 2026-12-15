# Headroom Family Budget – support and privacy

Static pages served with GitHub Pages:

- Privacy policy: https://mika-84.github.io/headroom/privacy/
- Support: https://mika-84.github.io/headroom/support/
- Free Budget Starter (Instagram freebie, ManyChat "BUDGET"): https://mika-84.github.io/headroom/starter/
- Kostenloses Haushaltsbuch (German freebie, ManyChat "HAUSHALT"): https://mika-84.github.io/headroom/haushaltsbuch/

These URLs are used in the app (`AppLinks` in HouseholdCashFlow) and in App Store Connect. Keep the paths stable.

`starter/Headroom-Budget-Starter.xlsx` (US) and `haushaltsbuch/Headroom-Haushaltsbuch-Starter.xlsx` (German) are generated from the original in iCloud (`AppDev/Headroom/Excel Version`) with `tools/make_us_version.py` and `tools/make_de_version.py` there. Regenerate and replace both whenever the original changes.
