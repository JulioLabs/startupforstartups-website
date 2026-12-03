---
title: "How to Add a Contact Form to Your Website"
description: "Add a contact form to any website in minutes, with no code to write: WordPress, Squarespace, Shopify, Webflow or plain HTML. Unlimited submissions, your own styling, email alerts and Slack webhooks."
date: 2026-12-03
draft: false
layout: "landing"
canonical: "https://presencewave.com/how-to-add-contact-form-to-website/"
keywords: ["how to add contact form to website", "add contact form to website", "contact form for website", "embed contact form", "add contact form to wordpress", "add contact form to squarespace", "add contact form to shopify", "add contact form to webflow", "html contact form", "contact form to slack", "contact form webhook", "unlimited contact form submissions"]
---

<!-- Hero -->
<section class="rp-hero">
<div class="container">

<div class="rp-eyebrow">Guide</div>
<h1 class="rp-h1">How to add a contact form<br>to your website.</h1>

<p class="rp-lead">
Create the form, copy two short snippets and paste them into your site. No code to write, it works with the website you already have, and it takes about five minutes.
</p>

<div class="rp-hero-actions">
<a href="https://app.presencewave.com/login" class="rp-btn rp-btn-primary">Create my contact form</a>
<a href="#steps" class="rp-btn rp-btn-secondary">See the steps</a>
</div>

<div class="rp-small-note">30 days free. No credit card needed.</div>

<!-- Product preview mock -->
<div class="rp-preview">
<div class="rp-preview-browser">
<div class="rp-preview-bar">● ● ● &nbsp;&nbsp; yourbusiness.com/contact</div>
<div class="rp-preview-body">
<h3>Get in touch</h3>
<p>Questions, quotes or bookings: send us a message and we'll reply today.</p>
<div class="rp-preview-form">
<strong>Contact us</strong>
<div class="rp-preview-field"></div>
<div class="rp-preview-field"></div>
<div class="rp-preview-field"></div>
<div class="rp-btn rp-btn-primary">Send message</div>
</div>
</div>
</div>
</div>

</div>
</section>

<!-- Quick answer -->
<section class="rp-journey" id="steps">
<div class="container">

<div class="rp-eyebrow">The quick answer</div>
<h2 class="rp-h2">Four steps.<br>No code to write.</h2>
<p class="rp-lead">You build the form in PresenceWave and paste it into your site once. After that, every change you make in the dashboard shows on your website straight away.</p>

<div class="rp-journey-grid">

<div class="rp-journey-card">
<div class="rp-step">01</div>
<h3>Connect your domain</h3>
<p>Sign up and add the domain your website uses, such as <code>yourbusiness.com</code>. The form only appears on your own domain.</p>
</div>

<div class="rp-journey-card">
<div class="rp-step">02</div>
<h3>Create the form</h3>
<p>Click <strong>Create</strong>, pick <strong>Contact Form</strong>, write the heading and button text and choose a theme. Then set your colors and fonts.</p>
</div>

<div class="rp-journey-card">
<div class="rp-step">03</div>
<h3>Add the head code</h3>
<p>Paste the head code into your site's <code>&lt;head&gt;</code> once. It loads every PresenceWave widget on that domain.</p>
</div>

<div class="rp-journey-card">
<div class="rp-step">04</div>
<h3>Add the form code</h3>
<p>Paste the one-line form code where the form should appear, such as your contact page. Done.</p>
</div>

</div>
</div>
</section>

<!-- The code -->
<section class="cf-section">
<div class="container">

<div class="rp-eyebrow">What you paste</div>
<h2 class="rp-h2">Two snippets.<br>Copy them from your dashboard.</h2>
<p class="rp-lead">Open your form under <strong>Widgets</strong> and use the copy buttons in its <strong>Embed Code</strong> section: they already contain your own IDs.</p>

<div class="cf-code">
<div class="cf-code-label">Head code: once per site, inside <code>&lt;head&gt;</code></div>
<pre><code>&lt;script&gt;
  window.SFSConfig = {
    clientId: 'your domain ID'
  };
