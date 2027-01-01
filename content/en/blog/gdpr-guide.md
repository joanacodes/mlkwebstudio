---
title: "GDPR for small-team businesses: the complete guide, inside and outside the EU"
seo_title: "GDPR for small business: the complete guide (EU and non-EU)"
description: "GDPR for small business, step by step: does it apply outside the EU, data map, cookie banner, contracts, people's rights, breaches, fines and 2026 changes."
slug: "gdpr-for-small-business"
translationKey: "gdpr-guide"
date: 2026-10-18T23:39:00+02:00
lastmod: 2027-01-01T06:20:00+01:00
updates:
  - date: "2027-01-01"
    note: "Omnibus IV was waiting for formal adoption; it was published on 29 December 2026 (Regulation (EU) 2026/2835): under 1,000 employees, a record only for high-risk processing. Digital Omnibus: EU governments agreed their position on 21 October 2026."
category: "gdpr"
article_type: "pillar"
keywords: ["GDPR for small business", "GDPR compliance checklist", "GDPR for non-EU companies", "UK GDPR", "GDPR record of processing activities", "GDPR guide 2026"]
summary: "GDPR applies to every business, whatever its size, that is established in the EU or that sells to or tracks people there; the UK and Switzerland have their own versions. For a small team it comes down to a short list: map your data, fix your cookie banner, privacy policy and legal notice, sign processor contracts, answer requests within one month and report breaches that put people at risk within 72 hours."
cover: "gdpr-guide"
cover_alt: "The article title in white on a ribbed-glass panel over a photo of a cookie consent banner with Refuse all and Accept all buttons of the same size"
related: ["gdpr-outside-eu", "cookie-banner-rules", "privacy-policy-guide", "gdpr-data-processing-agreement", "gdpr-fines-small-business"]
services: ["websites"]
faq:
  - q: "Does GDPR apply to sole traders and freelancers?"
    a: "Yes, as soon as they handle personal data for their business, such as a client list or invoices. The only exemption is for purely personal or household activity (Article 2(2)(c)), like a private address book."
  - q: "Does GDPR cover B2B contact details?"
    a: "Yes, when the details identify a person, such as jane.smith@company.com or a named contact in your CRM. Data about a limited company itself, such as its registration number, is not personal data, and the CNIL treats generic addresses like contact@ as details of the company rather than of a person."
  - q: "Does GDPR apply to paper files?"
    a: "Yes, when they form part of a filing system, such as client folders sorted by name (Article 2(1)). Loose notes fall outside it, but a paper archive needs the same care as a database: locked away, kept only as long as needed, then shredded."
  - q: "Do I need to register with the CNIL or the ICO?"
    a: "Not with the CNIL: most prior declarations ended on 25 May 2018 and were replaced by your own record of processing; a few formalities remain, such as sending the CNIL your DPO's details if you appoint one (Article 37(7)). The UK is different: organisations that process personal data must pay the ICO a yearly data protection fee unless they are exempt."
  - q: "Which regulator deals with my business?"
    a: "The authority of the EU country where you are established, such as the CNIL in France; with offices in several EU countries, usually the one where your headquarters is (the one-stop shop). A business outside the EU with only a representative can be dealt with by the authority of every country where its customers are. In the UK it is the ICO, in Switzerland the FDPIC."
---

GDPR, the EU's data protection law, applies to small teams as it applies to large groups: a freelancer with a client list, a three-person agency and a shop with one employee all process personal data. It also reaches well beyond Europe. A company in London, Geneva, Montreal or Casablanca that sells to people in the EU, or tracks them with advertising cookies, has to follow it too.

For most small teams, compliance is a short list of concrete jobs rather than a legal project: know what data you hold and why, fix the legal pages of your website, sign the right contracts, answer people on time and react properly when something leaks.

Each section below answers one question and links to the article in my GDPR & privacy series that covers it in full.

## Does GDPR apply to your business?

Size does not matter; where you are and whom you serve do. Article 3 sets two tests, establishment and targeting, which cover three situations:

1. You are established in the EU: an office, a branch or a stable local team, whatever its size, and wherever your servers are.
2. You offer goods or services to people in the EU from outside it, paid or free. A website people in the EU can merely open is not enough; prices in euros, delivery to EU countries or ads aimed at them are the signs that count.
3. You monitor the behaviour of people in the EU, for example with advertising cookies or retargeting.

