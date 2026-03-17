     1→# Apple App Store Review Guidelines - Complete Content
     2→
     3→## Title: App Review Guidelines - Apple Developer
     4→
     5→**URL Source:** https://developer.apple.com/app-store/review/guidelines/
     6→
     7→---
     8→
     9→## Introduction
    10→
    11→The App Store operates on a simple guiding principle: providing a safe environment for users to discover apps while creating opportunities for developer success. Apple maintains a curated marketplace where expert reviewers evaluate every submission, editorial teams help users find new applications, and each app undergoes malware and security scanning.
    12→
    13→In the European Union, developers can distribute notarized iOS and iPadOS apps through alternative marketplaces and directly from websites. Japan allows iOS app distribution via alternative marketplaces. Developers should familiarize themselves with guidelines for alternative app marketplaces, Web Distribution, and Notarization for iOS and iPadOS apps.
    14→
    15→The guidelines are organized into five sections: Safety, Performance, Business, Design, and Legal. Apple continuously updates policies to serve customer needs and product evolution, expecting developers to maintain and improve their apps accordingly.
    16→
    17→### Key Points for Developers
    18→
    19→- Apple monitors for child safety across the platform
    20→- The App Store is designed for reaching hundreds of millions globally; consider alternative distribution methods for limited audiences
    21→- Apple supports diverse viewpoints but requires respectful, quality experiences
    22→- Attempts to cheat the system result in permanent removal and developer program expulsion
    23→- Developers are responsible for all third-party integrations, including ad networks and SDKs
    24→- Some features require specific entitlements for limited use cases
    25→
    26→---
    27→
    28→## Before You Submit
    29→
    30→To ensure smooth app approval, developers should review common issues that delay or trigger rejection:
    31→
    32→**Pre-submission Checklist:**
    33→- Test thoroughly for crashes and bugs
    34→- Complete and verify all metadata accuracy
    35→- Update contact information for App Review communication
    36→- Provide full app access; include demo accounts or demo modes for account-based features
    37→- Enable backend services as live and accessible during review
    38→- Include detailed explanations of non-obvious features and in-app purchases in review notes
    39→- Follow guidance in SwiftUI, UIKit, AppKit, app extensions, and other Apple documentation
    40→- Review Human Interface Guidelines and brand/marketing guidelines
    41→
    42→Guidelines marked with icons apply to Notarization for iOS and iPadOS apps in the EU and Japan.
    43→
    44→---
    45→
    46→## 1. Safety
    47→
    48→Users expect App Store apps to be safe—free from disturbing content, device damage, and physical harm risks. The following outlines major safety requirements.
    49→
    50→### 1.1 Objectionable Content
    51→
    52→Apps must not include offensive, insensitive, upsetting, disgusting, or creepy content, including:
    53→
    54→**1.1.1 Discriminatory Content**
    55→- Apps containing defamatory, discriminatory, or mean-spirited content targeting religion, race, sexual orientation, gender, national/ethnic origin, or other groups face rejection
    56→- Content likely to humiliate, intimidate, or harm specific individuals or groups violates guidelines
    57→- Professional satirists and humorists generally receive exemptions
    58→
    59→**1.1.2 Violence and Harm**
    60→- Realistic portrayals of people or animals being killed, maimed, tortured, or abused are prohibited
    61→- Content encouraging violence is rejected
    62→- Game "enemies" cannot solely target specific races, cultures, real governments, corporations, or entities
    63→
    64→**1.1.3 Weapons**
    65→- Apps depicting illegal or reckless weapon use are rejected
    66→- Apps facilitating firearm or ammunition purchases are prohibited
    67→
    68→**1.1.4 Sexual Content**
    69→- Overtly sexual or pornographic material, defined as "explicit descriptions or displays of sexual organs or activities intended to stimulate erotic rather than aesthetic or emotional feelings," is prohibited
    70→- Hookup apps and pornography-containing apps face rejection
    71→- Apps facilitating prostitution or human trafficking are rejected
    72→
    73→**1.1.5 Religious Content**
    74→- Inflammatory religious commentary is rejected
    75→- Inaccurate or misleading religious text quotations are prohibited
    76→
    77→**1.1.6 Deceptive Content**
    78→- False information and misleading features violate guidelines
    79→- Fake location trackers and trick functionality are rejected
    80→- "Entertainment purposes" labels don't override this requirement
    81→- Apps enabling anonymous or prank calls/SMS messaging are rejected
    82→
    83→**1.1.7 Harmful Concepts**
    84→- Apps capitalizing on recent violent conflicts, terrorist attacks, or epidemics are rejected
    85→
    86→### 1.2 User-Generated Content
    87→
    88→Apps with user-generated content or social networking services must implement:
    89→- Methods filtering objectionable material from posting
    90→- Mechanisms reporting offensive content with timely responses
    91→- Ability to block abusive users
    92→- Published contact information for user support
    93→
    94→Apps primarily used for pornography, Chatroulette-style experiences, anonymous chat, real person objectification, physical threats, or bullying are removed without notice.
    95→
    96→Web-based services may display incidental mature "NSFW" content if hidden by default and only displayed when users enable it via the website.
    97→
    98→**1.2.1 Creator Content**
    99→Creator apps offering community-generated content must:
   100→- Provide content moderation mechanisms following Guideline 1.2
   101→- Adhere to Guideline 3.1.1 for payments and in-app purchases
   102→- Communicate which content requires additional purchases
   103→- Include age identification mechanisms and restrictions preventing underage access to age-inappropriate content
   104→
   105→### 1.3 Kids Category
   106→
   107→The Kids Category helps users find child-focused apps. Participation requires:
   108→- Focus on creating experiences specifically for younger users
   109→- No links outside the app, purchasing opportunities, or distractions unless behind parental gates
   110→- Continued compliance even if the category is later deselected
   111→- Compliance with applicable children's privacy laws worldwide
   112→- No personally identifiable information or device information transmission to third parties
   113→- No third-party analytics or advertising
   114→
   115→In limited cases, third-party analytics may be permitted if services don't collect IDFA or identifiable information about children (name, date of birth, email, location, device information). Third-party contextual advertising may be permitted with documented practices and human review of ad creatives for age appropriateness.
   116→
   117→### 1.4 Physical Harm
   118→
   119→Apps risking physical harm face rejection:
   120→
   121→**1.4.1 Medical Apps**
   122→- Apps providing inaccurate data or diagnostic/treatment information receive greater scrutiny
   123→- Apps claiming health measurements must clearly disclose data and methodology supporting accuracy
   124→- Apps claiming to measure blood pressure, body temperature, blood glucose, or blood oxygen using only device sensors are prohibited
   125→- Apps should remind users to consult doctors before medical decisions
   126→- Regulatory clearance documentation should accompany approved medical apps
   127→
   128→**1.4.2 Drug Dosage Calculators**
   129→- Must originate from drug manufacturers, hospitals, universities, health insurance companies, pharmacies, or approved entities
   130→- Require FDA approval or international counterpart authorization
   131→- Long-term support and updates are essential requirements
   132→
   133→**1.4.3 Substance Consumption**
   134→- Apps encouraging tobacco, vape, illegal drug, or excessive alcohol consumption are rejected
   135→- Apps encouraging minors to consume these substances face rejection
   136→- Controlled substance sales (except licensed pharmacies and legal cannabis dispensaries) are prohibited
   137→
   138→**1.4.4 Drunk Driving**
   139→- Apps may only display DUI checkpoints published by law enforcement
   140→- Apps encouraging drunk driving or reckless behavior are rejected
   141→
   142→**1.4.5 Physical Risk Activities**
   143→- Apps shouldn't urge customers to participate in activities (bets, challenges) or use devices risking physical harm
   144→
   145→### 1.5 Developer Information
   146→
   147→Developers must provide accessible contact information:
   148→- Easy contact method within app and Support URL
   149→- Particularly important for classroom-used apps
   150→- Accurate, current contact details prevent customer frustration and legal violations
   151→- Wallet passes require valid issuer contact information and brand/trademark owner certificates
   152→
   153→### 1.6 Data Security
   154→
   155→Apps must implement appropriate security measures for user information collected under the Apple Developer Program License Agreement, preventing unauthorized use, disclosure, or third-party access.
   156→
   157→### 1.7 Reporting Criminal Activity
   158→
   159→Apps reporting alleged criminal activity must:
   160→- Involve local law enforcement
   161→- Only be offered where such law enforcement involvement is active
   162→
   163→---
   164→
   165→## 2. Performance
   166→
   167→### 2.1 App Completeness
   168→
   169→**2.1(a) Final Submission Requirements**
   170→- App Review submissions should be final versions with complete metadata and functional URLs
   171→- Placeholder text, empty websites, and temporary content must be removed before submission
   172→- On-device testing for bugs and stability is mandatory
   173→- Demo account information must be included for login-requiring apps
   174→- Backend services must be operational
   175→- If demo accounts are unavailable due to legal/security obligations, built-in demo mode may be provided with Apple approval
   176→- Demo mode must exhibit full app features and functionality
   177→- Incomplete bundles and crash-prone binaries are rejected
   178→
   179→**2.1(b) In-App Purchase Completeness**
   180→- All in-app purchases must be complete, current, visible, and functional
   181→- Unexplained or unfound in-app purchase items require explanation in review notes
   182→
   183→### 2.2 Beta Testing
   184→
   185→- Beta, demo, and trial versions belong on TestFlight, not the App Store
   186→- TestFlight apps should be intended for public distribution and comply with Review Guidelines
   187→- TestFlight distribution cannot occur in exchange for compensation, including crowdfunding rewards
   188→- Significant beta build updates should submit to TestFlight App Review before tester distribution
   189→
   190→### 2.3 Accurate Metadata
   191→
   192→Customers require accurate information about app functionality, so metadata must reflect core experience and remain current with version updates.
   193→
   194→**2.3.1 Hidden Features and Misleading Marketing**
   195→- No hidden, dormant, or undocumented features allowed
   196→- App functionality must be clear to end users and App Review
   197→- All new features, functionality, and product changes require specific description in Notes for Review (generic descriptions rejected)
   198→- All features must be accessible for review
   199→- Misleading marketing promoting non-existent content or false prices results in removal or account termination
   200→- Egregious or repeated dishonest behavior triggers developer program removal
   201→
   202→**2.3.2 In-App Purchase Disclosure**
   203→- App descriptions, screenshots, and previews must clearly indicate whether featured items, levels, subscriptions require additional purchases
   204→- In-app purchase Display Names, Screenshots, and Descriptions must be public-audience appropriate
   205→- Follow Promoting Your In-App Purchases guidance
   206→- Apps must properly handle SKPaymentTransactionObserver methods for seamless purchase completion
   207→
   208→**2.3.3 Screenshots**
   209→- Screenshots must show apps in use, not merely title art, login pages, or splash screens
   210→- Text and image overlays demonstrating input mechanisms (animated touch points, Apple Pencil) and extended functionality are permitted
   211→
   212→**2.3.4 Previews**
   213→- Previews should only use video screen captures of the app itself
   214→- Stickers and iMessage extensions may show user experience in the Messages app
   215→- Narration and video or textual overlays may explain unclear functionality
   216→
   217→**2.3.5 Category Selection**
   218→- Appropriate category selection is required
   219→- Significantly inaccurate categorization may result in Apple reclassification
   220→
   221→**2.3.6 Age Rating Accuracy**
   222→- Honest age rating question responses ensure parental control alignment
   223→- Mis-rated apps surprise customers and trigger regulator inquiries
   224→- Apps including media requiring content rating display must comply with local requirements
   225→
   226→**2.3.7 Metadata Standards**
   227→- Unique app names required
   228→- App names limited to 30 characters
   229→- Keywords must accurately describe apps
   230→- Metadata shouldn't include trademarked terms, popular app names, pricing, or irrelevant phrases
   231→- App subtitles provide additional context following standard metadata rules, avoiding inappropriate content, app references, or unverifiable claims
   232→- Apple may modify inappropriate keywords or prevent abuse
   233→
   234→**2.3.8 Age-Appropriate Metadata**
   235→- Metadata must suit all audiences
   236→- App icons, screenshots, and previews must adhere to 4+ age rating even if app is rated higher
   237→- Violence depictions shouldn't show gruesome deaths or weapons pointed at characters
   238→- "For Kids" and "For Children" terms are reserved for Kids Category
   239→- Metadata consistency prevents confusion
   240→
   241→**2.3.9 Rights and Privacy**
   242→- Developers must secure rights to all app icon, screenshot, and preview materials
   243→- Fictional account information should replace real person data
   244→
   245→**2.3.10 Platform Focus**
   246→- Apps must focus on Apple platform experience
   247→- Other mobile platform names, icons, or imagery shouldn't appear unless specific, approved interactive functionality exists
   248→- Metadata should focus on app experience, avoiding irrelevant information
   249→
   250→**2.3.11 Pre-order Accuracy**
   251→- Pre-order apps must be complete and deliverable as submitted
   252→- Released apps shouldn't materially differ from pre-order advertising
   253→- Material changes (business model shifts) require pre-order restart
   254→
   255→**2.3.12 What's New Descriptions**
   256→- New features and product changes require clear description in "What's New"
   257→- Simple bug fixes, security updates, and performance improvements may use generic descriptions
   258→- Significant changes require detailed listing
   259→
   260→**2.3.13 In-App Events**
   261→- In-app events are timely occurrences within apps
   262→- Event type must fall within App Store Connect-provided categories
   263→- All event metadata must be accurate and pertain to the event itself
   264→- Events must occur at selected times/dates across storefronts
   265→- Monetization follows Section 3 rules
   266→- Event deep links must direct to proper app destinations
   267→- Refer to In-App Events guidance for detailed requirements
   268→
   269→### 2.4 Hardware Compatibility
   270→
   271→**2.4.1 iPad Compatibility**
   272→- iPhone apps should run on iPad whenever possible
   273→- Consider building apps for all device types
   274→
   275→**2.4.2 Device Efficiency**
   276→- Apps must use power efficiently without risking device damage
   277→- Rapid battery drain, excessive heat, and unnecessary strain are prohibited
   278→- Apps shouldn't encourage device placement under mattresses/pillows while charging
   279→- Excessive solid state drive write cycles are prohibited
   280→- Unrelated background processes, including cryptocurrency mining, are prohibited
   281→
   282→**2.4.3 Apple TV Navigation**
   283→- Apple TV apps should function without hardware inputs beyond Siri remote or third-party game controllers
   284→- Enhanced functionality may be provided when other peripherals connect
   285→- Game controller requirements must be clearly explained in metadata
   286→
   287→**2.4.4 System Modifications**
   288→- Apps shouldn't suggest or require device restarts or unrelated system setting modifications
   289→- Examples: turning off Wi-Fi or disabling security features
   290→
   291→**2.4.5 Mac App Store Requirements**
   292→
   293→Mac App Store apps require:
   294→
   295→**(i) Sandboxing**
   296→- Appropriate sandboxing is mandatory
   297→- macOS File System Documentation compliance required
   298→- Only appropriate macOS APIs for user data modification allowed
   299→
   300→**(ii) Packaging**
   301→- Xcode-provided packaging and submission technologies required
   302→- No third-party installers allowed
   303→- Self-contained, single app installation bundles required
   304→- No code or resource installation in shared locations
   305→
   306→**(iii) Automatic Launch**
   307→- No auto-launch or automatic startup/login code execution without consent
   308→- No background process spawning after user app quit without consent
   309→- Automatic Dock icon or desktop shortcut additions prohibited
   310→
   311→**(iv) Code Download**
   312→- No standalone app, kext, additional code, or resource downloads for functionality addition or significant changes
   313→- Apps cannot differ materially from review versions
   314→
   315→**(v) Privilege Escalation**
   316→- No root privilege escalation requests allowed
   317→- setuid attributes prohibited
   318→
   319→**(vi) License Management**
   320→- No launch license screen presentation
   321→- License key requirements prohibited
   322→- Custom copy protection implementation prohibited
   323→
   324→**(vii) Update Distribution**
   325→- Mac App Store is the required update distribution mechanism
   326→- Other update mechanisms prohibited
   327→
   328→**(viii) OS Compatibility**
   329→- Apps must run on current shipping OS
   330→- Deprecated or optionally installed technologies prohibited
   331→
   332→**(ix) Localization**
   333→- All language and localization support must be in single app bundle
   334→
   335→### 2.5 Software Requirements
   336→
   337→**2.5.1 Public APIs**
   338→- Only public APIs allowed
   339→- Current shipping OS requirement
   340→- Deprecated features, frameworks, and technologies must phase out
   341→- APIs and frameworks should indicate integration in app description
   342→- Example: HomeKit for home automation; HealthKit for health/fitness purposes integrating with Health app
   343→
   344→**2.5.2 Self-Contained Apps**
   345→- Apps must be self-contained in bundles
   346→- No external container area data reading/writing allowed
   347→- No code downloading, installing, or executing introducing feature/functionality changes
   348→- Educational apps teaching executable code may download code in limited circumstances if code is viewable and editable
   349→
   350→**2.5.3 Malware Transmission**
   351→- Apps transmitting viruses, files, code, or programs harming operating system or hardware features are rejected
   352→- Push Notifications and Game Center harm results in removal
   353→- Egregious violations and repeat behavior trigger developer program removal
   354→
   355→**2.5.4 Multitasking Background Services**
   356→- Background services limited to intended purposes: VoIP, audio playback, location, task completion, local notifications
   357→
   358→**2.5.5 IPv6 Requirement**
   359→- Full IPv6-only network functionality required
   360→
   361→**2.5.6 Web Browsing**
   362→- WebKit framework and JavaScript required
   363→- Entitlements available for alternative browser engine use
   364→
   365→**2.5.7 Intentionally Omitted**
   366→
   367→**2.5.8 Alternate Environments**
   368→- Apps creating alternate desktop/home screen environments rejected
   369→
   370→**2.5.9 Function Alteration**
   371→- Apps altering standard switches (Volume Up/Down, Ring/Silent) or native interface elements/behaviors rejected
   372→- Examples: blocking links or expected feature functionality
   373→
   374→**2.5.10 Intentionally Omitted**
   375→
   376→**2.5.11 SiriKit and Shortcuts**
   377→
   378→**(i) Intent Handling**
   379→- Apps should only sign up for intents they handle without additional app support
   380→- Intents should match user expectations from stated functionality
   381→- Example: meal planning apps shouldn't incorporate workout intents
   382→
   383→**(ii) Vocabulary and Aliases**
   384→- Plist vocabulary and phrases must pertain to app and registered Siri functionality
   385→- Aliases must relate directly to app/company name
   386→- Generic terms or third-party app names prohibited
   387→
   388→**(iii) Request Resolution**
   389→- Requests should resolve most directly without ads or marketing insertion
   390→- Disambiguation only when completing tasks
   391→- Minimal user prompting required
   392→
   393→**2.5.12 CallKit and SMS Fraud Extensions**
   394→- Only confirmed spam phone numbers blocked
   395→- Call-, SMS-, and MMS-blocking functionality must be clearly identified in marketing text
   396→- Blocked and spam list criteria must be explained
   397→- Data accessed via these tools limited to app operation/improvement
   398→- Tracking, user profile creation, and data selling prohibited
   399→
   400→**2.5.13 Facial Recognition Authentication**
   401→- LocalAuthentication used where possible (not ARKit or other facial recognition technology)
   402→- Alternate authentication methods required for users under 13
   403→
   404→**2.5.14 Recording Indicators**
   405→- Explicit user consent required
   406→- Clear visual/audible indication when recording, logging, or recording user activity
   407→- Applies to camera, microphone, screen recordings, and user inputs
   408→
   409→**2.5.15 File Selection**
   410→- File-viewing and selection apps should include Files app items and iCloud documents
   411→
   412→**2.5.16 Widgets, Extensions, and Notifications**
   413→- Must relate to app content and functionality
   414→
   415→**(a) App Clips**
   416→- All App Clip features and functionality included in main app binary
   417→- App Clips cannot contain advertising
   418→
   419→**2.5.17 Matter Support**
   420→- Matter pairing initiation requires Apple support framework
   421→- Alternative Matter software components must be Connectivity Standards Alliance certified for the platform
   422→
   423→**2.5.18 Advertising Display**
   424→- Advertising limited to main app binary
   425→- Extensions, App Clips, widgets, notifications, keyboards, watchOS apps excluded
   426→- Ads must be age-rating appropriate
   427→- Users must see all ad targeting information without leaving app
   428→- Targeted or behavioral advertising prohibited based on sensitive data (health/medical, school/classroom, kids)
   429→- Interstitial/blocking ads require clear indication, no manipulation/trickery, visible close/skip buttons
   430→- Apps with ads must allow user reporting of inappropriate content
   431→
   432→---
   433→
   434→## 3. Business
   435→
   436→Multiple monetization methods exist on the App Store. Business models should be explained in metadata and App Review notes for clarity. If reviews, chart rankings, or ratings are manipulated through paid, incentivized, filtered, or fake feedback, the developer faces potential developer program expulsion.
   437→
   438→### 3.1 Payments
   439→
   440→**3.1.1 In-App Purchase**
   441→
   442→Feature unlocking—subscriptions, in-game currencies, game levels, premium content access, full version unlocking—requires in-app purchase. Apps cannot use alternative mechanisms like license keys, augmented reality markers, QR codes, or cryptocurrencies.
   443→
   444→In-app purchase currencies enable developer tipping or digital content provider tipping.
   445→
   446→In-app purchase-acquired credits or in-game currencies cannot expire. Restorable in-app purchase restore mechanisms required.
   447→
   448→Apps may enable eligible in-app purchase item gifting. Gifts refund only to original purchasers and cannot be exchanged.
   449→
   450→Mac App Store-hosted plug-ins or extensions may use alternative activation mechanisms.
   451→
   452→"Loot boxes" and randomized virtual item mechanisms require pre-purchase odds disclosure.
   453→
   454→Digital gift cards, certificates, vouchers, and coupons for digital goods/services require in-app purchase. Physical gift cards sold in-app and mailed may use alternative payment methods.
   455→
   456→Non-subscription apps may offer free trial periods through non-consumable in-app purchase items named "XX-day Trial." Pre-trial requirements:
   457→- Duration identification
   458→- Content/service accessibility description post-trial
   459→- Downstream charges for full functionality
   460→- Receipts and DeviceCheck management for content access and trial duration
   461→
   462→Apps may sell non-fungible token (NFT) services—minting, listing, transferring. Users may view their own NFTs (provided NFT ownership doesn't unlock features). Users may browse others' NFT collections except on US storefront where purchasing mechanism external links are prohibited.
   463→
   464→**3.1.1(a) Link to Other Purchase Methods**
   465→
   466→Developers may apply for entitlements providing website links for digital content/service purchasing on developer-owned or maintained websites.
   467→
   468→*StoreKit External Purchase Link Entitlements:*
   469→- App Store apps in specific regions may offer in-app purchases and StoreKit External Purchase Link Entitlements
   470→- Links inform users about alternative purchasing locations and comparative pricing
   471→- Limited to iOS/iPadOS App Store specific storefronts
   472→- Non-US storefronts: no external links or purchasing mechanism calls to action except per entitlement
   473→- Misleading marketing, scams, or fraud related to entitlements result in removal and developer program termination
   474→
   475→*Music Streaming Services Entitlements:*
   476→- Music streaming apps in specific regions use Music Streaming Services Entitlements
   477→- Links inform users about alternative purchasing and comparative pricing
   478→- Developers may invite email addresses for purchasing links
   479→- Limited to iOS/iPadOS App Store specific storefronts
   480→- Non-US storefronts: no external links or purchasing mechanism calls to action except per entitlement
   481→
   482→**3.1.2 Subscriptions**
   483→
   484→Auto-renewable in-app purchase subscriptions allowed regardless of App Store category.
   485→
   486→**3.1.2(a) Permissible Uses**
   487→
   488→Auto-renewable subscriptions provide ongoing customer value with minimum seven-day subscription periods available across user devices. Appropriate subscriptions include: new game levels, episodic content, multiplayer support, consistent substantive updates, large/continually updated media collection access, software-as-a-service, cloud support.
   489→
   490→Subscriptions offered alongside à la carte offerings allowed.
   491→
   492→Streaming game service subscriptions may share single subscriptions across third-party apps if downloaded from App Store, designed avoiding duplicate payment, and non-subscriber customers aren't disadvantaged.
   493→
   494→Subscriptions work across user devices where available.
   495→
   496→Subscriptions allow users obtaining paid features without additional tasks (social media posting, contact uploading, app check-ins).
   497→
   498→Subscriptions may include consumable credits, gems, in-game currencies. Discounted consumable goods subscriptions permitted.
   499→
   500→Subscription-converted apps shouldn't remove previously-purchased primary functionality. Existing full-game-unlock purchasers retain access.
   501→
   502→Auto-renewable subscription apps offer free trial periods via App Store Connect. Subscription offer management available.
   503→
   504→Subscription scams attempting user deception or bait-and-switch result in removal and developer program termination.
   505→
   506→Cellular carrier apps include auto-renewable music/video subscriptions with new cellular plans (Apple-approved). Other subscriptions included with plans (Apple-approved) if cellular carriers support in-app purchase. Bundle subscriptions cannot include consumables access/discounts. Subscriptions terminate with cellular data plans.
   507→
   508→**3.1.2(b) Upgrades and Downgrades**
   509→
   510→Seamless upgrade/downgrade experiences required. Users cannot inadvertently subscribe to multiple same-thing variations. Best practices guidance available.
   511→
   512→**3.1.2(c) Subscription Information**
   513→
   514→Subscribers require clear descriptions of offered content:
   515→- Issue count per month
   516→- Cloud storage amount
   517→- Service access type
   518→
   519→Schedule 2 of the Apple Developer Program License Agreement requirements must be clearly communicated.
   520→
   521→**3.1.3 Other Purchase Methods**
   522→
   523→Following apps may use non-in-app-purchase payment methods. In-app encouragement of alternative purchasing prohibited except US storefronts and 3.1.1(a)/3.1.3(a). Outside-app communications about alternative purchasing allowed.
   524→
   525→**3.1.3(a) "Reader" Apps**
   526→
   527→Reader apps allow previously-purchased content or subscription access (magazines, newspapers, books, audio, music, video). Account creation for free tiers and management functionality permitted. External Link Account Entitlement provides developer website account creation/management links. Not required for US storefront apps.
   528→
   529→**3.1.3(b) Multiplatform Services**
   530→
   531→Multiplatform apps allow content, subscriptions, or acquired features access across platforms/websites, including multi-platform game consumables (also in-app purchases).
   532→
   533→**3.1.3(c) Enterprise Services**
   534→
   535→Apps sold directly to organizations/groups for employee/student use allow previously-purchased content/subscription access. Consumer, single user, family sales require in-app purchase.
   536→
   537→**3.1.3(d) Person-to-Person Services**
   538→
   539→Apps enabling real-time individual services (tutoring, medical consultations, real estate tours, fitness training) purchase may use alternative payment methods. One-to-few and one-to-many services require in-app purchase.
   540→
   541→**3.1.3(e) Goods and Services Outside the App**
   542→
   543→Physical goods or services consumed outside apps require alternative payment methods (Apple Pay, credit card entry).
   544→
   545→**3.1.3(f) Free Stand-alone Apps**
   546→
   547→Free companion apps for paid web-based tools (VoIP, Cloud Storage, Email, Web Hosting) don't require in-app purchase if no in-app purchasing or external purchase calls to action exist.
   548→
   549→**3.1.3(g) Advertising Management Apps**
   550→
   551→Apps allowing advertisers purchasing and managing campaigns across media (television, outdoor, websites, apps) don't require in-app purchase. Campaign management-purpose apps don't display advertisements themselves. Digital content purchases experienced/consumed in apps require in-app purchase.
   552→
   553→**3.1.4 Hardware-Specific Content**
   554→
   555→Limited circumstances allowing feature unlocking without in-app purchase exist when hardware-dependent (astronomy app synced with telescope). Optional-basis hardware combination features may unlock without in-app purchase if in-app purchase option available. Unrelated product purchases or advertising/marketing requirements for unlocking prohibited.
   556→
   557→**3.1.5 Cryptocurrencies**
   558→
   559→**(i) Wallets**
   560→- Virtual currency storage facilitation allowed for organization-enrolled developers
   561→
   562→**(ii) Mining**
   563→- Off-device (cloud-based) mining only; on-device mining prohibited
   564→
   565→**(iii) Exchanges**
   566→- Approved exchange cryptocurrency transactions allowed in appropriately licensed/permitted countries
   567→
   568→**(iv) Initial Coin Offerings**
   569→- Established banks, securities firms, futures commission merchants, or approved financial institutions only
   570→- Applicable law compliance required
   571→
   572→**(v) Task-Based Currency**
   573→- Task completion currency offering prohibited
   574→- App downloading, user encouragement, social network posting, prohibited
   575→
   576→### 3.2 Other Business Model Issues
   577→
   578→Lists below are non-exhaustive. Submissions may trigger policy changes.
   579→
   580→**3.2.1 Acceptable**
   581→
   582→**(i) Own App Display**
   583→- Own app purchase or promotion display within apps permitted (not mere catalogs)
   584→
   585→**(ii) Third-Party App Collections**
   586→- Third-party app collections for specific approved needs (health management, aviation, accessibility) display/recommendation allowed
   587→- Robust editorial content required preventing mere storefront appearance
   588→
   589→**(iii) Rental Content Disabling**
   590→- Approved rental content (films, television, music, books) access disabling after rental expiration permitted
   591→- Other items and services cannot expire
   592→
   593→**(iv) Wallet Passes**
   594→- Wallet passes may make/receive payments, transmit offers, provide identification (movie tickets, coupons, VIP credentials)
   595→- Other uses result in rejection and credential revocation
   596→
   597→**(v) Insurance Apps**
   598→- Must be free, region-legal-compliant, and cannot use in-app purchase
   599→
   600→**(vi) Nonprofit Fundraising**
   601→- Approved nonprofits may fundraise within own apps or third-party apps
   602→- Campaigns must adhere to Review Guidelines and offer Apple Pay
   603→- Funds use disclosure required
   604→- Local and federal law compliance required
   605→- Tax receipt availability required
   606→- Additional information provided to App Review upon request
   607→- Nonprofit platforms connecting donors must verify nonprofit approval
   608→
   609→**(vii) Monetary Gifts**
   610→- Individual users give optional monetary gifts to other individuals without in-app purchase if:
   611→  - Completely optional giving choice
   612→  - 100% of funds reach receiver
   613→- Connected digital content/service receipt requires in-app purchase
   614→
   615→**(viii) Financial Services**
   616→- Financial trading, investing, money management apps submitted by performing institutions
   617→- Necessary licensing/permissions in availability locations required
   618→
   619→**3.2.2 Unacceptable**
   620→
   621→**(i) Third-Party App Interfaces**
   622→- App Store-similar third-party app, extension, plug-in interfaces prohibited
   623→- General-interest collections prohibited
   624→
   625→**(ii) Intentionally Omitted**
   626→
   627→**(iii) Artificial Impression Increase**
   628→- Ad impression or click-through artificial increase prohibited
   629→- Ads-predominant apps prohibited
   630→
   631→**(iv) Unauthorized Fundraising**
   632→- In-app charity/fundraiser fund collection prohibited unless nonprofit-approved
   633→- Free App Store listing required
   634→- External fund collection only (Safari, SMS)
   635→
   636→**(v) Usage Restriction**
   637→- Arbitrary user base restriction (location, carrier) prohibited
   638→
   639→**(vi) Intentionally Omitted**
   640→
   641→**(vii) Artificial Visibility Manipulation**
   642→- User visibility, status, or rank artificial manipulation prohibited unless service-Terms-permitted
   643→
   644→**(viii) Binary Options and Derivatives**
   645→- Binary options trading apps prohibited; consider web apps
   646→- Contracts for difference (CFDs) and derivative trading (FOREX) require proper jurisdiction licensing
   647→
   648→**(ix) Personal Loans**
   649→- Clear conspicuous all-term disclosure required (equivalent maximum Annual Percentage Rate, payment due date)
   650→- Maximum 36% APR (including costs/fees)
   651→- No full repayment requirement in 60 days or less
   652→
   653→**(x) Forced App Actions**
   654→- Forced app rating, review, other app downloading, store actions for content/functionality access prohibited
   655→- Specific in-app action incentivization permitted (level completion, ad watching)
   656→
   657→---
   658→
   659→## 4. Design
   660→
   661→Apple customers value simple, refined, innovative, easy-to-use products. While design creation is developer responsibility, minimum approval standards exist. Apps should update ensuring continued functionality and engagement.
   662→
   663→### 4.1 Copycats
   664→
   665→**4.1(a) Original Ideas**
   666→- Original app ideas required
   667→- Latest popular app copying with minor name/UI changes prohibited
   668→- Intellectual property infringement claims risk
   669→- App Store navigation difficulty increased
   670→
   671→**4.1(b) Impersonation**
   672→- Apps impersonating other apps/services violate Developer Code of Conduct
   673→- Developer program removal results
   674→
   675→**4.1(c) Icon and Name Protection**
   676→- Another developer's icon, brand, or product name in app icon/name prohibited without developer approval
   677→
   678→### 4.2 Minimum Functionality
   679→
   680→Apps should include features, content, and UI elevating beyond repackaged websites. Apps lacking usefulness, uniqueness, or "app-like" qualities don't belong on the App Store. Apps without lasting entertainment value or adequate utility face rejection. Songs/movies go to iTunes Store. Books/game guides go to Apple Books Store.
   681→
   682→**4.2.1 ARKit Experience**
   683→- Rich integrated augmented reality experiences required
   684→- Model dropping into AR views or animation replay insufficient
   685→
   686→**4.2.2 Marketing Material Prohibition**
   687→- Apps shouldn't primarily be marketing materials, advertisements, web clippings, content aggregators, or link collections (except catalogs)
   688→
   689→**4.2.3 Standalone Functionality**
   690→
   691→**(i) Independent Operation**
   692→- Apps should function independently without additional app installation
   693→
   694→**(ii) Download Disclosure**
   695→- Additional resource downloads for initial launch function require size disclosure and user prompting
   696→
   697→**4.2.4 Intentionally Omitted**
   698→
   699→**4.2.5 Intentionally Omitted**
   700→
   701→**4.2.6 Template and Generation Service Apps**
   702→- Commercialized template or generation service apps rejected unless submitted by content provider
   703→- Services shouldn't submit apps for clients
   704→- Tools creating customized, innovative apps providing unique experiences acceptable
   705→- Template providers may create single binary hosting aggregated client content (restaurant finder with separate entries, event app with separate entries)
   706→
   707→**4.2.7 Remote Desktop Clients**
   708→
   709→Mirror-specific software/services remote desktop apps must comply with:
   710→
   711→**(a) Connection Requirements**
   712→- User-owned host device connection only (personal computer or dedicated game console)
   713→- Local and LAN-based network connection
   714→
   715→**(b) Execution and Rendering**
   716→- Software/services fully execute on host device
   717→- Host device screen rendering
   718→- Stream Remote Desktop-required APIs/features only
   719→
   720→**(c) Account Management**
   721→- Host device initiation
   722→
   723→**(d) Client Interface**
   724→- iOS/App Store view resemblance prohibited
   725→- Store-like interface prohibited
   726→- Owned/licensed software browse, select, purchase inability required
   727→- Host device transaction processing exception (mirrored software)
   728→
   729→**(e) Thin Clients Prohibition**
   730→- Cloud-based app thin clients inappropriate
   731→
   732→### 4.3 Spam
   733→
   734→**4.3(a) Multiple Bundle IDs**
   735→- Same app multiple Bundle ID creation prohibited
   736→- Location, sports team, university-specific versions should use in-app purchase single app submission
   737→
   738→**4.3(b) Category Saturation**
   739→- Saturated category piling-on avoidance required
   740→- Fart, burp, flashlight, fortune telling, dating, drinking games, Kama Sutra apps already adequate
   741→- Unique, high-quality experience required
   742→- Store spamming leads to developer program removal
   743→
   744→### 4.4 Extensions
   745→
   746→Apps hosting/containing extensions must comply with App Extension Programming Guide, Safari app extensions documentation, or Safari web extensions documentation. Help screens and settings interfaces should be included. Extension marketing text disclosure required with no marketing, advertising, or in-app purchases in extensions.
   747→
   748→**4.4.1 Keyboard Extensions**
   749→
   750→Requirements:
   751→- Keyboard input functionality provision (typed characters)
   752→- Sticker guidelines following if images/emoji included
   753→- Next keyboard progression method
   754→- Full network access/requiring full access functionality without full function
   755→- User keyboard extension functionality enhancement only user activity collection
   756→
   757→Prohibitions:
   758→- Settings app launching besides
   759→- Keyboard button repurposing (return key camera launching)
   760→
   761→**4.4.2 Safari Extensions**
   762→- Current Safari version running required
   763→- System or Safari UI element non-interference
   764→- Malicious or misleading content/code prohibition
   765→- Violation result in developer program removal
   766→- Necessary website access only
   767→
   768→**4.4.3 Intentionally Omitted**
   769→
   770→### 4.5 Apple Sites and Services
   771→
   772→**4.5.1 RSS Feeds and Scraping**
   773→- Approved Apple RSS feeds (iTunes Store) use permitted
   774→- Apple site scraping prohibited (apple.com, iTunes Store, App Store, App Store Connect, developer portal)
   775→- Information ranking prohibited
   776→
   777→**4.5.2 Apple Music**
   778→
   779→**(i) MusicKit iOS**
   780→- Apple Music and local library native user playback permission-based
   781→- Playlist creation, library song addition, catalog song playback
   782→- User-initiated playback, standard media control navigation
   783→- Payment or indirect monetization prohibition (in-app purchase, advertising, user info requests)
   784→- Music file downloading, uploading, sharing prohibition except MusicKit documentation-explicit permission
   785→
   786→**(ii) Music Integration Licensing**
   787→- MusicKit API use not replacing deeper/complex music integration licensing
   788→- Specific song moment playback or shareable audio/video file creation requires rights-holder permission (synchronization/adaptation rights)
   789→- Cover art and metadata use with music playback/playlists only (including app functionality screenshots)
   790→- Marketing/advertising use requires rights-holder authorization
   791→- Apple Music Identity Guidelines compliance required
   792→
   793→**(iii) Apple Music User Data**
   794→- User data access (playlists, favorites) purpose string disclosure required
   795→- Data sharing third parties prohibited except supporting/improving app experience
   796→- User identification or advertising targeting prohibited
   797→
   798→**4.5.3 Apple Service Spam Prohibition**
   799→- Spam, phishing, unsolicited customer messaging prohibited (Game Center, Push Notifications)
   800→- Player ID, alias, other Game Center information reverse lookup, tracing, association, mining, harvesting, exploitation prohibited
   801→- Developer program removal results
   802→
   803→**4.5.4 Push Notifications**
   804→- App function requirement prohibition
   805→- Sensitive personal/confidential information transmission prohibition
   806→- Promotional/direct marketing purpose prohibition unless explicit customer opt-in via UI consent language
   807→- Opt-out method requirement
   808→- Service abuse results in privilege revocation
   809→
   810→**4.5.5 Game Center Player IDs**
   811→- Game Center terms-approved manner use only
   812→- In-app display or third-party disclosure prohibition
   813→
   814→**4.5.6 Apple Emoji**
   815→- Unicode Apple emoji rendering in apps and metadata permitted
   816→- Other platform embedding or Apple emoji binary embedding prohibited
   817→
   818→### 4.6 Intentionally Omitted
   819→
   820→### 4.7 Mini Apps, Mini Games, Streaming Games, Chatbots, Plug-ins, Game Emulators
   821→
   822→Apps may offer HTML5/JavaScript mini apps/games, streaming games, chatbots, plug-ins. Retro game console and PC emulator apps may download games. Developer responsibility includes guideline and law compliance. Non-compliant software results in app rejection. Additional rules follow:
   823→
   824→**4.7.1 Software Requirements**
   825→- Privacy guideline adherence required (Guideline 5.1 data collection/use/sharing rules)
   826→- Objectionable material filtering method required
   827→- Content reporting mechanism and timely concern responses required
   828→- Abusive user blocking ability required
   829→- Guideline 3.1 digital goods/services offering adherence required
   830→
   831→**4.7.2 Native API Exposure**
   832→- Native platform API/technology extension without Apple permission prohibited
   833→
   834→**4.7.3 Data and Permission Sharing**
   835→- Software data or privacy permission sharing requires explicit user consent each instance
   836→
   837→**4.7.4 Software Index and Metadata**
   838→- Software and available metadata index provided
   839→- All offered software universal links included
   840→
   841→**4.7.5 Age Restriction**
   842→- Age-rating-exceeding software identification method required
   843→- Verified/declared age-based access restriction mechanism required
   844→
   845→### 4.8 Login Services
   846→
   847→Apps using third-party/social login services (Facebook, Google, Twitter, LinkedIn, Amazon, WeChat) for primary account setup/authentication must offer equivalent alternative login with:
   848→- Name and email address-limited collection
   849→- Private email address option
   850→- App interaction advertising-purpose collection prohibition
   851→
   852→Alternative login not required if:
   853→- Company exclusive account system use
   854→- Alternative app marketplace exclusive marketplace login use
   855→- Education/enterprise/business account required signing
   856→- Government/industry citizen identification/electronic ID use
   857→- Specific third-party service client requiring direct account signing
   858→
   859→### 4.9 Apple Pay
   860→
   861→Apple Pay apps provide material purchase information pre-sale and use Apple Pay branding/interface correctly per Apple Pay Marketing Guidelines and Human Interface Guidelines. Recurring payment apps disclose minimum:
   862→- Renewal term length and continuation until cancellation
   863→- Each period provided content
   864→- Customer billing actual charges
   865→- Cancellation method
   866→
   867→### 4.10 Monetizing Built-In Capabilities
   868→
   869→Hardware/operating system built-in capability monetization prohibited (Push Notifications, camera, gyroscope). Apple services/technologies monetization prohibited (Apple Music access, iCloud storage, Screen Time APIs).
   870→
   871→---
   872→
   873→## 5. Legal
   874→
   875→Apps must comply with all location legal requirements (consult lawyers if uncertain). Developer responsibility includes understanding and app law conformance, not just guideline compliance. Criminal/clearly reckless behavior soliciting, promoting, or encouraging apps rejected. Extreme cases facilitating human trafficking and/or child exploitation result in appropriate authority notification.
   876→
   877→### 5.1 Privacy
   878→
   879→User privacy protection is paramount in the Apple ecosystem. Care should be taken handling personal data ensuring privacy best practices, applicable law, Apple Developer Program License Agreement compliance, and customer expectations adherence.
   880→
   881→**5.1.1 Data Collection and Storage**
   882→
   883→**(i) Privacy Policies**
   884→
   885→All apps require privacy policy link in App Store Connect metadata and within-app easily accessible location. Privacy policy must clearly and explicitly:
   886→- Identify collected data, collection method, and all data uses
   887→- Confirm third-party data sharing protection (analytics tools, ad networks, third-party SDKs, related entities) matching app privacy policy and guideline protection
   888→- Data retention/deletion policies explain and user consent revocation/data deletion request process describe
   889→
   890→**(ii) Permission**
   891→
   892→User/usage data collection requires user consent, even if immediately anonymized. Paid functionality cannot depend on data access. Easily accessible, understandable withdrawal consent mechanisms required. Purpose strings should clearly describe data use. GDPR or similar statute legitimate-interest-based collection without consent requires all terms compliance.
   893→
   894→**(iii) Data Minimization**
   895→
   896→Relevant core functionality data access request only. Task accomplishment-required collection/use only. Out-of-process picker or share sheet rather than full protected resource access (Photos, Contacts) preferred.
   897→
   898→**(iv) User Permission Respect**
   899→
   900→User permission settings respect required. Manipulation, trickery, force of unnecessary data access consent prohibited. Alternative solutions offered when consent declined (Location decline with manual address entry alternative).
   901→
   902→**(v) Account Sign-In**
   903→
   904→Significant account features lacking apps allow login-free use. Account creation support must offer in-app deletion. Personal information entry for core functionality requirement prohibition except (directly relevant to core functionality or law-required). Social network core functionality non-relation (Facebook, WeChat, Weibo, X) requires login or alternative mechanism access. Basic profile information pulling, social network sharing, or app-friend invitation aren't core functionality. Social network credential/token social network connection within-app disconnection mechanism required. Off-device credential/token storage prohibition.
   905→
   906→**(vi) Password Discovery**
   907→- Surreptitious password/private data discovery developer removal
   908→
   909→**(vii) SafariViewController**
   910→- Visible information presentation required
   911→- Hiding/obscuring with views/layers prohibited
   912→- User knowledge/consent-free tracking prohibition
   913→
   914→**(viii) Personal Information Compilation**
   915→- Non-directly-from-user or explicit-consent-without information compilation from any source (public databases) App Store or alternative distribution permitted prohibition
   916→
   917→**(ix) Highly Regulated Field Services**
   918→- Banking/financial services, healthcare, gambling, legal cannabis, air travel, crypto exchange services require legal entity submission (not individual developers)
   919→- Cannabis sales facilitation requires corresponding legal jurisdiction geo-restriction
   920→
   921→**(x) Basic Contact Information**
   922→- Optional name/email address request permitted
   923→- Feature/service conditional provision prohibition
   924→- Other provision guideline compliance requirement
   925→
   926→**5.1.2 Data Use and Sharing**
   927→
   928→**(i) Use and Sharing Permission**
   929→
   930→Law-permission-other than personal data use, transmission, sharing without prior permission prohibited. Data use/sharing location information required. Third-party sharing (third-party AI including) explicit permission disclosure and obtaining required. App data sharing limited to improvement or advertising (Apple Developer Program License Agreement compliance). App Tracking Transparency API tracking activity permission obtaining required. System functionality enabling (push notifications, location services, tracking) requirement for access, functionality, use, monetary/other compensation (gift cards, codes) prohibition. User consent without data sharing or privacy law compliance removal and developer program removal result.
   931→
   932→**(ii) Data Repurposing**
   933→- Single purpose collection repurposing without consent and law-exception permission prohibition
   934→
   935→**(iii) User Profile Building**
   936→- Surreptitious user profile building prohibition
   937→- Collected data-based anonymous user identification/profile reconstruction prohibition or facilitation
   938→
   939→**(iv) Contact and Photo Database Building**
   940→- Contact/Photos API information use for personal database building or third-party sale/distribution prohibition
   941→- Installed app information collection for analytics/advertising marketing prohibition
   942→
   943→**(v) Contact Initiation**
   944→- Contacts/Photos collected information contact prohibition except explicit individual user initiative
   945→- Select All option or default contact selection prohibition
   946→- Message appearance recipient pre-sending clear description (message wording, sender appearance)
   947→
   948→**(vi) Health Data Restrictions**
   949→- HomeKit API, HealthKit, Clinical Health Records API, MovementDisorder API, ClassKit, or depth/facial mapping (ARKit, Camera, Photos) gathered data marketing/advertising/use-based data mining prohibition by third parties
   950→- CallKit, HealthKit, ClassKit, ARKit best practice implementation learning
   951→
   952→**(vii) Apple Pay Data Sharing**
   953→- Apple Pay acquired user data third-party sharing limited to goods/service delivery facilitation/improvement
   954→
   955→**5.1.3 Health and Health Research**
   956→
   957→Health, fitness, medical data special sensitivity requires additional rules:
   958→
   959→**(i) Health Data Use Prohibition**
   960→
   961→Health, fitness, medical research context data third-party disclosure prohibition for advertising, marketing, use-based data mining except health management improvement or health research and permission-required. User health/fitness data providing direct benefit use permitted (reduced insurance premium) if benefit-providing entity submission and no third-party sharing. Specific health data collection-from-device disclosure required.
   962→
   963→**(ii) Health Data Accuracy**
   964→- HealthKit false/inaccurate data writing prohibition
   965→- Personal health information iCloud storage prohibition
   966→
   967→**(iii) Health Research Consent**
   968→- Participant or minor parent/guardian consent required including:
   969→  - Research nature, purpose, duration
   970→  - Procedures, participant risks, benefits
   971→  - Confidentiality and data handling information (third-party sharing including)
   972→  - Question point of contact
   973→  - Withdrawal process
   974→
   975→**(iv) Health Research Ethics Approval**
   976→- Independent ethics review board approval securing required
   977→- Approval proof upon request
   978→
   979→**5.1.4 Kids**
   980→
   981→**(a) Children's Privacy Care**
   982→
   983→Critical personal data handling care and COPPA, GDPR, applicable regulation/law review encouragement. Birthdate and parental contact information asking compliance statute purpose only. Age-regardless useful functionality/entertainment value including requirement.
   984→
   985→Kid-focused apps shouldn't include third-party analytics/advertising. Kid safer experience provision.
   986→
   987→**(b) Limited Analytics/Advertising Cases**
   988→
   989→Third-party analytics/advertising permission limited cases with Guideline 1.3 term adherence.
   990→
   991→Kids Category apps or minor personal information collection (name, address, email, location, photos, videos, drawings, chat ability, personal data, persistent identifiers with above combination) must include privacy policy and applicable children's privacy statute compliance. Parental gate requirement (Kids Category) differs from privacy statute-parental consent. Guideline 2.3.8 "For Kids" and "For Children" terms Kids Category reservation requirement. Non-Kids-Category apps cannot include child-audience-implying name, subtitle, icon, screenshot, description terms.
   992→
   993→**5.1.5 Location Services**
   994→
   995→Directly relevant feature/service-related location service app use only. Emergency service provision or autonomous vehicle/aircraft control (small device lightweight drones, toys, remote car alarm systems exception) location-based API use prohibition. Collection, transmission, location data use before notification/consent obtaining required. Location Services app use explanation and best practice Human Interface Guidelines reference required.
   996→
   997→### 5.2 Intellectual Property
   998→
   999→App-only developer-created or license-use content inclusion. Intellectual property infringement removal. Competitor work "borrowing" removal.
  1000→
  1001→**5.2.1 Generally**
  1002→
  1003→Protected third-party material (trademarks, copyrighted works, patented ideas) non-permission use prohibition. Misleading, false, copycat representations, names, metadata bundle/developer name inclusion prohibited. Intellectual property owner or licensee app submission.
  1004→
  1005→**5.2.2 Third-Party Sites/Services**
  1006→
  1007→Third-party service use, access, monetization-access, content display requires service terms-specific permission. Authorization providing upon request.
  1008→
  1009→**5.2.3 Audio/Video Downloading**
  1010→
  1011→Illegal file sharing facilitation prohibition. Third-party source (Apple Music, YouTube, SoundCloud, Vimeo) media saving, converting, downloading ability prohibition without explicit authorization. Audio/video streaming may violate Terms of Use; pre-check required. Authorization provision upon request.
  1012→
  1013→**5.2.4 Apple Endorsements**
  1014→
  1015→**(a) Apple Source Implication**
  1016→- Apple app source/supplier or quality/functionality particular representation endorsement prohibition
  1017→
  1018→**(b) Editor's Choice**
  1019→- Apple applies badge automatically
  1020→
  1021→**5.2.5 Apple Products**
  1022→
  1023→Existing Apple product, interface (Finder), app (App Store, iTunes Store, Messages), or advertising theme confusingly similar app creation prohibition. Extensions, third-party keyboards, Sticker packs Apple emoji inclusion prohibition. iTunes and Apple Music preview music entertainment value use prohibition or unauthorized manner. Music preview providing requires iTunes/Apple Music link display. Activity ring display shouldn't Move, Exercise, Stand data visualize Activity control-resembling way. Human Interface Guidelines Activity ring use information. Apple Weather data app display WeatherKit documentation attribution requirement following.
  1024→
  1025→### 5.3 Gaming, Gambling, and Lotteries
  1026→
  1027→Gaming, gambling, lotteries present tricky management and regulation. Full legal obligation vetting and extra review-process time preparation. Considerations:
  1028→
  1029→**5.3.1** Sweepstakes and contest app developer sponsorship required.
  1030→
  1031→**5.3.2** Sweepstakes, contests, raffles official rules app presentation and Apple non-sponsorship/non-involvement clarity required.
  1032→
  1033→**5.3.3** In-app purchase real-money gaming credit/currency purchase prohibition.
  1034→
  1035→**5.3.4** Real-money gaming (sports betting, poker, casino, horse racing) or lottery apps require location necessary licensing/permissions, location geo-restriction, and App Store free requirement. Illegal gambling aid prohibition. Lottery apps consideration, chance, prize requirement.
  1036→
  1037→### 5.4 VPN Apps
  1038→
  1039→VPN service apps utilize NEVPNManager API and organization-enrolled developer offering only. User data collection and use pre-purchase or service use screen clear declaration required. VPN service apps cannot data sell, use, third-party disclose for any purpose. Privacy policy commitment required. VPN local law non-violation required. VPN license territory license information App Review Notes field provision.
  1040→
  1041→Parental control, content blocking, security apps from approved providers utilize NEVPNManager API. Guideline non-compliance results in removal and alternative distribution blocking and developer program removal.
  1042→
  1043→### 5.5 Mobile Device Management
  1044→
  1045→Mobile Device Management (MDM) apps offering services require Apple capability request. Commercial enterprises, educational institutions, government agencies, parental control service companies, device security companies offering only. User data collection and use pre-purchase or service use screen clear declaration required. MDM law non-violation required. MDM apps cannot data sell, use, third-party disclose for any purpose. Privacy policy commitment required.
  1046→
  1047→Limited cases third-party analytics permitting with developer MDM app performance data only collection/transmission (not user, device, other app data). Configuration profile apps adherence required.
  1048→
  1049→Guideline non-compliance results in removal and alternative distribution blocking and developer program removal.
  1050→
  1051→### 5.6 Developer Code of Conduct
  1052→
  1053→Respectful everyone treatment required (App Store review responses, customer support, Apple communication). Harassment, discriminatory practices, intimidation, bullying, other-encouragement prohibition. Manipulative/misleading behavior or fraud results in developer program removal.
  1054→
  1055→Customer trust cornerstone. Apps shouldn't prey on users, rip off customers, unwanted purchase tricks, unnecessary data force-sharing, tricky price raising, undelivered features/content charging, manipulative practice engagement (in or outside app).
  1056→
  1057→Developer Program account termination results from Developer Code of Conduct non-accordance. Written statement improvement-plan provision with Apple approval and change confirmation results in account restoration.
  1058→
  1059→**5.6.1 App Store Reviews**
  1060→
  1061→Customer reviews comprise app experience integral parts requiring respectful response. Targeted user-comment response required without personal information, spam, marketing inclusion.
  1062→
  1063→API use for app review prompting provided; inconvenience-free App Store rating/review. Custom review prompt disallowance.
  1064→
  1065→**5.6.2 Developer Identity**
  1066→
  1067→Verifiable Apple/customer information provision critical. Accurate self, business, offering representation required. Truth, relevance, currency information provision required for Apple/customer engagement understanding and issue contact.
  1068→
  1069→**5.6.3 Discovery Fraud**
  1070→
  1071→App Store integrity requirement and customer trust integrity. Chart, search, review, app-referral manipulation erodes customer trust and isn't permitted.
  1072→
  1073→**5.6.4 App Quality**
  1074→
  1075→Highest customer quality expectation and high quality maintenance promotes trust. High expectations indicators include excessive customer concern reports (negative reviews, excessive refund requests). Quality maintenance inability affects Developer Code of Conduct adherence determining.
  1076→
  1077→---
  1078→
  1079→## After You Submit
  1080→
  1081→App Store Connect submission and review-process entry following guidance:
  1082→
  1083→**Timing**
  1084→- App Review examines apps as soon as possible
  1085→- Complex apps or new issues present greater scrutiny/consideration requirement
  1086→- Repeated rejection and review manipulation results in longer review times
  1087→
  1088→**Status Updates**
  1089→- Current app status reflected in App Store Connect
  1090→
  1091→**Expedite Requests**
  1092→- Critical timing issues allow expedited review request
  1093→- Fellow developer respect-seeking only when truly needed
  1094→- System abuse results in future request rejection
  1095→
  1096→**Release Date**
  1097→- Future release date-set apps don't appear until that date, even if approved
  1098→- Up to 24-hour storefront appearance time
  1099→
  1100→**Rejections**
  1101→- Fair consistent guideline application goal; imperfection acknowledged
  1102→- Rejected apps should use App Store Connect communication with App Review team
  1103→- Additional information may enable store appearance and process improvement
  1104→
  1105→**Appeals**
  1106→- Outcome disagreement allows appeal submission
  1107→- Guideline change suggestion may improve process
  1108→
  1109→**Bug Fix Submissions**
  1110→- Already-published/alternative-distribution apps experience bug fixes undelayed for guideline violations except legal/safety-related
  1111→- Qualified rejected apps using this process should communicate with App Review team indicating intention and next-submission issue addressing plan
  1112→
  1113→---
  1114→
  1115→## Final Note
  1116→
  1117→Apple encourages developer innovation with excitement. Last Updated: February 6, 2026.
  1118→
  1119→---
  1120→
  1121→## Response Summary
  1122→
  1123→The page contains Apple's comprehensive App Store Review Guidelines covering five main sections: Safety (objectionable content, user-generated content, kids, physical harm, data security), Performance (completeness, beta testing, metadata accuracy, hardware compatibility, software requirements), Business (payments, subscriptions, other monetization), Design (copycats, functionality, spam, extensions, Apple services), and Legal (privacy, intellectual property, gaming/gambling, VPNs, MDM, conduct). Guidelines apply to standard App Store distribution and, where noted, to notarization for alternative distribution in the EU and Japan.