&lt;/script&gt;
&lt;script src="https://app.presencewave.com/loader/loader.js" async&gt;&lt;/script&gt;</code></pre>

<div class="cf-code-label">Form code: where the form should appear</div>
<pre><code>&lt;div data-widget="CONTACT_FORM" data-widget-id="your widget ID"&gt;&lt;/div&gt;</code></pre>
</div>

<p class="cf-note">Adding more widgets later, such as a banner or a survey? The head code is already there, so you only paste each new widget's one-line code.</p>

</div>
</section>

<!-- Platform guides -->
<section class="pr-faq" id="platforms">
<div class="container">

<div class="rp-eyebrow">Step by step</div>
<h2 class="rp-h2">Where to paste it<br>on your website builder.</h2>
<p class="rp-lead">Every builder has a place for site-wide header code and a block for custom HTML on a page. Here's where to find them.</p>

<div class="pr-faq-list">

<details class="pr-faq-item">
<summary>How do I add a contact form to a WordPress site?</summary>
<p><strong>Head code:</strong> use a header and footer code plugin such as WPCode, or your theme's own header scripts setting, and paste the head code into the header section for the whole site.</p>
<p><strong>Form code:</strong> edit your contact page, add a <strong>Custom HTML</strong> block where the form should go and paste the form code into it. Update the page.</p>
</details>

<details class="pr-faq-item">
<summary>How do I add a contact form to a Squarespace site?</summary>
<p><strong>Head code:</strong> go to <strong>Settings</strong>, then <strong>Developer Tools</strong> (or <strong>Advanced</strong>), then <strong>Code Injection</strong>, and paste the head code into the <strong>Header</strong> box. Code injection is included on Squarespace's Core plan and above.</p>
<p><strong>Form code:</strong> edit your contact page, add a <strong>Code</strong> block where the form should go and paste the form code into it. Save.</p>
</details>

<details class="pr-faq-item">
<summary>How do I add a contact form to a Shopify store?</summary>
<p><strong>Head code:</strong> in <strong>Online Store</strong>, open <strong>Themes</strong>, click the three dots next to your theme and choose <strong>Edit code</strong>. Open <code>theme.liquid</code> and paste the head code just before <code>&lt;/head&gt;</code>. Save.</p>
<p><strong>Form code:</strong> customize your contact page, add a <strong>Custom Liquid</strong> section (or a Custom HTML block, depending on your theme) and paste the form code into it. Save.</p>
</details>

<details class="pr-faq-item">
<summary>How do I add a contact form to a Webflow site?</summary>
<p><strong>Head code:</strong> open <strong>Site settings</strong>, then <strong>Custom code</strong>, paste the head code into <strong>Head code</strong> and save. Custom code needs a paid Webflow site plan.</p>
<p><strong>Form code:</strong> in the Designer, drag a <strong>Code Embed</strong> element onto your contact page, paste the form code into it and publish the site.</p>
</details>

<details class="pr-faq-item">
<summary>How do I add a contact form to a plain HTML website?</summary>
<p><strong>Head code:</strong> paste it into every page, just before <code>&lt;/head&gt;</code>. If your pages share a header template or include, paste it there once.</p>
<p><strong>Form code:</strong> paste it into your contact page's HTML where the form should go, then upload the page.</p>
</details>

<details class="pr-faq-item">
<summary>My website builder isn't listed. What do I look for?</summary>
<p>Look for a setting to add code to the site header, often called "custom code", "code injection" or "header scripts", for the head code. For the form code, use the builder's "HTML", "embed" or "custom code" block on the page. The form needs to sit directly on your page, so avoid blocks that wrap code in a separate frame.</p>
</details>

</div>
</div>
</section>

<!-- Why this contact form -->
<section class="rp-kit">
<div class="container">

<div class="rp-eyebrow">More than a form</div>
<h2 class="rp-h2">A contact form that<br>works as hard as you do.</h2>
<p class="rp-lead">Every message reaches you, the form looks like part of your site, and you can send each message wherever your team already works.</p>

<div class="rp-kit-grid">

<div class="rp-kit-card">
<h3>♾️ Unlimited submissions</h3>
<p>There's no limit on how many messages a form can receive. A busy month never cuts your form off or costs you extra.</p>
</div>