A company outside the EU is usually caught by the targeting test, situations 2 and 3: {{< a key="gdpr-outside-eu" >}}my guide to the two tests{{< /a >}} works through both with six examples.

### The UK and Switzerland have their own versions

Since Brexit, the UK applies the UK GDPR, a near copy of the EU text, together with the Data Protection Act 2018 and PECR, the rules on cookies and marketing emails. It uses the same tests for companies outside the UK, so a French company selling to UK customers answers to both laws. Data still flows freely from the EU to the UK: the EU renewed its adequacy decisions for the UK in December 2025, until 27 December 2031.

Switzerland has its own law, the revised Federal Act on Data Protection (FADP), in force since 1 September 2023. It applies to anything that has an effect in Switzerland, even when it starts abroad, which is broader wording than the GDPR's.

### Your home country's law still applies

The GDPR adds to your local rules; it does not replace them. A Moroccan company selling to customers in France answers to Morocco's Law 09-08 and its regulator, the CNDP, at home, and to the GDPR for its French customers. The same goes for a Canadian, American or Tunisian business under its own law.

### Find your path

| Your situation | What applies | Read first |
|---|---|---|
| EU business serving EU customers | GDPR, plus your country's cookie and marketing rules | Step 1 below |
| UK business with customers in the UK only | UK GDPR, the Data Protection Act 2018 and PECR | Step 1 below, then {{< a key="uk-gdpr-data-use-access-act" >}}what the 2025 Act changed{{< /a >}} |
| EU business with customers in the UK | GDPR, plus UK GDPR for UK customers, usually with a UK representative | {{< a key="gdpr-eu-representative" >}}the UK representative rule{{< /a >}}, then {{< a key="uk-gdpr-data-use-access-act" >}}UK GDPR after the 2025 Act{{< /a >}} |
| Business in the UK, Switzerland, the US, Canada or North Africa with customers or users in the EU | Your own law, plus the GDPR for them, usually with an EU representative | {{< a key="gdpr-outside-eu" >}}the two tests{{< /a >}}, then {{< a key="gdpr-eu-representative" >}}the EU representative{{< /a >}} |
| Supplier handling personal data for EU clients | A processing contract (Article 28); outside the EU, transfer clauses too | {{< a key="gdpr-data-processing-agreement" >}}data processing agreements{{< /a >}} |

## The seven principles and six legal bases, in plain words

Everything else in the GDPR follows from the seven principles of Article 5:

- Lawfulness, fairness and transparency: a legal basis for each use, and people told what you do.
- Purpose limitation: data collected for one purpose is not reused for an unrelated one; a quote request is not a mailing list.
- Data minimisation: only what the purpose needs.
- Accuracy: errors corrected, records kept up to date.
- Storage limitation: data deleted or anonymised when the purpose ends.
- Integrity and confidentiality: protection against loss, theft and leaks.
- Accountability: you can prove all of the above, which is why the paperwork matters.

Article 6 then lists six legal bases. Every use of personal data needs one, chosen before you start and named in your privacy policy:

| Legal basis | A small-team example |
|---|---|
| Contract | Delivering an order, running a client project |
| Legal obligation | Keeping invoices for the tax authorities |
| Legitimate interests | B2B prospecting, a CRM of business contacts, fraud prevention, after a written balancing test |
| Consent | A newsletter sent to individuals, advertising cookies |
| Vital interests | Protecting someone's life in an emergency |
| Public task | Public bodies; almost never a private business |

Consent is the basis people think of first, but for a small team it is usually the narrowest: most client data rests on the contract, the law or legitimate interests. In the UK, the Data (Use and Access) Act 2025 added "recognised legitimate interests", a short list of purposes that skip the balancing test.

## Step 1: map your data in a record of processing

Every other step depends on knowing what you hold. Article 30 asks for a **record of processing activities**: one line per activity (client management, invoicing, newsletter, recruitment, website forms) with its purpose, the people and data concerned, who receives the data, whether it leaves the EU, how long you keep it and how you protect it.

Organisations with fewer than 250 employees are exempt only for processing that is occasional, unlikely to put anyone at risk and free of sensitive or criminal-offence data (this is changing: see the note on Omnibus IV below). Managing clients and invoices is not occasional, so in practice most small teams keep a record, even a short one. The CNIL has published a simplified template in French, the ICO offers two basic templates on its page on [documenting processing activities](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/documentation/how-do-we-document-our-processing-activities/), and a spreadsheet does the job as well.

