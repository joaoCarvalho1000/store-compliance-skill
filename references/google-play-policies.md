# Google Play Developer Program Policies Reference

Last updated: 2026-03-17
Sources:
- https://play.google/developer-content-policy/
- https://support.google.com/googleplay/android-developer/answer/9888379
- https://support.google.com/googleplay/android-developer/answer/9876821
- https://support.google.com/googleplay/android-developer/answer/10787469
- https://support.google.com/googleplay/android-developer/answer/10144311
- https://support.google.com/googleplay/android-developer/answer/9857753

---

## Restricted Content

### Child Endangerment
- No content that sexualizes minors
- No apps facilitating child exploitation
- Apps must report CSAM to appropriate authorities
- Strict rules for apps that interact with minors

### Inappropriate Content
- No hate speech, violence, or graphic content without appropriate ratings
- No apps promoting self-harm or suicide
- Terrorist content prohibited
- Sensitive events: no capitalizing on natural disasters, pandemics, etc.

### Age-Restricted Content
- Marijuana/cannabis apps: comply with local laws, geo-restrict
- Alcohol/tobacco: no sales to minors, comply with advertising restrictions
- Gambling: restricted to licensed operators in permitted jurisdictions

### Financial Services

Google does not allow apps that expose users to deceptive or harmful financial products and services. Financial products include those related to money/cryptocurrency management and personalized investment advice. Apps with financial features must complete a Financial features declaration form in Play Console.

**Prohibited:** Binary options trading apps.

#### Personal Loans
Defined as non-recurring lending to individual consumers (excludes mortgages, car loans, credit cards).

Requirements:
- App category must be "Finance"
- Disclose: minimum/maximum repayment period, maximum APR, total cost example, comprehensive privacy policy
- Cannot require repayment within 60 days or less
- Prohibited from accessing: contacts, photos, location, phone numbers, external storage
- Must establish connection between developer account and licensing documentation

**High APR Restriction (US Only):** Apps cannot offer personal loans with APR of 36% or higher. APR must comply with Truth in Lending Act (TILA).

#### Earned Wage Access (EWA)
Financial service providing access to already-earned wages.

Characteristics:
- Automatic payroll/autopay repayment
- No additional fees if payment fails
- Limited to current earnings only
- Minimal fees ($1–$5 per transaction or 1–5%)
- No credit bureau reporting

Requirements: Same disclosure obligations as personal loans.

#### Country-Specific Requirements
- **India:** Only RBI-registered Digital Lending Apps permitted
- **Indonesia:** Requires valid IT-Based Money Lending Services license
- **Philippines:** Requires SEC Registration and Certificate of Authority
- **Nigeria:** Digital Money Lenders need FCCPC approval letter
- **Kenya:** Must obtain Central Bank license
- **Pakistan:** One app per NBFC; requires SECP approval; short-term loans prohibited
- **Thailand:** Loans at 15%+ interest require Bank of Thailand or Ministry of Finance license

#### Data Access Restrictions for Financial Apps
Personal loan, EWA, and related apps prohibited from accessing:
- Read_external_storage / Write_external_storage
- Read_media_images / Read_media_videos
- Read_contacts
- Access_fine_location
- Read_phone_numbers
- Query_all_packages

### Blockchain-Based Content

Apps that incorporate blockchain technology, NFTs, or tokenized digital assets must comply with all Play policies. Additional requirements:

**General Requirements:**
- Must clearly disclose to users if app uses blockchain technology and how it affects the user experience
- All blockchain-based features must comply with the same policies as non-blockchain equivalents
- Cannot promote speculative trading of blockchain assets or present them as investment opportunities
- No misleading claims about token/NFT value, scarcity, or potential earnings

**NFTs and Tokenized Digital Assets:**
- NFT-gated content (content accessible only to NFT holders) must comply with all Play policies including content ratings
- Apps may allow users to view, buy, sell, and transfer NFTs
- Apps cannot encourage users to purchase NFTs as a financial investment
- NFT gambling (outcomes determined by chance with real-money value) follows gambling policies
- Apps displaying third-party NFT content must have content moderation

**Cryptocurrency Apps:**
- Must comply with Financial Services policies (see above)
- Must complete Financial Features Declaration in Play Console
- Cannot mine cryptocurrency on-device in ways that degrade device performance (Device Abuse policy)
- Must clearly disclose transaction fees, network fees, and any other costs
- Must not mislead users about the nature, risks, or returns of cryptocurrency holdings
- Wallet apps must clearly explain custodial vs non-custodial model to users
- Exchange/trading features require appropriate licensing documentation

**Prohibited:**
- Apps that promote pump-and-dump schemes or market manipulation
- Apps promising guaranteed returns on crypto investments
- On-device cryptocurrency mining that degrades device performance or battery life
- Apps that obscure the speculative nature of cryptocurrency trading

