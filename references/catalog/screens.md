# Product Screens Catalog
**File key:** `5p9uRBAKrhRT2bICES69d2`
**Total:** 175 components (LTR + RTL pairs, some LTR-only)

> **Placing a screen needs its component *key*, not its node ID.** Node IDs here are file-local and can't be resolved from the deck file. Look up the key for any node ID below in [`component-keys.md`](component-keys.md), then `importComponentByKeyAsync(key)` → `createInstance()` (or `swapComponent`). Keys are pre-baked there — no per-asset resolution round-trip needed.

**Direction rule:** Ask once at brief time — "Should product screens be in English (LTR) or Arabic (RTL)?" — use that direction for all screens in the deck. Default to LTR if unspecified.

**Selection guide:** Match the screen to the slide's product topic. If a slide explains "how Pay in 4 works at checkout," use a `Checkout` or `Pay over time` screen. If it's about account balance, use `Cash Account / Account`.

---

**Contents:** Tabby Card · Cash Card · Cash Account · Tabby+ · Payments/Money tab · Marketplace · Checkout · Pay over time/Pay in 4 · Pay next month · Price comparison · Global Transfers · Support/Help Center Chat · In-Store Maps · Referral · Education · Business · Marketing Solutions

## Tabby Card (12)

| Component name | ID |
|---|---|
| `Screens / Tabby Card / Card-wallet / LTR` | `921:75129` |
| `Screens / Tabby Card / Card-wallet / RTL` | `921:75130` |
| `Screens / Tabby Card / Card-wallet w Number / LTR` | `1829:29413` |
| `Screens / Tabby Card / Card-wallet w Number / RTL` | `1829:29419` |
| `Screens / Tabby Card / Frozen card / LTR` | `921:76261` |
| `Screens / Tabby Card / Frozen card / RTL` | `921:76260` |
| `Screens / Tabby Card / History / LTR` | `921:76699` |
| `Screens / Tabby Card / History / RTL` | `921:76700` |
| `Screens / Tabby Card / Select purchases to split / LTR` | `1734:25683` |
| `Screens / Tabby Card / Select purchases to split / RTL` | `2286:33427` |
| `Screens / Tabby Card / Cashback categories / LTR` | `1735:26587` |
| `Screens / Tabby Card / Cashback categories / RTL` | `2286:33433` |

## Cash Card (10)

| Component name | ID |
|---|---|
| `Screens / Cash Card / Card-wallet / LTR` | `868:89008` |
| `Screens / Cash Card / Card-wallet / RTL` | `868:89055` |
| `Screens / Cash Card / Card-wallet w number / LTR` | `1824:29352` |
| `Screens / Cash Card / Card-wallet w number / RTL` | `1824:29358` |
| `Screens / Cash Card / History / LTR` | `832:4615` |
| `Screens / Cash Card / History / RTL` | `832:4616` |
| `Screens / Cash Card / Frozen card / LTR` | `832:7633` |
| `Screens / Cash Card / Frozen card / RTL` | `868:88508` |
| `Screens / Cash Card / Trust this device / LTR` | `868:88812` |
| `Screens / Cash Card / Trust this device / RTL` | `868:88813` |

## Cash Account (24)

| Component name | ID |
|---|---|
| `Screens / Cash Account / Account / LTR` | `912:64972` |
| `Screens / Cash Account / Account / RTL` | `912:64973` |
| `Screens / Cash Account / Account 0 / LTR` | `2162:32296` |
| `Screens / Cash Account / Account 0 / RTL` | `2162:32300` |
| `Screens / Cash Account / Send & Receive / LTR` | `912:74308` |
| `Screens / Cash Account / Send & Receive / RTL` | `912:74309` |
| `Screens / Cash Account / Send to / LTR` | `1281:103050` |
| `Screens / Cash Account / Send to / RTL` | `1281:103051` |
| `Screens / Cash Account / Amount / LTR` | `2180:60272` |
| `Screens / Cash Account / Amount / RTL` | `2180:60273` |
| `Screens / Cash Account / Top up / LTR` | `2180:60585` |
| `Screens / Cash Account / Top up / RTL` | `2180:60584` |
| `Screens / Cash Account / International / LTR` | `1832:41783` |
| `Screens / Cash Account / International / RTL` | `1832:41786` |
| `Screens / Cash Account / Categories / LTR` | `1410:96450` |
| `Screens / Cash Account / Categories / RTL` | `1410:96481` |
| `Screens / Cash Account / Categories Transfers / LTR` | `1524:22417` |
| `Screens / Cash Account / Categories Transfers / RTL` | `1524:22419` |
| `Screens / Cash Account / Send Local / Transfers / LTR` | `2150:34602` |
| `Screens / Cash Account / Send Local / Transfers / RTL` | `1958:29525` |
| `Screens / Cash Account / Success / LTR` | `1687:35931` |
| `Screens / Cash Account / Success / RTL` | `1691:116415` |
| `Screens / Cash Account / Notifications / LTR` | `1958:29524` |
| `Screens / Cash Account / Notifications / RTL` | `2162:32299` |