Note your role on each line. You are the controller when you decide why and how data is used (your own client list), and a processor when you handle it on someone else's instructions (an agency running a client's newsletter). The role decides which contracts you need in step 3.

An EU simplification package proposed in May 2025, "Omnibus IV" (procedure 2025/0130(COD), not the Digital Omnibus below), widens the 250-employee exemption: the Commission had proposed a threshold of 750 employees and a record only for high-risk processing. It was adopted as Regulation (EU) 2026/2835, published in the Official Journal on 29 December 2026: organisations with fewer than 1,000 employees will only need a record of processing that is likely to result in a high risk. It enters into force on 18 January 2027, the twentieth day after publication; until then the 250 rule applies.

## Step 2: fix your cookie banner, privacy policy and legal notice

Start with the cookie banner. In the EU, any cookie or tracker that is not strictly necessary needs the visitor's consent before it is set, and **refusing must be as easy as accepting**. France's CNIL expects a "Refuse all" button as visible as "Accept all"; in January 2022 it announced fines of €150 million on Google and €60 million on Facebook because refusing cookies was harder than accepting them. In the UK, since February 2026, analytics used only for statistics can run without consent if you explain it and offer an easy way to object; advertising cookies still need consent. The rules are in {{< a key="cookie-banner-rules" >}}what cookie banners must do in 2026{{< /a >}}, and the set-up on Squarespace, Wix and WordPress, with Google's Consent Mode v2, in {{< a key="cookie-banner-setup" >}}my cookie banner tutorial{{< /a >}}.

Next comes the privacy policy. Articles 13 and 14 list what people must be told: who you are, why you collect their data and on which legal basis, who receives it (your tools included), how long you keep it and what rights they have, including the right to complain to a regulator. {{< a key="privacy-policy-guide" >}}What a privacy policy must say{{< /a >}} takes it section by section, starting from your real tools rather than a copied template.

Then the legal notice. It is not a GDPR requirement, but it belongs on the same to-do list: a business website must say who runs it. France asks for the most, on a page called the mentions légales, and {{< a key="website-legal-notice" >}}website legal notice requirements{{< /a >}} covers France, the rest of the EU and the UK.

If you publish a mobile app, the stores add their own declarations: {{< a key="app-privacy-labels" >}}Apple's privacy labels and Google Play's Data safety form{{< /a >}} describe your data, but your advertising SDKs, and most analytics SDKs, still need consent before they read or store anything on the phone.

The banner and these pages are part of {{< a page="/services/websites" >}}the websites I build{{< /a >}}, if you would rather hand that side over.

## Step 3: sign processor contracts and check where data goes

Almost every tool you use handles personal data for you: email, CRM, accounting software, website host, newsletter tool, and the freelancer who updates your site. Each one is a processor, and Article 28 requires a contract with it that covers, among other things, your instructions, security, sub-processors and deletion at the end. Large providers build this data processing agreement into their terms. For smaller suppliers, the EU's free standard clauses (Commission Implementing Decision 2021/915) are a ready-made starting point.

It works the other way round too. When I build an automation that needs access to a client's mailbox, I handle their data on their behalf, which is exactly the relationship Article 28 is written for. {{< a key="gdpr-data-processing-agreement" >}}When you need a data processing agreement{{< /a >}} covers both sides.

Then check where the data goes. Personal data can leave the EU only on a legal footing set by Chapter V of the GDPR: an adequacy decision for the destination, which the UK, Switzerland and Canada (for businesses covered by PIPEDA, its federal private-sector law) have, or safeguards such as the standard contractual clauses. For US tools, the EU-US Data Privacy Framework has applied since 10 July 2023 to companies listed as active on dataprivacyframework.gov. As of 19 October 2026, an appeal against it is pending before the EU Court of Justice, so keep the clauses in your providers' agreements as a fallback; {{< a key="gdpr-us-tools-data-transfers" >}}using Google, Microsoft and Mailchimp under GDPR{{< /a >}} explains how.

The same rules reach suppliers outside the EU. A call centre in Morocco or a developer in Tunisia working on a French client's customer data is that client's processor, and since neither country has an adequacy decision, the transfer usually rests on the standard contractual clauses, signed alongside the processing contract.

