# Value Ladder -- Offer Stacking and Ascension Model

## The Core Insight

A value ladder is a sequence of offers at increasing price points, where each step delivers
more value and naturally leads to the next. Instead of trying to sell your most expensive
offer to cold prospects, you lead them through a journey: free -> low-ticket -> core -> premium.

Each step does two things: delivers genuine value AND qualifies the buyer for the next level.

Sources: Alex Hormozi ($100M Offers), Russell Brunson (DotCom Secrets), and real-world
patterns from Starter Story and Indie Hackers founders.

## The Standard Ladder

```
                    [$5K-$50K+]  HIGH-TICKET
                   /             (Done-for-you, enterprise, consulting)
                  /
            [$29-$199/mo]  CORE OFFER
           /               (The main product -- subscription, SaaS, course)
          /
     [$1-$49]  TRIP WIRE / LOW-TICKET
    /          (Ebook, mini-course, template, one-time tool)
   /
[FREE]  LEAD MAGNET
        (Content, free tool, trial, template, quiz)
```

## Each Rung

### 1. Lead Magnet (Free)

**Purpose:** Acquire email/contact in exchange for immediate value.
**Psychology:** Cialdini's Reciprocity -- give first, they feel obligated to engage further.

**What works:**
- Free tool that solves a micro-problem (calculator, template, generator)
- PDF guide that teaches one specific thing well
- Quiz that provides personalized results
- Free trial of the core product (time-limited or feature-limited)
- Community access (free tier of Discord/Slack)

**What fails:**
- Generic "newsletter signup" with no specific value promise
- Ebooks that could be a blog post (padded content)
- Free trials with no onboarding (user churns before seeing value)

**Metrics:** Email capture rate (aim: 3-10% of page visitors), lead magnet download rate.

**Transition to next rung:** Email sequence (3-5 emails) that delivers more value and
introduces the problem the trip wire solves. See `/email-sequence` skill.

### 2. Trip Wire / Low-Ticket ($1-$49)

**Purpose:** Convert free user into paying customer. The #1 hardest conversion is $0 to $1.
Once someone pays you anything, they're 10x more likely to buy again.

**Psychology:** Commitment/Consistency (Cialdini) -- once they've committed money, they've
self-identified as a buyer.

**What works:**
- One-time purchase: template pack, mini-course, tool license
- Impulse-price products: $7-$19 range triggers "why not" buying
- "Starter" or "essentials" version of the core product
- Workshop or training at accessible price point

**What fails:**
- Discounting the core product (trains customers to wait for sales)
- Products that require significant effort to use (defeats the purpose)
- Trip wires unrelated to the core offer (attracts wrong buyers)

**Key rule from Hormozi:** The trip wire should solve one specific problem quickly.
It should also reveal a BIGGER problem that the core offer solves.

**Metrics:** Trip wire conversion rate from lead magnet (aim: 2-5%), buyer satisfaction.

**Transition:** The trip wire experience should naturally surface the need for the core offer.
"This template helped you with X. Imagine if X was automated for you every day."

### 3. Core Offer ($29-$199/mo or $299-$999 one-time)

**Purpose:** This is the main product. Where most of the revenue comes from.
For SaaS, this is the subscription. For courses, this is the flagship program.

**Psychology:** This is where the Hormozi Value Equation matters most:
Dream Outcome x Perceived Likelihood / Time Delay x Effort & Sacrifice

**Design principles:**
- Price based on value delivered, not cost to produce (Chris Do)
- If possible, tie price to a value metric (per seat, per transaction, per usage)
- Include enough to be transformative -- not a taste, the full experience
- Make the ROI obvious: "This costs $99/mo and saves you X hours / earns you Y"

**Pricing models (from Lenny pricing-strategy skill):**
- Per-seat: scales with team size (Slack, Notion)
- Usage-based: scales with value delivered (Stripe, Twilio)
- Flat-rate: simple, predictable (Basecamp, Hey)
- Tiered: good/better/best (most SaaS)

**Transition to premium:** Usage patterns reveal power users. When a customer hits limits,
outgrows self-serve, or asks for customization -- that's the signal for premium.

