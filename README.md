# Live countdown timer for email: is it really free, will it show the right time in Gmail, Apple Mail and Outlook, and which Sendtric plan do you need?

Yes, you can add a live countdown timer to your email for free: Sendtric's Free plan covers 10,000 timer views a month with no watermark, and setup is a single line of HTML pasted into any editor with an HTML block, from Mailchimp and Klaviyo to HubSpot and Brevo. The reason this works at all is that email clients don't run scripts, so every live countdown timer for email is an animated GIF that a server renders at the moment your reader opens the message. The time shown is the time left right then, on every open.

Sendtric is a service built around exactly this: you design a timer in its editor, it hosts the GIF, and it re-renders the image with the current remaining time each time the image is requested. Each open plays a 60-second countdown, then the animation repeats, so a reader who keeps the email open sees a ticking clock the whole time.

> **Quick pick.** Most small senders are fine on the Free plan: 10,000 views a month, the Standard timer type (one shared deadline), no watermark until you cross 10,000. Offers that start when each subscriber opens the email ("your 24-hour code") need Micro or above. Automated flows and per-subscriber deadlines (abandoned cart, trial end dates) need Power. Plan prices are listed on Sendtric's site; confirm the current figures and billing period at checkout.
> 👉 [See Sendtric's current plans and pricing](https://sendtric.com/?via=794S6q)

## Sendtric's plans at a glance

Sendtric currently publishes four plan tiers: Free, Micro, Standard and Power. The tiers differ mainly in which timer types they unlock; every paid plan also removes the watermark permanently.

| Plan | Timer types unlocked | Watermark | Other known limits | Price | Link |
| --- | --- | --- | --- | --- | --- |
| Free | Standard (one shared deadline) | None under 10,000 views/mo; after that, a "Powered by Sendtric" banner below the widget for the rest of the month | 10,000 views/month; widgets can't use paid features; views reset on your signup day | $0 | [ Start free](https://sendtric.com/?via=794S6q) |
| Micro | + Start on Email Open | Never, even over the view limit | Monthly view allowance shown on the pricing page | See checkout | [ Get Micro](https://sendtric.com/?via=794S6q) |
| Standard | + Count Up timers | Never | Monthly view allowance shown on the pricing page | See checkout | [ Get Standard](https://sendtric.com/?via=794S6q) |
| Power | + Start on Email Send, Dynamic Timer | Never | Monthly view allowance shown on the pricing page | See checkout | [ Get Power](https://sendtric.com/?via=794S6q) |

A note on honesty here: plan prices and billing periods change, and the current figures belong on Sendtric's checkout page rather than in a third-party article. What the table fixes for you is the structure: which timer types each tier unlocks, and what the free tier costs you in limits.

## How a countdown behaves in Gmail, Apple Mail and Outlook

The mechanics are the same for every email countdown tool. Gmail and Yahoo Mail re-fetch images on every open, so their readers always see the time left at that moment. Some desktop versions of Outlook only show a GIF's first frame; the first frame still displays the correct remaining time at the moment of opening, it just doesn't tick.

Apple Mail is the one that causes most of the confusion. It fetches an email's images once, often before the email is even opened, and keeps that copy. A reader who reopens the email later sees the countdown from the earlier fetch, not from the current moment. Sendtric acknowledges this and puts Apple Mail options in the editor's Advanced Settings tab. Three practical habits also help, and they apply to any tool:

- If a large share of your list opens in Apple Mail, count in days and hours rather than seconds, so an image fetched a few hours early is still roughly right.
- Keep the date itself visible in the timer image.
- Create a new timer for each campaign, even if it looks identical to the last one. Sendtric's own guidance recommends using the Duplicate option in the timer list. This keeps view counts separate per campaign and makes it less likely that Apple Mail shows a timer it remembers from an earlier email.

Two smaller caveats: image proxies can briefly return a cached copy, so write the deadline in your copy as well ("Offer ends Sunday at midnight"); and readers who have images turned off see only the alt text, so write a sensible description for the image.

## What the free plan covers, and its two catches

The Free plan is genuinely usable, not a demo. You get the Standard timer type (a fixed date and time, with a time zone you set), the full editor (five tabs covering configuration, visual design, labels and languages, click links and advanced settings), and a choice of what happens at zero: zeros, your own image, your own text, or nothing.

Catch one: the view quota. A view is counted each time the timer image loads, which means every open counts. On a 2,000-person list opened about 1.5 times per subscriber, one campaign burns roughly 3,000 views, so two or three campaigns a month fit inside 10,000. Your views reset on the same day of the month you signed up, and the dashboard shows the exact date. Once you go over, the rest of that month's views show a small "Powered by Sendtric" banner below the widget; it disappears when views reset, and upgrading removes it immediately.

Catch two, and this is the one people miss: views in your email platform's editor count too. Leave a campaign open in the editor preview all afternoon and you're spending quota on nobody.

One more free-plan rule worth knowing before you build anything fancy: a Free plan widget only works with Free plan features. If a widget uses something from a paid tier, the dashboard marks it and it won't render in emails at all until you remove that feature or upgrade. If you plan to experiment with per-subscriber timers, start on a paid tier rather than building on Free and migrating.

👉 [Start on the free plan with 10,000 monthly views](https://sendtric.com/?via=794S6q)

## How the main free alternatives compare

If you're shopping this category, here's what the other well-known options offer, verified from their own pages. None of the numbers below are Sendtric's.

| Tool | Free tier | Cheapest paid tier | Free-tier limits worth knowing |
| --- | --- | --- | --- |
| count.live | Fully free: no account, no trial, no usage cap; the watermark can be switched off | None published | Apple Mail readers may see a pre-fetched (earlier) time; per-person deadlines via a merge tag in the image link |
| SureFire Deadlines | Free, no signup: 3 timers/hour, 10/day (30/day shared per network) | Paid plans for per-person and evergreen timers | Small badge plus a credit line required; after the deadline an "ended" message shows for 30 days, then a promo image, then the timer disappears; around 25,000 opens in a day downgrade to a static image that day |
| GetEmailTimer | 3 timers, 5,000 opens/month, credit line under the timer | Starter 9 €/mo (7.50 €/mo billed yearly, 15 timers, 50,000 opens); Pro 19 €/mo; Business 49 €/mo | Over the open limit the timer keeps working and shows the credit; 14-day trial without a card |
| Tickdown | Free to create, no account needed | Evergreen (daily repeating) deadlines only on Pro/Business/Enterprise | The GIF ticks for one minute, then refreshes when requested |
| Timerbeam | Saved timers plus unlimited one-off timers, no card required | Evergreen per-recipient timers on Pro and up | Saved timers can be edited after sending; every inbox picks up the change on the next open |

Where each makes sense: count.live if you want zero caps and don't need per-campaign analytics. SureFire if you want to try one without any signup and can live with 10 timers a day and the attribution line. GetEmailTimer, Tickdown and Timerbeam sit in the freemium pattern, where the free tier handles shared deadlines and per-subscriber timing is what you pay for. Sendtric's free tier is more generous on volume (10,000 views with no watermark) than most of these, with the trade-off that per-subscriber timer types are paid from Micro upward.

## Counting down per subscriber: the four timer types

This is where plans actually differ, and it's the decision that should drive which tier you buy.

| Timer type | Counts down to | Same for everyone? | Typical use | Plan |
| --- | --- | --- | --- | --- |
| Standard | A date, time and time zone you set | Yes | Flash sales, launches, webinars, shipping cutoffs | All plans, including Free |
| Start on Email Open | A set duration from when each subscriber opens | No | Welcome offers, "your 24-hour discount" | Micro and above |
| Start on Email Send | A set duration from when your platform sends | No | Abandoned cart, trial and transactional emails | Power and above |
| Dynamic Timer | A date passed in per subscriber | No | Cart reservations, trial end dates, appointments | Power and above |

Any type can also count up instead of down (a Count Up timer, available on Standard and above), for things like "member for 2 years." The Start on Email Open type has a Unique User Timer option so the countdown runs from each subscriber's first open rather than restarting. For Start on Email Send and Dynamic Timer, your email platform fills a merge tag into the timer code, so each subscriber gets their own moment; if you switch a timer to a type that needs a merge tag, copy the new code into your email, because the code changes.

👉 [Check the plans that include per-subscriber timers](https://sendtric.com/?via=794S6q)

## Frequently asked questions

**Can I change the deadline after the email is already sent?**
Yes. Edit the timer and save, and every sent email updates on the subscriber's next open, because the image is re-rendered per request.

**What happens when the countdown reaches zero?**
You choose in the editor: show zeros, show your own image, show your own text, or show nothing. Late opens see whichever you picked, never a countdown that's already passed.

**What exactly counts as a view?**
Every load of the timer image, including loads inside your email platform's editor preview. Views reset on the same day of the month you signed up; the dashboard shows the reset date.

**How do I test it before sending to my list?**
Copy the code, paste it into an HTML block, and send yourself a test email through your platform, which is what Sendtric's setup guide recommends as the final step. The hosted image URL in your test is the same one the campaign uses.

**Will readers in different time zones see the right time?**
Yes. The deadline is one fixed moment in time with a time zone you set in the editor, and each open renders the remaining time at that instant, so everyone sees the same real time left regardless of where they are.

**Which email platforms does it work with?**
Any editor with an HTML block or an image-from-URL field: Mailchimp, Klaviyo, HubSpot, Brevo, Kit, ActiveCampaign, GetResponse, MailerLite and similar tools all work, since the timer is an ordinary hosted image.

## Which setup fits you

One deadline for the whole list, a few campaigns a month: the Free plan, and it will stay free as long as you stay under 10,000 views. Evergreen-style offers that start when each person opens: Micro is the minimum tier that unlocks Start on Email Open. Automated flows, abandoned-cart windows or per-subscriber trial dates: Power, because both Start on Email Send and Dynamic Timer live there.

Before you check out, confirm three things: the current price and billing period on the checkout page, the monthly view allowance for the tier you're buying, and that your campaign timers are built as separate copies (Duplicate, then edit) rather than one timer reused everywhere. If those line up with how you send, you're set.

👉 [Open Sendtric and set up your first timer](https://sendtric.com/?via=794S6q)