## Step 4: answer people's requests within one month

People have rights over their data: access, rectification, erasure, restriction, portability, objection and protection from purely automated decisions (Articles 15 to 22). Article 12 gives you **one month** to answer, extendable by two further months for complex or numerous requests if you tell the person within the first month. The best known is the subject access request, which often arrives in the middle of a dispute with a customer or a former employee: {{< a key="gdpr-subject-access-request" >}}how to answer a subject access request{{< /a >}} walks you through it.

Two rules small teams often miss. An objection to direct marketing is absolute (Article 21(3)), so the address goes on a suppression list at once. And in the UK, since 19 June 2026, you must accept data protection complaints yourself, for example through an online form, and acknowledge them within 30 days.

## Step 5: secure the data and know the 72-hour rule

Article 32 asks for security appropriate to the risk. For a small team, that mostly means a few habits: a password manager and two-factor authentication on every account, backups you have restored at least once, updated devices, and access removed the day someone leaves. My {{< a key="cybersecurity-guide" >}}cybersecurity guide{{< /a >}} covers them in order, with a one-page plan for the first hour of an incident.

If personal data is lost, stolen, leaked or locked by ransomware, Article 33 gives you **72 hours** from the moment you become aware of it to notify your regulator (the CNIL, the ICO or the authority of your EU country), unless the breach is unlikely to put anyone at risk. When the risk to people is high, you tell them as well (Article 34), and every breach, notified or not, goes into an internal record. Two of my clients called me in an emergency after their old website had been hacked; when a hacked site holds form messages or customer accounts, that 72-hour clock may already be running. {{< a key="gdpr-data-breach" >}}What to do in the first 72 hours{{< /a >}} gives the steps.

## Step 6: set retention periods for your CRM

The GDPR sets no fixed periods: you keep personal data as long as its purpose requires, and you must be able to justify the period you chose. Regulators give benchmarks. In France, the CNIL's reference is three years from collection or from the last contact coming from a prospect, and three years after the end of a client relationship for marketing, while invoices are kept ten years under the Commercial Code. In the UK you set your own periods, anchored on rules such as HMRC's six years for company records.

Write your periods in a short table, then set your CRM and mailbox to delete or archive on schedule; {{< a key="gdpr-data-retention-crm" >}}GDPR retention periods for your CRM{{< /a >}} gives the periods to start from.

## Step 7: email marketing, cold emailing and AI tools

Newsletters to individuals need consent in the EU and the UK: a box they tick or a form they submit themselves, recorded with the date and the wording shown. The soft opt-in lets you email existing customers about your own similar products, if they could refuse when you collected their address and can opt out in every email. Double opt-in is not required by the GDPR, but it is the best proof of consent you can keep: see {{< a key="newsletter-consent-gdpr" >}}newsletter consent explained{{< /a >}}.

B2B prospecting brings up an objection I hear from clients: that cold emailing is illegal. In B2B it is not, as long as you follow the rules of the country you send to. In France, you can email professionals without prior consent when the message relates to their job, they are told how their address will be used and they can object simply and for free. In the UK, PECR lets you email limited companies and LLPs without consent, but sole traders and partnerships outside Scotland need it. In both, when the address names a person, the GDPR adds a documented legitimate interest, privacy information in the first email at the latest and opt-outs honoured at once. {{< a key="cold-email-gdpr-uk-france" >}}My cold email compliance checklist{{< /a >}} goes through each point.

One newer rule: in a recommendation published in April 2026, the CNIL treats open-tracking pixels in marketing emails like cookies, so they need the recipient's consent, B2B included, apart from narrow exemptions.

AI assistants are the newest place where client data ends up. Anonymised text is fine in any ChatGPT plan with training switched off; clients' names, emails and other personal data belong only on a business plan or the API, under a data processing agreement, and health data, ID numbers, bank details and passwords stay out altogether. Details in {{< a key="chatgpt-gdpr-client-data" >}}ChatGPT and GDPR{{< /a >}}.

## Do you need a DPO or a representative?