### AI-Generated Content
- Must clearly disclose AI-generated content where it could be mistaken for real
- AI features must not generate prohibited content
- User controls for AI interactions

### Real-Money Gambling, Games, and Contests
- Only in approved jurisdictions with valid licenses
- Must verify user age and location
- Must provide responsible gambling features
- Contests/tournaments with entry fees have specific requirements

### Illegal Activities
- No facilitating illegal activities
- No drug sales (except licensed pharmacies)
- No weapons sales

### User-Generated Content

Apps that allow users to create, upload, or share content with other users must implement:

**Required Moderation Features:**
- Content filtering or moderation system that reviews UGC before or after it is published
- In-app reporting mechanism for objectionable content, with timely response to reports
- Ability for users to block or mute other users
- Content removal capability for violations

**Required Disclosures:**
- Clear, published content policies / community guidelines visible to users within the app
- Published contact information for user support
- Terms of use that explain what content is prohibited

**Age-Appropriate Controls:**
- If app may be accessed by minors, age-appropriate content controls must be in place
- Apps with UGC that could include mature content must implement age verification or content gating

**Enforcement:**
- Must act on user reports within a reasonable timeframe
- Must have a process for escalating severe violations (illegal content, CSAM, threats)
- Repeat content policy violators must face consequences (warnings, bans)

### Health Content and Services
- Health claims must be evidence-based
- Clinical apps need appropriate certifications
- Clear disclaimers for wellness (non-medical) apps
- Cannot diagnose conditions without appropriate credentials

---

## Impersonation & Intellectual Property

### Impersonation
- Cannot mislead users about identity
- Cannot impersonate other apps, companies, or public figures
- Developer name must accurately represent identity

### Intellectual Property
- Respect trademarks, copyrights, patents
- No unauthorized use of others' content
- DMCA compliance required
- Respond to takedown notices promptly

---

## Privacy, Deception & Device Abuse

### User Data

#### Personal and Sensitive User Data
The policy defines sensitive information broadly: personally identifiable information, financial data, authentication credentials, contact information, device location, health data, SMS/call records, app inventory, and microphone/camera access.

For apps handling such data, developers must:
- Restrict collection and usage to functionality reasonably expected by users
- Employ secure transmission methods, particularly modern cryptography protocols
- Request runtime permissions before accessing permission-gated data
- Not sell personal and sensitive user data ("Sale" means exchange or transfer for monetary consideration)

#### Prominent Disclosure Requirements
When data collection may exceed user expectations (particularly background collection):

**In-app disclosure** must be:
- Displayed in normal app usage (not require navigation to menu/settings)
- Describe data types and usage purposes
- Format: "[App] collects [data type] to enable [feature], [scenario]"

**Consent and permissions** must be:
- Immediately preceded by in-app disclosure
- Require affirmative user action (not navigation away as implied consent)

#### Third-Party Code Requirements
- Developers must ensure SDKs and third-party code comply with policies
- Providers cannot sell personal or sensitive user data from the app
- Applies regardless of whether data transfers occur server-side or through embedded code

#### Data Safety Section (REQUIRED)
All developers with published apps must complete the Data Safety form:
- Must accurately declare ALL data collected
- Categories: location, personal info, financial data, health/fitness info, messages, photos/videos, audio, files, calendar, contacts, app activity, device identifiers
- Must declare: data collected, data shared with third parties, security practices (encryption), data deletion options
- Must be consistent with privacy policy
- Updated when data practices change

#### Privacy Policy (REQUIRED)
- Must be accessible from store listing AND within app
- Must clearly describe: what data collected, how used, how shared
- Must include data retention and deletion policies
- Must provide contact information
- Must be specific to the app (not generic company policy)
- Available at active, publicly accessible, non-geofenced URLs (no PDFs)

#### Data Handling Requirements
- Encrypt data in transit (HTTPS/TLS required)
- Minimize data collection to what's necessary
- Secure storage of sensitive data
- Prompt data deletion upon user request
- Clear consent mechanisms before collection

#### Account Deletion
Apps allowing in-app account creation must provide:
- Readily discoverable option to initiate app account deletion from within the app AND outside the app
- Associated user data must be deleted upon request
- Legitimate retention for security or compliance may occur with clear user notification

#### Restrictions on Specific Activities
- Financial/payment data cannot be publicly disclosed
- Unauthorized contact disclosure prohibited
- Apps with security features must post comprehensive privacy policies
- Child-directed apps cannot use unapproved SDKs
- Persistent device identifiers cannot link to personal data except for telephony or enterprise device management

#### App Set ID Usage
- Cannot be used for ad personalization or measurement
- Cannot be connected to other Android identifiers or personal data for advertising
- Collection and usage terms must be disclosed with appropriate user consent

