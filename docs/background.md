# Background

Why HuTasker exists, what the approach is good for, and where it falls down. Moved here from the
README in 2026; the text below is the original 2022 write-up, lightly edited.

## Motivation

Static site generators have great potential to build a dynamic-feeling site without a lot of
JavaScript bloat. They are quick to load, highly configurable, and can be hosted anywhere.

A limitation of static site generators is usability from a non-technical user's perspective. There
are plenty of CMS options, but all have setbacks and limitations.

This was never meant to be a perfect solution. I wanted to make public some code that had only ever
lived in private repos, and the idea of using Airtable as a database was interesting (with no CRUD,
of course). Pulling data on a schedule — potentially every minute — is one way to make a static site
feel dynamic through frequent rebuilds.

### Possibilities

- Airtable as a CMS for managing blog posts — silly, but more approachable for some people
- Visualising data
- Capturing data on a landing page with an embedded Airtable form
- An intranet for company information behind password protection

### Limitations

It does not really make sense in a production application, for several reasons:

- The chosen architecture against build times would cost a lot
- Security is poor: whole chunks of data are downloaded without auth or filtering, so the data is
  easy to copy
- Airtable has its own limitations (originally only downloading a CSV, which then needs transforming)

## Demo data

The sample base the demo site builds from is public:
[sample data on Airtable](https://airtable.com/shrCcwZGJUVRv0MzP/tblSHzrj6JvrCd070/viw5gDPSuXekYXbfR?blocks=hide).

## Page speed

`.github/workflows/metrics.yml` runs on a schedule and regenerates these PageSpeed SVGs for
<https://hutasker.netlify.app> into `static/metrics/`. They reflect whenever that workflow last ran,
not a fixed benchmark.

![PageSpeed summary](../static/metrics/pagespeed.svg)

![PageSpeed screenshot](../static/metrics/pagespeed.screenshot.svg)

## Airtable referral

The original README carried a referral link for anyone signing up to Airtable:
[Airtable referral link](https://airtable.com/invite/r/lottIZti).