Under the GDPR, a data protection officer (DPO) is mandatory in three cases only (Article 37), though national law can add others: public bodies, organisations whose core activity involves regular and systematic monitoring of people on a large scale, and organisations whose core activity is large-scale processing of sensitive data, such as health data, or of data on criminal convictions. A small team rarely qualifies: Recital 91 says an individual doctor or lawyer handling patients' or clients' data is not processing on a large scale. If you appoint a DPO voluntarily, the same rules on independence apply, so a named "privacy contact" is often the simpler choice.

A representative is a different role (Article 27). A business with no establishment in the EU that sells to or monitors people there must designate one in writing, in an EU country where those people are, unless its processing is occasional, low-risk and free of large-scale sensitive data. The Dutch regulator fined Locatefamily.com €525,000 for not having one, in a decision announced in May 2021. The UK GDPR has the same rule for companies outside the UK, EU businesses included, and as of 19 October 2026 the 2025 Act has not removed it. Switzerland asks for one only when processing data on people there is large-scale, regular and high-risk at once. {{< a key="gdpr-eu-representative" >}}Who needs an EU representative, and how to appoint one{{< /a >}} has the details.

## What a GDPR fine really looks like for a small team

The figures in headlines are **ceilings**: up to €10 million or 2% of worldwide annual turnover for some breaches and €20 million or 4% for the most serious (Article 83), whichever is higher, and £17.5 million or 4% under the UK GDPR. Regulators scale fines to the size and finances of the business.

Since 2022, France's CNIL has handled simple cases through a simplified procedure capped at €20,000, and these decisions are not published; in 2025, 67 of its 83 sanctions went through it. Published cases against small organisations include €3,000 for a doctor in private practice and €20,000 for a translation company with nine employees. In the UK, a pharmacy's £275,000 fine was cut to £92,000 on appeal. Each case started with a complaint, an inspection or a report from another authority.

For a small team, a complaint more often ends in a formal notice to comply than in a fine. {{< a key="gdpr-fines-small-business" >}}What a small-team business really risks{{< /a >}} goes through the cases.

## What is changing: the Digital Omnibus and the UK's 2025 Act

In the EU, the Digital Omnibus is a European Commission proposal of 19 November 2025 that would amend the GDPR and the cookie rules: a narrower test of what counts as personal data, cookie refusal in one click, legitimate interest as a basis for developing AI, and breach notification within 96 hours, only when the risk is high. It is still a proposal: EU governments agreed their negotiating position on 21 October 2026, and the European Parliament is still at committee stage. Until it is adopted, today's rules apply, the 72-hour deadline included. {{< a key="digital-omnibus-gdpr" >}}What the Digital Omnibus could change{{< /a >}} follows it.

In the UK, the Data (Use and Access) Act 2025 amends the UK GDPR, the Data Protection Act 2018 and PECR rather than replacing them. Most of its data protection changes have applied since 5 February 2026, including the analytics exemption and PECR fines of up to £17.5 million or 4% of worldwide turnover; the complaints duty followed on 19 June 2026. On 30 September 2026, the ICO became the Information Commission, though it is still known as the ICO. {{< a key="uk-gdpr-data-use-access-act" >}}What changed in UK GDPR{{< /a >}} lists the rest.

## Where to start this month, and when to call a lawyer

If you do nothing else this month, do these seven things, in this order:

1. List your processing activities and your tools in a spreadsheet (step 1).
2. Open your website in a private window: nothing but essential cookies should load before you choose, and "Refuse all" should be as easy as "Accept all" (step 2).
3. Bring your privacy policy and legal notice in line with that list (step 2).
4. Check that each tool's data processing agreement is in place, and have your freelancers sign one (step 3).
5. Write a one-page procedure for access requests and breaches: who does what, and the deadlines (steps 4 and 5).
6. Set retention periods and the matching clean-up in your CRM (step 6).
7. Review your marketing lists: consent for individuals, opt-outs honoured for everyone (step 7).

For the official version, the EDPB's [SME data protection guide](https://www.edpb.europa.eu/sme-data-protection-guide/be-compliant_en) covers the same ground for EU businesses, and [the GDPR itself on EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj) settles any doubt about an article.

This guide explains the rules and the official guidance; it is not legal advice. A lawyer or a DPO is worth paying for when you handle health or other sensitive data, monitor people on a large scale, sell a product built on personal data, receive a letter from a regulator or a claim from a customer, or suffer a serious breach, ideally alongside a certified incident response provider for the technical side.
