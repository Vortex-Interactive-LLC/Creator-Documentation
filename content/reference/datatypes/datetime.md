---
title: DateTime
description: A point in time, in UTC.
---

## Summary

A `DateTime` is a moment in time with millisecond precision, from the year 1 to the year 9999. All dates and times are in UTC.

```luau
local now = DateTime.now()
print(now.UnixTimestamp)
print(now:ToIsoDate()) --> 2026-12-19T14:30:05Z
print(now:FormatUniversalTime("dddd, MMMM D, YYYY [at] h:mm A", "en-us")) --> Saturday, December 19, 2026 at 2:30 PM

local launch = DateTime.fromUniversalTime(2027, 1, 1)
local seconds = launch.UnixTimestamp - now.UnixTimestamp
local parsed = DateTime.fromIsoDate("2027-01-01T12:00:00Z")
```

## Constructors

- `DateTime.now(): DateTime` - returns the current time from the computer's clock;
- `DateTime.fromUnixTimestamp(seconds: number): DateTime` - returns the time that many seconds after 1 January 1970. Fractions are dropped;
- `DateTime.fromUnixTimestampMillis(milliseconds: number): DateTime` - the same, in milliseconds;
- `DateTime.fromUniversalTime(year: number?, month: number?, day: number?, hour: number?, minute: number?, second: number?, millisecond: number?): DateTime` - returns the time from its parts. Missing parts default to 1 January 1970 at midnight. Values that are too large carry over, so month `13` is January of the next year;
- `DateTime.fromIsoDate(text: string): DateTime?` - reads a date such as `"2027-01-01"`, `"2027-01-01T12:30:00Z"`, `"2027-01-01T12:30:00.250Z"`, or `"2027-01-01T12:30:00+02:00"`. Returns `nil` if the text is not a valid date.

Constructors raise an error if a value is not finite or the result is outside the years 1 to 9999.

## Properties

- `UnixTimestamp` - `number`, the whole seconds since 1 January 1970;
- `UnixTimestampMillis` - `number`, the milliseconds since 1 January 1970.

## Methods

- `ToUniversalTime(): { Year: number, Month: number, Day: number, Hour: number, Minute: number, Second: number, Millisecond: number }` - returns the parts of the time. `Month` is `1` to `12`;
- `ToIsoDate(): string` - returns the time as `YYYY-MM-DDTHH:MM:SSZ`;
- `FormatUniversalTime(format: string, locale: string?): string` - returns the time written with `format`. Only the `"en-us"` locale is available, and it is the default. Other locales raise an error.

## Format tokens

| Token | Result |
| --- | --- |
| `YYYY`, `YY` | Year, such as `2026` or `26` |
| `MMMM`, `MMM`, `MM`, `M` | Month, such as `December`, `Dec`, `12`, or `12` |
| `DD`, `D` | Day of the month, with or without a leading zero |
| `dddd`, `ddd` | Day of the week, such as `Saturday` or `Sat` |
| `HH`, `H` | Hour from `0` to `23`, with or without a leading zero |
| `hh`, `h` | Hour from `1` to `12`, with or without a leading zero |
| `mm`, `m` | Minute, with or without a leading zero |
| `ss`, `s` | Second, with or without a leading zero |
| `SSS` | Millisecond, with leading zeros |
| `A`, `a` | `AM` or `PM`, or `am` or `pm` |

Text inside square brackets is copied as it is, so `[at]` writes `at`. Other characters are copied too. Letters that are tokens must be inside brackets to be written as text.

## Operators

- `DateTime == DateTime` - returns whether both are the same moment.
