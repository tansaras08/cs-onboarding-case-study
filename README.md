# Customer Success Case Study: Onboarding

> **Self-initiated portfolio project built on fictional sample data.** The customer, people and quote are fictional. This is not client or employer work.

**[Read the one-page case study (PDF)](metro_mutual_case_study.pdf)**

## The business question

SaaS companies publish customer stories to show the value their product delivers. Can I take one customer from my own dashboard data and tell its story the way a Customer Success team would: the challenge, what the CSM did, and the before-and-after results?

## The customer

**Metro Mutual General** (account ACC-016) from the 30-customer dataset used in my [Power BI dashboard](https://github.com/tansaras08/cs-health-dashboard-powerbi) and [SQL analysis](https://github.com/tansaras08/cs-sql-analysis). I chose it because it had the clearest before-and-after of all 30 accounts: a new Enterprise customer whose adoption grew the most between July and December 2026.

| Measure | July 2026 | December 2026 | Change |
|---|---|---|---|
| Active users (of 683 licensed) | 190 (28%) | 515 (75%) | adoption 28% → 75% |
| Monthly logins | 3,360 | 9,578 | almost 3× |
| Policies and claims processed | 6,438 | 30,768 | almost 5× |
| Features in use | 1 | 4 | 3 more |

Other facts from the data: $388K ARR, NPS of 9, renewal in May 2027, one product in use. Its 4 support tickets (3 training requests, 1 billing integration) were all resolved within 2–4 days, with none raised since September.

## What I built

A one-page, A4 case study in the format SaaS marketing teams use:

1. **Headline and at-a-glance facts:** the result in one line, and the customer's segment, industry, size and ARR
2. **Three headline numbers:** adoption, logins and policies and claims processed
3. **The challenge:** low early adoption, with training requests as the first support tickets
4. **What the CSM did:** role-based training, fast ticket resolution with Support, monthly adoption check-ins, and introducing one feature at a time
5. **The results:** before-and-after numbers and an adoption chart
6. **A customer quote** (fictional) and **what's next:** an expansion conversation ahead of the renewal

## Screenshots

**The case study (first half)**

![Case study preview](images/01_case_study_preview.png)

**The source: this customer's adoption trend in my Power BI dashboard**

![Power BI adoption trend for Metro Mutual General](images/02_powerbi_adoption_trend.png)

## What I learned

- How to choose the right customer for a story: the clearest before-and-after, backed by data.
- How to turn numbers into a story a customer, a sales team or a leader can follow in one minute.
- That a strong case study ends with what's next, because value realised is the start of the expansion conversation.

## Files in this repository

| File | Contents |
|---|---|
| [metro_mutual_case_study.pdf](metro_mutual_case_study.pdf) | The one-page case study |
| [source_data_acc016.csv](source_data_acc016.csv) | The customer's monthly usage data behind every number |
| [images](images) | Case study preview and the Power BI source chart |