#### EU Data Protection Framework
Developers accessing personal information from EU, UK, or Swiss users must:
- Comply with applicable data protection laws
- Implement organizational and technical safeguards
- Maintain protection standards aligned with Data Privacy Framework Principles
- Non-compliance requires immediate notification and cessation of EU personal information processing

### Permissions
- Request only permissions needed for app functionality
- Explain why each permission is needed (runtime permission rationale)
- Must use declared permissions; unused permissions must be removed
- Sensitive permissions (SMS, Call Log, Location, Camera, etc.) have additional restrictions
- Background location requires clear justification and separate disclosure
- QUERY_ALL_PACKAGES requires justification

### Deceptive Behavior
- No misleading claims about functionality
- No unauthorized changes to device settings
- No hiding/disguising app functionality
- Must accurately represent app in store listing
- No impersonation of system functions (fake system dialogs, notifications)
- Transparent about any charges or subscriptions

### Misrepresentation
- No false claims about affiliation with other entities
- No fake reviews or ratings manipulation
- Cannot mislead about country of origin
- Must not distribute misleading health/medical claims

### Device and Network Abuse

Core prohibitions:
- Apps cannot interfere with, disrupt, damage, or access device/network resources without authorization
- Must comply with Android Core App Quality guidelines
- Cannot self-update outside Google Play or download executable code from external sources
- Interpreted code loaded at runtime must not violate Play policies
- Code introducing or exploiting security vulnerabilities is prohibited

Common violations include:
- Blocking ads in other apps
- Game cheating affecting other apps
- Providing hacking instructions or circumventing security
- Accessing services/APIs violating their terms
- Bypassing system power management
- Downloading executable code externally
- Installing apps without user consent
- Webviews with untrusted JavaScript interfaces
- Using full-screen intent permission for disruptive ads
- Circumventing Android sandbox protections

#### Foreground Services (Android 14+)
- Declare valid FGS types in manifest and Play Console
- Must provide user-beneficial core features
- Must be user-initiated or user-perceptible
- Users must be able to terminate the service
- Run only as long as necessary

#### FLAG_SECURE Requirements
- All apps must respect other apps' FLAG_SECURE declarations
- Cannot bypass or create workarounds
- Accessibility Tools exempt if they don't transmit protected content

### Target API Level Requirements
- New apps and updates must target recent API levels
- Currently: Android 14 (API 34) minimum for new apps
- Existing apps: must target API 33 minimum
- These requirements update annually — check current requirements

---

## Monetization & Ads

### Payments
- Must use Google Play's billing system for digital goods/services
- Physical goods/services may use alternative payment methods
- Subscriptions must clearly disclose terms before purchase
- Free trial terms must be clear (duration, what happens after)
- Must honor refund policies
- No misleading pricing or hidden fees

### Subscriptions

**Pre-Purchase Disclosure Requirements:**
- Price, billing frequency (weekly/monthly/annual), and total cost must be shown clearly before purchase
- Free trial duration and what happens when it ends (auto-renewal price) must be prominently disclosed
- Introductory pricing must clearly state the regular price that applies after the intro period
- Cancellation terms must be accessible before and after purchase
- Any restrictions or limitations of the subscription must be disclosed

**Free Trials:**
- Must clearly disclose: trial duration, what features are included, price after trial ends
- Cannot charge users before the trial period ends without explicit consent
- Must not make the trial-to-paid transition confusing or deceptive
- Users must be able to cancel during the trial without penalty

**Cancellation:**
- Must provide an easy, readily discoverable cancellation path
- Cannot require contacting support to cancel (must be self-service)
- Cannot use dark patterns to discourage cancellation (e.g., hiding the cancel button, multi-step guilt screens)
- Must clearly confirm cancellation and explain what access remains

**Grace Periods and Account Holds:**
- Must handle grace periods (failed payment retry) appropriately
- Must handle account holds (user-initiated payment pause) if offered
- Must clearly communicate subscription status changes to users

**Prohibited Practices:**
- Locking users into subscriptions through deceptive UI patterns
- Offering subscriptions with unclear or hidden renewal terms
- Requiring subscription for core functionality that was previously free without clear disclosure
- Misleading users about what is included in free vs. paid tiers

### Ads Policy

Core principles:
- Ads and their associated offers are treated as part of the app — they must comply with all Google Play policies
- Ad content, audience, user experience, behavior, security and privacy are all considered during review

**Inappropriate Ads:**
- Ads must be appropriate for the app's content rating (e.g., no Teen-rated ads in Everyone-rated apps)
- Examples of violations: mature ads in an Everyone-rated app, ads promoting mature apps in a Teen-rated app
- Ad offers/destinations must also match the content rating

**Deceptive Ads:**
- Cannot simulate or impersonate app features, notifications, or OS elements
- Ads that mimic app UI, system notifications, warnings, or feature sections that lead only to ads are violations
- Users must be able to distinguish ads from app content