### 4. Premium / High-Ticket ($5K-$50K+)

**Purpose:** Maximum value delivery for customers who need more. Highest margins.
For SaaS, this is enterprise. For services, this is done-for-you or consulting.

**What works:**
- Enterprise plan with SSO, admin controls, SLAs, dedicated support
- Done-for-you service (you implement the thing, not just provide the tool)
- Group coaching or cohort programs (high-touch, high-value)
- Consulting or advisory (Chris Do's model -- charge for strategic advice)
- White-label or API access (other businesses build on your platform)

**Pricing (from Chris Do):** Price the client, not the project. A Fortune 500 company
getting $10M in value from your work can pay $500K. A startup getting $100K in value
should pay $10K. Same deliverable, different price based on value to the buyer.

**Transition:** Some customers don't need this. The ladder is optional at the top.
Only offer premium when there's genuine additional value to deliver.

## Building Your Ladder: Step by Step

### Step 1: Start with the Core Offer
Don't build the whole ladder at once. Get the core offer working first.
Product-market fit happens at the core level.

### Step 2: Add a Lead Magnet
Once the core offer converts, add a free entry point to feed the top of the funnel.
The lead magnet should attract people who HAVE the problem the core offer solves.

### Step 3: Add a Trip Wire (Optional)
If conversion from free to core is low, add a trip wire to bridge the gap.
Not every business needs this. If your free trial converts well, skip it.

### Step 4: Add Premium (When Pulled)
Only add premium/high-ticket when customers ASK for more.
Don't build enterprise features speculatively.

## Value Ladder for a $29/mo Travel App (Worked Example)

```
FREE:     "Trip Budget Calculator" -- enter destination, get cost estimate + currency tips
          (captures email, demonstrates AI knowledge of destinations)

$9:       "Phrasebook Pack" -- AI-generated survival phrases for any country
          (one-time purchase, immediate value, reveals "wouldn't it be nice if this was live?")

$29/mo:   Core app -- voice translation, camera OCR, dish ID, currency conversion
          (the main product, subscription, full travel companion)

$99/mo:   "Travel Memory Pass" -- saved places, trip timeline, preference learning,
          priority support, family sharing (5 devices)
          (premium tier for frequent travelers and families)

$5K+:     "Enterprise: Travel Department" -- API access for travel agencies, hotel chains,
          tour operators. Bulk licensing, custom language pairs, white-label option.
          (only when enterprise customers come knocking)
```

## Common Mistakes

1. **Building the ladder top-down.** Start with the core, not the premium. You need PMF
   at the core level before anything else matters.

2. **Trip wire cannibalizing the core.** If the trip wire is too good, people never upgrade.
   It should solve ONE problem and reveal a bigger one.

3. **No transition mechanism.** Each rung needs a clear path to the next: email sequences,
   in-app prompts, usage milestones, or sales outreach.

4. **Pricing on cost, not value.** A $29/mo app that saves someone $500/trip is massively
   underpriced. Use the Hormozi Value Equation to price.

5. **Ladder without retention.** If people churn from the core offer, adding more rungs
   just accelerates loss. Fix retention first (see `/retention-engagement`).

## Decision Framework for the CEO Agent

When evaluating the value ladder:

1. **Do we have a core offer that retains?** If not, fix that. Nothing else matters.
2. **Is our free-to-paid conversion > 2%?** If not, the lead magnet or onboarding needs work.
3. **Are customers asking for more?** If yes, build premium. If no, don't.
4. **Is our trip wire converting or cannibalizing?** Track whether trip wire buyers upgrade.
5. **What's our LTV at each rung?** The ladder should increase LTV, not just revenue.

## Composing with Other Skills

- Lead magnet design: `/lead-pipeline` + `cialdini-influence.md` (reciprocity)
- Trip wire pricing: `/pricing-strategy` + `hormozi-money-models.md` (Value Equation)
- Core offer positioning: `/positioning-messaging` + `chris-do-positioning.md`
- Premium pricing: `chris-do-positioning.md` (value-based pricing) + `/enterprise-sales`
- Email transitions: `/email-sequence`
- Landing page for each rung: `/high-converting-landing-page` + `cialdini-influence.md`