## Tabby+ (10)

| Component name | ID |
|---|---|
| `Screens / Tabby+ / Hero / LTR` | `1691:139477` |
| `Screens / Tabby+ / Hero / RTL` | `1691:139478` |
| `Screens / Tabby+ / Categories / LTR` | `1691:173950` |
| `Screens / Tabby+ / Categories / RTL` | `1691:174177` |
| `Screens / Tabby+ / Categories 5% / LTR` | `2161:32721` |
| `Screens / Tabby+ / Categories 5% / RTL` | `2161:32727` |
| `Screens / Tabby+ / Split in 6 / LTR` | `1752:33646` |
| `Screens / Tabby+ / Split in 6 / RTL` | `1832:29381` |
| `Screens / Tabby+ / Active subscription / LTR` | `1884:40716` |
| `Screens / Tabby+ / Active subscription / RTL` | `2844:41578` |

## Payments / Money tab (14)

| Component name | ID |
|---|---|
| `Screens / Money tab / UAE / LTR` | `940:36317` |
| `Screens / Money tab / UAE / RTL` | `940:36316` |
| `Screens/ Payments / History / UAE / LTR` | `1939:143832` |
| `Screens/ Payments / History / UAE / RTL` | `1939:143834` |
| `Screens/ Payments / Pay Later Purchases / UAE / LTR` | `1939:143833` |
| `Screens/ Payments / Pay Later Purchases / UAE / RTL` | `1939:143835` |
| `Screens/ Payments / History / KSA + KWT / LTR` | `1939:143836` |
| `Screens/ Payments/ History / KSA + KWT / RTL` | `1939:143838` |
| `Screens/ Payments / Pay Later Purchases / KSA + KWT / LTR` | `1939:143837` |
| `Screens/ Payments / Pay Later Purchases / KSA + KWT / RTL` | `1939:143839` |
| `Screens/ Payments / Generic / LTR` | `1939:143840` |
| `Screens/ Payments / Generic / RTL` | `1939:143843` |
| `Screens/ Payments / Generic / Success / LTR` | `1939:143841` |
| `Screens/ Payments / Generic / Success / RTL` | `1939:143842` |

## Marketplace (18)

| Component name | ID |
|---|---|
| `Screens / Marketplace / Discover / Generic / LTR` | `944:92679` |
| `Screens / Marketplace / Discover / Generic / RTL` | `944:92682` |
| `Screens / Marketplace / Stores / Generic / LTR` | `944:92680` |
| `Screens / Marketplace / Stores / Generic / RTL` | `944:92681` |
| `Screens / Marketplace / Deals / Generic / LTR` | `1975:32508` |
| `Screens / Marketplace / Deals / Generic / RTL` | `1985:30081` |
| `Screens / Marketplace / Discover / UAE / LTR` | `944:92683` |
| `Screens / Marketplace / Discover / UAE / RTL` | `944:92686` |
| `Screens / Marketplace / Stores / UAE / LTR` | `944:92684` |
| `Screens / Marketplace / Stores / UAE / RTL` | `944:92685` |
| `Screens / Marketplace / Discover / KSA / LTR` | `944:92687` |
| `Screens / Marketplace / Discover / KSA / RTL` | `944:92690` |
| `Screens / Marketplace / Stores / KSA / LTR` | `944:92688` |
| `Screens / Marketplace / Stores / KSA / RTL` | `944:92689` |
| `Screens / Marketplace / Discover / KW / LTR` | `944:92691` |
| `Screens / Marketplace / Discover / KW / RTL` | `944:92694` |
| `Screens / Marketplace / Stores / KW / LTR` | `944:92692` |
| `Screens / Marketplace / Stores / KW / RTL` | `944:92693` |

