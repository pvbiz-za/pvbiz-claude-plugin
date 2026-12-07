---
name: pvbiz
description: Use when the user asks about their PVBiz solar monitoring data - plants, fleet status, live power or battery charge, energy totals in kWh, alerts and events, solar forecasts, performance against forecast, savings, or report downloads. Picks the right PVBiz tool and avoids the date, unit and sign mistakes that produce wrong numbers.
---

# Using PVBiz

The PVBiz tools are read-only. They cannot change a plant, an alert, a setting or a report. They return the same stored figures the PVBiz web app shows, for the organisation the user was signed in to when they connected.

## Pick the tool

| The user wants                                                         | Tool                                              |
| ---------------------------------------------------------------------- | ------------------------------------------------- |
| Who they are, their organisation, what this connection may read        | `get_account`                                     |
| Find or list plants, their status and provider                         | `list_plants`, then `get_plant` for one in detail |
| What is happening now: power flows, battery charge                     | `get_live_status`                                 |
| Fleet overview: how many online or offline, today's solar, open alerts | `get_fleet_summary`                               |
| Energy in kWh for days, months or years                                | `get_energy`                                      |
| One day's 5-minute power curve                                         | `get_intraday`                                    |
| Forecast for the coming days                                           | `get_solar_forecast`                              |
| Actual against forecast, specific yield                                | `get_performance`                                 |
| Alerts, or one alert's root cause and symptoms                         | `list_alerts`, then `get_alert`                   |
| Money saved in a month                                                 | `get_savings`                                     |
| Report runs and their files                                            | `list_reports`, then `get_report_download`        |

## Rules that keep the numbers right

1. **Dates are the plant's own calendar days.** The tools take `YYYY-MM-DD`, `YYYY-MM` or `YYYY` and refuse words like "today" or "this month". Read the plant's time zone from `list_plants` or `get_account`, then work out the date in that zone. Do not use your own clock's UTC date: near midnight it is a different day for the plant.
2. **null means "not measured", never zero.** A plant without a load meter has `load_kwh` null: say there is no load meter, do not report 0 kWh, and do not add nulls into a total as zeros.
3. **Signs.** `grid_kw` is positive when importing and negative when exporting. `battery_kw` is positive when discharging and negative when charging.
4. **Live status is the latest stored reading, not a fresh poll of the inverter.** When `stale` is true, say when the last reading arrived (`sample_at` is UTC; give it in the plant's time zone).
5. **Say when a figure is estimated.** When `estimated` or `includes_estimated` is true, tell the user the figure includes estimated days.
6. **Savings.** Money is in the returned `currency` and includes VAT. State how firmly it is priced (`badge`: `bill_grade`, `estimate` or `default`) and repeat any `note`. When `status` is `INCOMPLETE`, say which days are missing.
7. **Page through results.** When a response has `next_cursor`, call again with it (and the same other inputs) before totalling or concluding.
8. **Plant names.** Give a plant by id or name. When a name matches more than one plant the tool lists the matches: ask the user which one, do not pick.
9. **Report links expire after 5 minutes.** Give the link from `get_report_download` to the user straight away.

## When a call is refused

| Message                                                                                               | What to tell the user                                                                                       |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| "AI and API access is not enabled for this organisation"                                              | An Organisation Admin must turn on AI & API access (Team, then AI & API access). Do not retry.              |
| "AI and API access is not yet available for this account" or "not available for this type of account" | Their account cannot use AI access yet. Do not retry.                                                       |
| "The access token or API key is missing, invalid, expired or revoked"                                 | Sign in again: run `/mcp`, choose `pvbiz`, Authenticate.                                                    |
| A plant is not found                                                                                  | It does not exist or belongs to another organisation; the two look the same on purpose. Do not guess which. |
| `get_savings` is missing or refused                                                                   | This connection or the user's role is not allowed to see financial figures. Ask an Organisation Admin.      |
| Rate limited                                                                                          | Wait the time given, then retry once.                                                                       |

## Privacy

Plant locations are rounded to about 1 km. Never ask the user for their PVBiz password or to paste an API key into the chat; sign-in happens in the browser.
