# Project brief — Social Media Content Performance

## Commission and problem
**Your role:** Marketing · digital marketing analyst. You are the solo analyst reporting to the **Marketing Manager** in a simulated commission using authentic published data.

A cosmetics marketing manager has capacity for two content experiments next month. They need to move beyond raw likes and distinguish higher engagement relative to exposure from simple paid amplification. The source is observational and historical, so the deliverable must identify plausible tests, not claim a causal lift.

## Decision and outcome
Rank content formats separately by paid/unpaid using weighted engaged-users/reach among groups with at least 10 valid posts. Select the highest eligible format/paid segment and a contrasting eligible format or time band; where possible control paid status. Propose a 4-week randomised or balanced scheduling test with measurable engagement-per-reach KPI and baseline, not a guaranteed uplift.

## In scope
500 historical Facebook posts from one brand in 2014; observational; no exposure-level user data, spend or revenue.

Out of scope: work requiring team members, paid services or production infrastructure, unapproved data substitution, fabricated outcomes, and unsupported causal or individual-level conclusions. The dataset represents the specified published source, not a real engagement with its publisher.

## Required business questions
Q1. Which paid/unpaid content-format segments have the highest weighted engagement per reach?

Q2. Within a format, what is the paid-vs-unpaid percentage-point difference (if both n≥10)?

Q3. What proportion of the 500 posts has sufficient fields and which segments cannot be ranked?

Q4. Which time bands have high enough reach-normalised engagement and n≥10?

Q5. Which two controlled publishing experiments should marketing conduct?

## How to work
1. Excel: Data > From Text/CSV, choose semicolon; set Paid missing to Unknown; add sequential post_id rather than treating repeated values as duplicate posts.
2. Create valid_rate flag and a helper column for eligible reach and engaged; use PivotTable with sums and counts, then divide sum engaged by sum reach; not average post rate. Bucket hours with INT(hour/6) or IF logic.
3. Build a content-type by paid pivot and time-band by paid pivot; median interactions computed from valid observed interactions, with sample count shown in report.

See [calculation and output specification](ANALYSIS_SPECIFICATION.md), [deliverables](DELIVERABLES.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md) and [data download guide](../data/DOWNLOAD_GUIDE.md).