## Checkout (6)

| Component name | ID |
|---|---|
| `Screens / Checkout / Pay in 4 / UAE / LTR` | `971:27257` |
| `Screens / Checkout / Pay in 4 / UAE / RTL` | `971:27258` |
| `Screens / Checkout / Pay in 4 / KSA / LTR` | `971:27259` |
| `Screens / Checkout / Pay in 4 / KSA / RTL` | `971:27260` |
| `Screens / Checkout / Pay in 4 / KW / LTR` | `971:27261` |
| `Screens / Checkout / Pay in 4 / KW / RTL` | `971:27264` |

## Pay over time / Pay in 4 (10)

| Component name | ID |
|---|---|
| `Screens / Pay over time / 4 / LTR` | `2038:29695` |
| `Screens / Pay over time / 4 / RTL` | `812:1082` |
| `Screens / Pay over time / 6 / LTR` | `2477:35498` |
| `Screens / Pay over time / 6 / RTL` | `2477:35497` |
| `Screens / Pay over time / 8 / LTR` | `2623:135370` |
| `Screens / Pay over time / 8 / RTL` | `2623:135371` |
| `Screens / Pay in 4 / Repayment schedule / UAE / LTR` | `2044:135157` |
| `Screens / Pay in 4 / Repayment schedule / UAE / RTL` | `2044:135158` |
| `Screens / Pay in 4 / Repayment schedule / Generic / LTR` | `2067:30669` |
| `Screens / Pay in 4 / Repayment schedule / Generic / RTL` | `2067:30672` |

## Pay next month (2)

| Component name | ID |
|---|---|
| `Screens / Pay next month / Other options / LTR` | `1012:78748` |
| `Screens / Pay next month / Other options / RTL` | `1012:78747` |

## Price comparison (2)

| Component name | ID |
|---|---|
| `Screens / Price comparison / Iphone / Generic / LTR` | `1013:17839` |
| `Screens / Price comparison / Iphone / Generic / RTL` | `1013:17840` |

## Global Transfers (16)

| Component name | ID |
|---|---|
| `Screens / Global Transfers / Select Country / LTR` | `2391:44459` |
| `Screens / Global Transfers / Select Country / RTL` | `2828:155628` |
| `Screens / Global Transfers / Enter amount / LTR` | `2391:44460` |
| `Screens / Global Transfers / Enter amount / RTL` | `2825:156565` |
| `Screens / Global Transfers / Success / LTR` | `2391:44461` |
| `Screens / Global Transfers / Transfer details / LTR` | `2543:37398` |
| `Screens / Global Transfers / Transfer details / RTL` | `2825:156567` |
| `Screens / Global Transfers / Cash Account / LTR` | `2392:38080` |
| `Screens / Global Transfers / Cash Account / RTL` | `2828:157306` |
| `Screens / Global Transfers / Cash Account Zero / LTR` | `2579:36861` |
| `Screens / Global Transfers / Cash Account Zero / RTL` | `2828:157307` |
| `Screens / Global Transfers / Rates / LTR` | `2874:45595` |
| `Screens / Global Transfers / Rates / RTL` | `2874:45597` |
| `Screens / Global Transfers / Top Up Amouth / LTR` | `2545:37687` |
| `Screens / Global Transfers / Top Up Options / LTR` | `2545:37688` |
| `Screens / Global Transfers / Lulu KYC / LTR` | `2547:38363` |

## Support / Help Center Chat (8)

| Component name | ID |
|---|---|
| `Screens / Support / Chat / LTR` | `1334:99375` |
| `Screens / Support / Chat / RTL` | `1334:99374` |
| `Screens / Support / Chat / Conversation / LTR` | `2224:33211` |
| `Screens / Support / Chat / Conversation / RTL` | `2224:33212` |
| `Screens / Support / Question / LTR` | `2284:33802` |
| `Screens / Support / Question / RTL` | `2284:33805` |
| `Screens / Support / Contact / LTR` | `2284:33803` |
| `Screens / Support / Contact / RTL` | `2284:33804` |