**Disruptive Ads:**
- Cannot force users to click ads or submit personal information before full app use
- Ads may only be displayed inside the serving app — cannot interfere with other apps or device functions
- Full-screen ads must have a clear dismiss button without penalty
- No false dismiss buttons that trigger ad clicks
- No ads triggered by home button presses or exit features

**Better Ads Experiences:**
- Full-screen interstitial ads appearing unexpectedly are prohibited
- Ads before splash screens or loading screens not allowed
- Full-screen video ads at the start of gameplay or content segments prohibited
- Non-closeable ads exceeding 15 seconds violate policy
- Exceptions: rewarded ads with explicit user opt-in, and non-intrusive monetization formats

**Made for Ads:** Cannot display interstitial ads repeatedly after user actions (e.g., showing an interstitial after every button tap)

**Lockscreen Monetization:** Cannot introduce ads or features that monetize the locked display of a device (unless that is the app's exclusive purpose as a lockscreen app)

**Ad Fraud:** Strictly prohibited — includes click injection, impression fraud, and any form of invalid traffic generation

**Location Data for Ads:**
- Must be transparent about location data usage in privacy policies
- Must link to ad network privacy policies that address location data
- Location permissions cannot be requested solely for advertising purposes — must serve a current app feature

#### Android Advertising ID (AAID) Requirements
- Must only be used for advertising and user analytics
- Opt-out preference must be verified on each access
- Cannot connect to persistent device identifiers for advertising without explicit consent
- When users enable opt-out: no user profiles for ad purposes, no personalized advertising
- When users delete the identifier: any access returns string of zeros
- Must use advertising ID in lieu of any other device identifiers for advertising purposes

### Families Ads Program
- Only certified ad SDKs allowed in apps targeting children
- No interest-based or remarketing ads to children
- Ad content must be appropriate for children
- Must comply with COPPA and relevant children's privacy laws

---

## Store Listing & Promotion

### App Metadata
- Title, description, icon must accurately represent app
- No misleading performance claims
- No excessive keyword stuffing
- Screenshots must show actual app functionality
- No promotional content suggesting store endorsement
- Content rating must be accurate

### Ratings, Reviews & Installs
- Cannot manipulate ratings or reviews
- No incentivized reviews
- Cannot use install farms or bots
- No review gating (asking for review only after positive experience)

### Spam & Minimum Functionality
- Apps must provide value beyond basic web wrapper
- No duplicate apps (same functionality under different listings)
- No apps that serve primarily as advertising vehicles
- Must have meaningful functionality at install time

---

## Malware & Mobile Unwanted Software

### Prohibited
- Trojans, spyware, ransomware
- Apps that collect data without disclosure
- Apps that download other harmful apps
- Rooting/jailbreak exploitation without consent
- Ad fraud and click injection
- Social engineering attacks

### Mobile Unwanted Software (MUwS)
- Ad Fraud
- Unauthorized System Functionality
- Social Engineering
- Hostile Downloaders

---

## Families Program

### If App Targets Children
- Must accurately declare target age group
- Must not contain content inappropriate for children
- Must comply with COPPA, GDPR-K, and applicable children's privacy laws
- Only approved ad SDKs (if monetized with ads)
- No behavioral advertising
- Must implement neutral age screen (no incentive to misrepresent age)
- Login must not be required unless essential
- Data collection minimized

---

## Other Programs

### Android Auto/Automotive
- Must meet specific usability and safety guidelines for in-vehicle use

### Emoji Policy
- Must follow platform-standard emoji rendering guidelines

### Wear OS
- Must meet Wear OS quality guidelines for watch apps

---

## Enforcement

### Policy Violations
- Warnings, suspensions, or removal depending on severity
- Repeat violations may result in account termination
- Appeals process available through Play Console
- Developers notified of violations via email and Play Console

### Play Console Requirements
- Accurate developer profile information
- Valid contact information
- Respond to policy inquiries within designated timeframe
- Must declare app functionality accurately (app content declarations)
- Must complete Data Safety questionnaire
- Must complete Financial features declaration if applicable

---

## Common Rejection/Removal Reasons

1. **Inaccurate Data Safety section** — declarations don't match actual behavior
2. **Missing privacy policy** — required for all apps collecting personal data
3. **Deceptive behavior** — app does something different from what's described
4. **Excessive permissions** — requesting permissions not needed for core functionality
5. **Policy-violating ads** — inappropriate ad content or placement
6. **Missing content rating** — incorrect or missing IARC rating
7. **API level too low** — not targeting minimum required API level
8. **Billing policy violation** — using alternative payment for digital goods
9. **UGC without moderation** — missing content moderation for user-generated content
10. **Financial services non-compliance** — missing disclosures or licensing
