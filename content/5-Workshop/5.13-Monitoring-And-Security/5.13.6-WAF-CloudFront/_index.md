---
title: "AWS WAF for CloudFront"
weight: 6
chapter: false
pre: " <b> 5.13.6. </b> "
---

The CloudFront Web ACL is created from the distribution's security protections, so AWS names it automatically (`CreatedByCloudFront-eb99ca4f` in the production account). It sees the real client IP, so all per-IP rate limits live here. Country and VPN blocking are intentionally not used because the website serves international customers.

## 1. Enable protections

1. Open **CloudFront → Distributions → `E25S0WFMJSV8J` → Security**, choose **Enable/Disable protections**, and enable AWS WAF. Keep **Protection against Layer 7 DDoS attacks** enabled; do not enable the simplified **Rate limiting** or **SQL protections** options on this screen.

2. Choose **View details of your configuration** to open the Web ACL in AWS WAF (scope **Global (CloudFront)**). Do not toggle **Use monitor mode** on the CloudFront screen afterwards, because it overrides every rule group at once.

## 2. Add rate-based rules

In **Rules → Add rules → Add my own rules and rule groups**, create five **Rate-based rules**. For each rule: evaluation window **5 minutes**, aggregation **Source IP address**, scope **Only consider requests that match the criteria in a rule statement**, inspect **URI path**, text transformation **None**, action **Block** with custom response code **429**.

| Priority | Name | Limit | Match |
| --- | --- | --- | --- |
| 0 | `btb-login-rate-limit-per-ip` | `30` | Exactly matches `/api/auth/login` |
| 1 | `btb-verify-otp-rate-limit-per-ip` | `10` | Exactly matches `/api/auth/verify-otp` |
| 2 | `btb-resend-otp-rate-limit-per-ip` | `10` | AND: starts with `/api/admin/registration-requests/` and ends with `/resend-otp` |
| 3 | `btb-ai-rate-limit-per-ip` | `30` | Exactly matches `/api/ai/agent` |
| 4 | `btb-api-rate-limit-per-ip` | `2000` | Starts with `/api/` |

Create and save one rule at a time, entering an explicit priority, to avoid the "Rule names and priorities must be present and unique" error.

![Choose Rate-based rule and enter the rate limit](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-add-rule-1.png)

![Evaluation window, Source IP, and scope](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-add-rule-2.png)

![Block action with response code 429](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-add-rule-3.png)

![Rule name and priority](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-add-rule-4.png)

## 3. Managed rule groups

| Priority | Rule group | Action |
| --- | --- | --- |
| 5 | `AWS-AWSManagedRulesAntiDDoSRuleSet` | Count (challenge exempts `/api/` and static files) |
| 6 | `AWS-AWSManagedRulesAmazonIpReputationList` | Block (override **None**) |
| 7 | `AWS-AWSManagedRulesCommonRuleSet` | Count until sampled requests confirm no false positives, for example `SizeRestrictions_BODY` on large API bodies |
| 8 | `AWS-AWSManagedRulesKnownBadInputsRuleSet` | Block (override **None**) |

To switch a group from Count to Block, edit the rule JSON and change `"OverrideAction": { "Count": {} }` to `"OverrideAction": { "None": {} }`.

![AntiDDoS: Count, exempting /api/ and static files](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-code-3.png)

![AmazonIpReputationList JSON with OverrideAction None](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-code-1.png)

![CommonRuleSet JSON in Count](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-code-4.png)

![KnownBadInputsRuleSet JSON with OverrideAction None](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-code-2.png)

## 4. Verify

Open **Traffic overview / Sampled requests**, then test the website, login, AI search, and API. Requests over a limit must return HTTP `429`.
