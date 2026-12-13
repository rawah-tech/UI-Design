# UI-Design — Loyal Landing Page and Registration Mockups

A set of **static HTML, CSS, JavaScript, and Bootstrap** pages exploring a customer-loyalty service called **Loyal**. The repository focuses on layout, branding, sign-in/onboarding screens, and a multi-step progress-form concept.

This is a **frontend design prototype**, not a complete working customer loyalty platform.

## Explore the pages

| File | What it shows |
| --- | --- |
| [`index.html`](index.html) | Loyal marketing landing page with features, service descriptions, and contact sections |
| [`login.html`](login.html) | Sign-in screen mockup |
| [`StepOne.html`](StepOne.html) | Business-account creation step |
| [`StepTwo.html`](StepTwo.html) | Second onboarding step, with visual choices and QR-code assets |
| [`StepThree.html`](StepThree.html) | Third onboarding step |
| [`StepFour.html`](StepFour.html) | Fourth onboarding step |
| [`choose.html`](choose.html) | Selection screen for onboarding |
| [`progressbar.html`](progressbar.html) | Experimental multi-step progress form |

`clean.html` is an unfinished HTML/JSX-like contact-section fragment; it is not a complete standalone page.

## Run locally

No package manager, build process, or database is required. Clone the repository and run a simple static HTTP server from its root:

```bash
python -m http.server 8000
```

Then open **http://localhost:8000/index.html**, or append one of the filenames above to examine another page. You can also open an HTML file directly in a browser, but a local server is preferable for consistent asset loading.

The pages reference local images/styles under `assets/` and some external Bootstrap and jQuery CDN resources. An internet connection may be required for those third-party styles/scripts.

## Structure

```text
index.html, login.html             Landing page and login mockup
StepOne.html … StepFour.html      Four onboarding screens
choose.html, progressbar.html     Selection and progress-form examples
clean.html                        Incomplete contact-section fragment
assets/
  css/                            Component/page styles
  js/                             Additional onboarding behavior
  icons/                          UI icons
  logo.png and image assets       Branding and illustrations
style.css, prog.css               Progress-form styles
script.js, prog.js                Progress-form experiments
```

## What is and isn't implemented

- **Implemented:** responsive layout experiments, static content, visual onboarding screens, local assets, and some client-side interactions.
- **Not implemented:** a backend API, real account registration/sign-in, persistent form data, a database, payments, or a functional loyalty-card service.
- Some forms include placeholder handlers and inherited JSX-style attributes such as `onSubmit={submitHandler}`, which are **not functional in plain HTML**. Do not submit real user information.
- Some older code relies on jQuery and remotely hosted Bootstrap; the repository has no automated accessibility/browser tests.

## Suggested next improvements

Convert the onboarding steps into one consistent routed flow, replace unfinished form handlers with proper validated JavaScript, ensure keyboard navigation and accessible form labels, and add screenshots and a hosted static demo once the pages have been verified across browsers.

**Project type:** educational UI/design portfolio exercise. No production deployment is implied.