<div class="rp-kit-card">
<h3>🎨 Fully customizable styling</h3>
<p>Pick a theme, then change the colors, fonts, heading, field labels, button text and success message so the form matches your brand.</p>
</div>

<div class="rp-kit-card">
<h3>📱 Great on every screen</h3>
<p>The form fits phones, tablets and desktops by itself, so visitors can reach you from whatever device they're on.</p>
</div>

<div class="rp-kit-card">
<h3>🔗 Webhooks to Slack and more</h3>
<p>Send every message to Slack, Zapier or your own system the moment it arrives. Slack messages come neatly formatted, with no setup beyond pasting the Slack webhook URL.</p>
</div>

<div class="rp-kit-card">
<h3>✉️ An email for every message</h3>
<p>Get an email as soon as someone writes, so no question or quote request sits unanswered.</p>
</div>

<div class="rp-kit-card">
<h3>🗂️ Every message saved</h3>
<p>Read, search and delete messages in your dashboard, see which page each one was sent from, and export them all as a spreadsheet.</p>
</div>

</div>
</div>
</section>

<!-- Need more fields -->
<section class="sc-chapter sc-alt">
<div class="container">
<div class="sc-copy">
<div class="rp-eyebrow">Need more than name, email and message?</div>
<h2 class="rp-h2">Build a form with your own fields.</h2>
<p>Quote requests, bookings, sign-ups: add text fields, dropdowns, checkboxes and radio buttons to a custom form, and embed it exactly the same way. The same unlimited submissions, styling, email alerts and webhooks apply.</p>
<a href="/lead-generation-forms/" class="rp-btn rp-btn-secondary">See the form builder</a>
</div>
</div>
</section>

<!-- FAQ -->
<section class="faq">
<div class="container">
<div class="section-header">
<h2 class="section-title">Contact form questions</h2>
</div>
<div class="faq-grid">
<div class="faq-item">
<h3>Do I need to know how to code?</h3>
<p>No. You build and style the form in the PresenceWave dashboard, then copy and paste two snippets into your website builder. There's nothing to write or edit.</p>
</div>
<div class="faq-item">
<h3>Is there a limit on how many submissions my form can receive?</h3>
<p>No. A PresenceWave contact form can receive as many messages as your visitors send, with no monthly cap and no extra charges.</p>
</div>
<div class="faq-item">
<h3>Where do the messages go?</h3>
<p>Every message is saved in your dashboard under Submissions, and you get an email for each one. You can also send them to Slack, Zapier or your own system with a webhook, and export them all as a CSV file.</p>
</div>
<div class="faq-item">
<h3>Can I send contact form messages to Slack?</h3>
<p>Yes. Create an incoming webhook in Slack, add its URL as a webhook in your domain's settings in PresenceWave and choose contact form submissions. Each new message is posted to your Slack channel, formatted for Slack.</p>
</div>
<div class="faq-item">
<h3>Will the form match my website's design?</h3>
<p>Yes. Start from a theme, then change the colors, fonts and all of the form's text. The form also adapts to phones, tablets and desktops.</p>
</div>
<div class="faq-item">
<h3>Can I change the form after it's on my site?</h3>
<p>Yes. Changes you save in the dashboard show on your website straight away, without touching your site's code again.</p>
</div>
<div class="faq-item">
<h3>How much does it cost?</h3>
<p>PresenceWave is free for 30 days with no credit card needed. After that it's $29 a month or $199 a year per domain, which includes the contact form and every other PresenceWave tool.</p>
</div>
</div>
</div>
</section>

<!-- Final CTA -->
<section class="rp-final-cta">
<div class="container">

<h2 class="rp-h2">Your contact form,<br>live in five minutes.</h2>
<p class="rp-lead">Unlimited messages, your own design, an email for every message and webhooks to Slack. Start free and add it to your website today.</p>

<a href="https://app.presencewave.com/login" class="rp-btn rp-btn-primary">Create my contact form</a>

<div class="rp-small-note">30 days free. No credit card needed.</div>

</div>
</section>
