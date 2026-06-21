# Implementation Plan - AV Fitness Hub Redesign & Membership Update

This plan outlines the changes to apply the new logo's visual identity across all website pages and update the membership plans based on the new pricing flyer.

## User Review Required

> [!IMPORTANT]
> The new visual identity shifts the website color palette from the current olive-green (`#d9ef00`) to a premium fiery orange-red (`#FF5722`) and gold-yellow (`#FFC107`) scheme inspired directly by the logo.
>
> All pricing tiers (Basic, Pro, Elite) will be replaced with the exact Male, Female, and Couple packages from the flyer, alongside details for Personal Training, Diet Plans, and Gym/Ladies Batch timings.

## Proposed Changes

We will modify 4 HTML files to align with the new design:
1. `index.html` (Main website)
2. `privacy.html` (Privacy Policy page)
3. `terms.html` (Terms of Service page)
4. `cookies.html` (Cookie Policy page)

---

### Core Design System Updates

We will adjust the Tailwind configuration in all 4 HTML files:
- **`primary-fixed`** (Main Accent): Change from `#d9ef00` (lime) to `#FF5722` (Fiery Orange-Red).
- **`primary-container`** (Highlights): Change to `#FFC107` (Bright Gold-Yellow).
- **`background`**: Set to `#0A0A0A` (Deep pure black).
- **`surface`**: Set to `#121212` (Sleek dark gray).
- **`on-surface-variant`**: Set to `#A5A5A5` (Neutral text gray) for clean readability.
- **`on-background` / `on-surface`**: Set to `#F5F5F5` (Off-white).
- **`glow-hover` CSS shadow**: Change from yellow glow to orange-red glow (`rgba(255, 87, 34, 0.35)`).

---

### Logo Integration

We will display the newly uploaded `images/logo.jpg` everywhere:
- **Favicon**: Add `<link rel="icon" type="image/jpeg" href="images/logo.jpg">` in the `<head>` of all pages.
- **Header**: Add the logo image next to the "AV FITNESS HUB" text in the top navigation bar.
- **Mobile Menu**: Add a centered logo at the top of the mobile navigation overlay.
- **Footer**: Add a centered logo above the copyright and brand title.

---

### Membership Section Redesign (`index.html`)

We will replace the placeholder pricing plans with a highly responsive, modern comparison layout containing:
1. **Interactive Plan Cards**:
   - **Male Package**: 1 Month (₹1,100), 3 Month (₹3,000), 6 Month (₹4,200), 1 Year (₹6,000).
   - **Female Package**: 1 Month (₹1,100), 3 Month (₹3,000), 6 Month (₹3,800), 1 Year (₹5,000).
   - **Couple Package**: 6 Month (₹7,000), 1 Year (₹9,000). *(1 Month & 3 Month labeled as "N/A" with a styling that emphasizes commitment)*.
2. **Special Package Benefits**:
   - **Yearly Package Special**: A highlighted badge detailing the **"FREE DIET PLAN"** included in any 1-Year subscription.
3. **Add-on Services Grid**:
   - **Personal Training**: ₹5,999 / Month (Alternate Days).
   - **Diet Plan**: ₹1,200 / Month.
4. **Batch & Gym Timings Info**:
   - **Gym Timings**: 5:30 AM to 10:00 PM (Sunday Off)
   - **Ladies Batch slots**: Morning (09:30 AM to 12:00 PM) and Evening (04:00 PM to 07:00 PM) shown inside a beautiful, high-contrast dark card.
5. **Updated Contact Info**:
   - Explicitly update contact text to show both active numbers: `83900 09197` and `83900 19397`.

---

### File Modifications

#### [MODIFY] [index.html](file:///d:/Projects/websites/AV%20FITNESS%20HUB/index.html)
- Update Tailwind color extensions in `<script id="tailwind-config">`.
- Update `.glow-hover` shadow to use orange colors.
- Add favicon link in `<head>`.
- Add logo image in navbar, mobile menu overlay, and footer.
- Rewrite `#pricing` section to include the Male/Female/Couple pricing tabs/cards, Add-on services, and timings.
- Update contact numbers in the Contact section and Mobile CTA bar to ensure they align with the flyer.

#### [MODIFY] [privacy.html](file:///d:/Projects/websites/AV%20FITNESS%20HUB/privacy.html)
- Update Tailwind color extensions in `<script id="tailwind-config">`.
- Add favicon link in `<head>`.
- Add logo image next to brand name in navbar and footer.
- Update colors of primary accents to orange.
- Update pricing description text in section 3 if applicable (not present in privacy, but let's double check if pricing is mentioned. Ah, terms of service mentions it).

#### [MODIFY] [terms.html](file:///d:/Projects/websites/AV%20FITNESS%20HUB/terms.html)
- Update Tailwind color config.
- Add favicon link in `<head>`.
- Add logo image next to brand name in navbar and footer.
- Update Section 3 (Membership Plans & Fees) to accurately describe the new Male/Female/Couple pricing tiers instead of the old Basic/Pro/Elite tiers.

#### [MODIFY] [cookies.html](file:///d:/Projects/websites/AV%20FITNESS%20HUB/cookies.html)
- Update Tailwind color config.
- Add favicon link in `<head>`.
- Add logo image next to brand name in navbar and footer.

---

## Verification Plan

### Manual Verification
- Launch the browser subagent or review pages locally to check that:
  - The logo displays correctly and is clean.
  - The colors look professional and align with the red-orange and yellow colors of the logo.
  - The layout of the pricing grid, timings, and custom packages is fully responsive (works on mobile and desktop).
  - All page links (privacy, terms, cookies) load properly with the new logo and orange theme.
