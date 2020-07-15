`//remindme` supports the following time formats:
* A relative time in either of these formats:
  * `#m` for minutes: `20m` = 20 minutes
  * `#h` for hours: `3h` = 3 hours
  * `#d` for days: `7d` = 7 days
  * A combination of the above three: `2h30m` = 2 hours and 30 minutes
* A specific time in either of these formats:
  * `hh:MM` - 24-hour time format: `19:54`, `4:30`
  * `hh:MMme` - 12-hour time format: `7:54pm`, `4:30am`
* A specific date in either of these formats (mind the separating special characters):
  * `dd.mm.yyyy` - European date format: `15.07.2020`
  * `mm/dd/yyyy` - American date format: `07/15/2020`
  * `yyyy-mm-dd` - ISO-Standard date format: `2020-07-15`
* A combination of one of each of the previous category, separated by an uppercase `T`:
  * Example: `dd.mm.yyyyThh:MM` => `15.07.2020T19:54` will be reminded at `15.07.2020 19:54`
* Attempt to parse your input with [Date.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/parse) as a fallback, if no other format could be found

**All parsed times will be according to CE(S)T! It's recommended you use relative times instead!**

**Spaces are not supported when using the command in short form!**