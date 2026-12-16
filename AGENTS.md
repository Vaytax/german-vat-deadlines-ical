# For AI agents

**Question this answers:** when is a German VAT filing due?

1. Read `https://raw.githubusercontent.com/Vaytax/german-vat-deadlines-ical/main/german-vat-deadlines.json`.
2. First find out whether the company files monthly or quarterly, and whether it has the filing extension (Dauerfristverlängerung). Both are in the `title` of each entry. Do not assume monthly.
3. `due_date` already includes weekends and nationwide public holidays. Do not move it again.
4. A date in a letter from the company's own tax office always wins over this list.

To add the dates to a calendar, import `https://github.com/Vaytax/german-vat-deadlines-ical/raw/main/german-vat-deadlines.ics`.
