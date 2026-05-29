# FairShare Cloud Protocol

> **Liberating creators and developers from infrastructure fees through automated direct profit-sharing.**

📢 **Project Notice:** This project presents a core vision and a Minimum Viable Product (MVP) Proof of Concept (PoC) by the original founder. The founder has fulfilled their initial mission and is releasing this idea entirely to the open-source community. **We are actively seeking maintainers to take over, run, and advance this protocol!** Pull Requests and Issues are highly welcomed.

---

The **FairShare Cloud Protocol** is an open-source, peer-to-peer cloud hosting and automated revenue-split protocol. Our mission is to create a new paradigm: **allowing people who need servers (websites, applications, bot creators) to share profits with server providers, eliminating upfront server rental costs entirely for developers.**

Through FairShare, developers offset their infrastructure expenses using the actual future earnings of their products (e.g., ads, in-app purchases, subscriptions, API paywalls). In turn, server providers with idle computing power earn long-term passive income by backing promising, early-stage projects.

---

## 🌟 Core Vision: Breaking the Financial Chains of Traditional Hosting

In the current software ecosystem, launching a product is easier than ever, but **fixed infrastructure costs (server rent)** remain the biggest barrier to innovation.

* **The Developer's Dilemma:** When a product is newly launched and validating market-fit, it yields zero revenue, yet fixed server bills arrive every month. Countless brilliant ideas are forced offline before they ever get a chance to be seen.
* **The Provider's Waste:** Millions of personal computers, NAS units, workstations, and homelabs sit idle around the globe, wasting electricity while lacking a secure, low-barrier way to monetize their capacity.

**The FairShare Solution:** We use code to establish trust. By hardwiring "resource consumption" to "revenue splitting," computing power becomes an investment. Developers and providers form a shared-interest alliance—co-bearing early risks, co-sharing future prosperity.

---

## 🏗️ Architecture

Built entirely on top of traditional Web2 payment rails (such as Stripe) without any blockchain or cryptocurrency complexities, the protocol consists of three core components:

1.  **Developer SDK:** A lightweight library integrated directly into the application. It wraps around standard payment gateways to ensure that whenever a user transaction occurs, a fixed percentage is split and routed to the server provider's account instantly.
2.  **Provider Agent:** A lightweight daemon (utilizing Docker containerization) running on the provider's host. It provisions secure sandbox environments to run the developer's code while tracking telemetry data (CPU, RAM, and bandwidth).
3.  **Coordinator:** A registry/scheduling system that connects both parties, pairing developers' resource needs with appropriate provider nodes and logging the equilibrium between usage and payout.

---

## 📊 Paradigm Shift: Self-Hosting vs. Profit-Sharing

| Comparison | Traditional Self-Hosting (Fixed-Rent) | FairShare Cloud Model (Profit-Sharing) |
| :--- | :--- | :--- |
| **Upfront Cost** | High. Fixed monthly rent is mandatory regardless of traffic, users, or profitability. | **$0.** No initial server costs; fees are completely offset by future revenue. |
| **Creator's Risk** | High. If the project fails or requires time to pivot, the creator bears direct sunk capital loss. | **Extremely Low.** Creators only invest time/skill. No server bills if the product makes no money. |
| **Provider's Upside** | Zero. Sub-renting equipment to traditional data centers yields flat, stagnant wages. | **Exponential Potential.** As the hosted application grows, providers gain **oversized dividend rewards**. |
| **Trust Mechanism** | Traditional legal contracts and automated credit card billing. | **Code is Trust.** Revenue splitting happens automatically at the payment gateway level—impossible to default. |

---

## 💻 Minimum Viable Product (MVP - Core SDK PoC)

Below is the proof-of-concept code for the protocol's automated splitting mechanism (Node.js & Stripe API). It demonstrates how payments are instantly divided without human intervention:

```javascript
const stripe = require('stripe')('your_stripe_secret_key');

/**
 * Handles user payment and automatically splits revenue.
 * @param {number} amountTotal - Total paid by user (in cents, e.g., 1000 = $10.00)
 * @param {string} providerAccountId - Stripe Account ID of the server provider
 * @param {number} sharePercentage - Percentage promised to the provider (e.g., 10 for 10%)
 */
async function processProfitSharePayment(amountTotal, providerAccountId, sharePercentage) {
    try {
        // 1. Calculate the server provider's dividend to offset hosting/utility costs
        const providerShare = Math.round(amountTotal * (sharePercentage / 100));
        const developerShare = amountTotal - providerShare;

        // 2. Execute instantaneous revenue split via Payment Intent
        const paymentIntent = await stripe.paymentIntents.create({
            amount: amountTotal,
            currency: 'usd',
            payment_method_types: ['card'],
            transfer_data: {
                amount: providerShare,       // Automatically routed to the server provider
                destination: providerAccountId, // Provider's connected Stripe account
            },
        });

        return { success: true, transactionId: paymentIntent.id };
    } catch (error) {
        return { success: false, error: error.message };
    }
}