## In-Store Maps (6)

| Component name | ID |
|---|---|
| `Screens/In-Store Maps/UAE/LTR` | `2384:121316` |
| `Screens/In-Store Maps/UAE/RTL` | `2384:121317` |
| `Screens/In-Store Maps/KSA/LTR` | `2893:42518` |
| `Screens/In-Store Maps/KSA/RTL` | `2893:42519` |
| `Screens/In-Store Maps/KUW/LTR` | `2898:146838` |
| `Screens/In-Store Maps/KUW/RTL` | `2898:146839` |

## Referral (4)

| Component name | ID |
|---|---|
| `Screens / Referral / Earned / UAE / LTR` | `2039:115989` |
| `Screens / Referral / Earned / UAE / RTL` | `2039:115990` |
| `Screens / Referral / Earned / KSA / LTR` | `2039:115991` |
| `Screens / Referral / Earned / KSA / RTL` | `2039:115992` |

## Education (16)

| Component name | ID |
|---|---|
| `Screens / Education / Pay in 4 / UAE / LTR` | `1487:22948` |
| `Screens / Education / Pay in 4 / UAE / RTL` | `1395:94778` |
| `Screens / Education / Pay in 4 / KSA / LTR` | `2490:144700` |
| `Screens / Education / Pay in 4 / KSA / RTL` | `2490:144701` |
| `Screens / Education / Payments / UAE / LTR` | `1424:96323` |
| `Screens / Education / Payments / UAE / RTL` | `1424:96324` |
| `Screens / Education / Pay over time / UAE / LTR` | `1395:95702` |
| `Screens / Education / Pay over time / UAE / RTL` | `1395:95701` |
| `Screens / Education / Pay over time / KSA / LTR` | `2522:48184` |
| `Screens / Education / Pay over time / KSA / RTL` | `2522:48181` |
| `Screens / Education / Payments / KSA / LTR` | `2522:48183` |
| `Screens / Education / Payments / KSA / RTL` | `2522:48182` |
| `Screens / Education / Get paid upfront / UAE / LTR` | `1424:96656` |
| `Screens / Education / Get paid upfront / UAE / RTL` | `1424:96657` |
| `Screens / Education / Payment link / UAE / LTR` | `2653:37128` |
| `Screens / Education / Payment link / UAE / RTL` | `2653:37127` |

## Business (4)

| Component name | ID |
|---|---|
| `Screens / Business / Payment links / LTR` | `2523:51080` |
| `Screens / Business / Payment links / RTL` | `2523:51081` |
| `Screens / Business / Listing / LTR` | `2894:144159` |
| `Screens / Business / Listing / RTL` | `2894:144160` |

## Marketing Solutions (13)

| Component name | ID |
|---|---|
| `Screens / Marketing Solutions / Fashion / UAE / LTR` | `2861:142630` |
| `Screens / Marketing Solutions / Fashion / UAE / RTL` | `2861:142631` |
| `Screens / Marketing Solutions / Furniture / UAE / LTR` | `2861:142629` |
| `Screens / Marketing Solutions / Furniture / UAE / RTL` | `2861:142632` |
| `Screens / Marketing Solutions / Favourites / LTR` | `2863:147713` |
| `Screens / Marketing Solutions / Fashion / KSA / LTR` | `2861:142634` |
| `Screens / Marketing Solutions / Fashion / KSA / RTL` | `2861:142635` |
| `Screens / Marketing Solutions / Furniture / KSA / LTR` | `2861:142633` |
| `Screens / Marketing Solutions / Furniture / KSA / RTL` | `2861:142636` |
| `Screens / Marketing Solutions / Fashion / KUW / LTR` | `2898:146835` |
| `Screens / Marketing Solutions / Fashion / KUW / RTL` | `2898:146836` |
| `Screens / Marketing Solutions / Furniture / KUW / LTR` | `2898:146834` |
| `Screens / Marketing Solutions / Furniture / KUW / RTL` | `2898:146837` |
