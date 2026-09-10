# Kellana Mobile — Bug Report Summary

> **31 defects** logged during test execution. Full detail — reproduction steps, environment, and evidence — is in the source spreadsheet under `bug-reports/`.

| ID | Title | Priority | Severity | Stage | Area |
|---|---|---|---|---|---|
| KEL-MOB-BUG-001 | Android login rejects a valid registered email as an invalid format | Critical | Critical | Closed | Android; Authentication; Functional |
| KEL-MOB-BUG-002 | A fast carousel swipe skips two homepage slides | Medium | Medium | New | Android; iOS; Homepage; Carousel; Gesture |
| KEL-MOB-BUG-003 | Educate Yourself carousel animation is not smooth on iOS | Medium | Medium | New | iOS; Media; Carousel; Performance |
| KEL-MOB-BUG-004 | Forgot Password request fails to send the recovery email | Critical | High | New | Android; iOS; Password Recovery; Email |
| KEL-MOB-BUG-005 | Forgot Password link is obscured by the iPhone notch | High | High | New | iOS; Password Recovery; Safe Area; UI |
| KEL-MOB-BUG-006 | Waqf Association homepage images take about 30 seconds to appear on iOS | High | Medium | Closed | iOS; Homepage; Images; Performance |
| KEL-MOB-BUG-007 | National Center and Kellana sidebar logos are non-functional | Medium | Medium | New | Android; iOS; Sidebar; Branding; Navigation |
| KEL-MOB-BUG-008 | Returning to Home reloads content but retains the previous scroll position | Medium | Medium | New | Android; iOS; Homepage; Navigation; State |
| KEL-MOB-BUG-009 | Who We Are structure and leadership content do not match the approved hierarchy | High | High | New | Android; iOS; About; Content; Data |
| KEL-MOB-BUG-010 | Board Members navigation opens the incorrect Who We Are members content | High | High | New | Android; iOS; Board Members; Navigation; Data |
| KEL-MOB-BUG-011 | A loading-like blank gap remains after releasing the final page overscroll | Low | Low | New | Android; iOS; Scrolling; UI |
| KEL-MOB-BUG-012 | PDF viewer and download flow fails or behaves inconsistently on iOS and Android | High | High | New | Android; iOS; PDF; Viewer; Download; Governance; Resources |
| KEL-MOB-BUG-013 | Governance categories display incorrectly mapped document data | High | High | New | Android; iOS; Governance; Data Mapping |
| KEL-MOB-BUG-014 | Membership icons are oversized on Android and iOS | Medium | Low | New | Android; iOS; Membership; UI |
| KEL-MOB-BUG-015 | An active program opened from the sidebar is reported as inactive | High | High | Closed | Android; iOS; Programs; Sidebar; Navigation |
| KEL-MOB-BUG-016 | Old Password visibility toggle does not hide the password on Android | High | High | New | Android; Password Recovery; Password Visibility; Security; UI |
| KEL-MOB-BUG-017 | Invalid password-format message overlaps the password input on Android and iOS | High | Medium | New | Android; iOS; Password Recovery; Validation; UI |
| KEL-MOB-BUG-018 | Media Center date filter provides only a Gregorian calendar and no Hijri option | Medium | Medium | New | Android; iOS; Media Center; Date Filter; Hijri; Localization |
| KEL-MOB-BUG-019 | Five Media Center news items are displayed without images | High | Medium | New | Android; iOS; Media Center; News; Images |
| KEL-MOB-BUG-020 | Populate Media Center Deals and Events sections with content | Low | Low | New | Android; iOS; Media Center; Deals; Events; Enhancement |
| KEL-MOB-BUG-021 | iOS native Back control and swipe-back gesture do not navigate to the previous screen | High | High | New | iOS; Navigation; Back Control; Swipe Gesture |
| KEL-MOB-BUG-022 | Android system Back redirects to Personal Information instead of Home | High | High | New | Android; Navigation; System Back; Personal Information; Home |
| KEL-MOB-BUG-023 | OTP resend cooldown timer is missing on Android and iOS | High | Medium | New | Android; iOS; Password Recovery; OTP; Resend Timer; UI |
| KEL-MOB-BUG-024 | OTP requests are not rate-limited after repeated resend attempts | High | High | New | Backend; Android; iOS; Password Recovery; OTP; Rate Limiting; Security |
| KEL-MOB-BUG-025 | My Requests tabs are displayed in the incorrect order | Medium | Medium | New | Android; iOS; My Requests; Tabs; RTL; Navigation; UI |
| KEL-MOB-BUG-026 | Top Status Bar Height Is Too Large and Overlaps Header Logos on Android and iOS | High | Medium | New | Android; iOS; Status Bar; Safe Area; Header; Logos; UI |
| KEL-MOB-BUG-027 | Submitted program application does not appear in My Requests | High | High | New | Android; iOS; Programs; Submission; My Requests; Data Synchronization |
| KEL-MOB-BUG-028 | Program Images Do Not Open When Tapped for Two Kidney Programs | Medium | Medium | New | Android; iOS; Programs; Images; Preview; Kidney Programs; Media; Initial Execution |
| KEL-MOB-BUG-029 | My Requests Has No Search Bar and Program Application Actions Allow an Incorrect Duplicate Flow | High | High | New | Android; iOS; My Requests; Search; Programs; Apply CTA; Edit Submission; Duplicate Prevention |
| KEL-MOB-BUG-030 | Successful Volunteer and Program submission does not redirect to the corresponding My Requests tab | Medium | Medium | New | Android; iOS; Volunteer; Programs; Submission; My Requests; Navigation |
| KEL-MOB-BUG-031 | Form submission does not scroll to or focus the first missing required field | Medium | Medium | New | Android; iOS; Volunteer; Form; Validation; Required Fields; Navigation |

## Selected defects — detail

### KEL-MOB-BUG-001 — Android login rejects a valid registered email as an invalid format
**Priority:** Critical · **Severity:** Critical · **Stage:** Closed  
*Area:* Android; Authentication; Functional  

After successful registration on Android, entering the same valid email and the correct password on the Login page is rejected with an invalid email-format message. The registered user is therefore blocked from accessing authenticated features even though the credentials are valid.

### KEL-MOB-BUG-002 — A fast carousel swipe skips two homepage slides
**Priority:** Medium · **Severity:** Medium · **Stage:** New  
*Area:* Android; iOS; Homepage; Carousel; Gesture  

A single fast swipe on the Homepage carousel advances two slides instead of one. This causes users to skip featured content and makes gesture navigation inconsistent.

### KEL-MOB-BUG-003 — Educate Yourself carousel animation is not smooth on iOS
**Priority:** Medium · **Severity:** Medium · **Stage:** New  
*Area:* iOS; Media; Carousel; Performance  

On iOS, the Educate Yourself carousel visibly stutters during slide movement and settling. Its animation is noticeably less smooth than the Android version and gives the section an unstable appearance.

### KEL-MOB-BUG-004 — Forgot Password request fails to send the recovery email
**Priority:** Critical · **Severity:** High · **Stage:** New  
*Area:* Android; iOS; Password Recovery; Email  

Submitting a valid registered email from Forgot Password fails on both Android and iOS, and no recovery email is received. Users who forget their passwords cannot recover access to their accounts.

### KEL-MOB-BUG-005 — Forgot Password link is obscured by the iPhone notch
**Priority:** High · **Severity:** High · **Stage:** New  
*Area:* iOS; Password Recovery; Safe Area; UI  

On iPhones with a notch or Dynamic Island, the Forgot Password link is positioned inside the top system safe-area and becomes partially or fully obscured. The control may be difficult or impossible to see and tap.

### KEL-MOB-BUG-006 — Waqf Association homepage images take about 30 seconds to appear on iOS
**Priority:** High · **Severity:** Medium · **Stage:** Closed  
*Area:* iOS; Homepage; Images; Performance  

While the user is authenticated on iOS, Waqf Association images on the Homepage remain blank for approximately 30 seconds. The delay makes the content appear incomplete even when a network connection is available.

### KEL-MOB-BUG-007 — National Center and Kellana sidebar logos are non-functional
**Priority:** Medium · **Severity:** Medium · **Stage:** New  
*Area:* Android; iOS; Sidebar; Branding; Navigation  

The National Center and Kellana logos are displayed in the sidebar on Android and iOS but do not respond to interaction or trigger their intended action. The associated branding or navigation behavior is therefore unavailable.

### KEL-MOB-BUG-008 — Returning to Home reloads content but retains the previous scroll position
**Priority:** Medium · **Severity:** Medium · **Stage:** New  
*Area:* Android; iOS; Homepage; Navigation; State  

Returning to Home after scrolling and visiting another screen reloads the page but retains the previous scroll position. The user lands midway through the refreshed Homepage instead of returning to its beginning.

### KEL-MOB-BUG-009 — Who We Are structure and leadership content do not match the approved hierarchy
**Priority:** High · **Severity:** High · **Stage:** New  
*Area:* Android; iOS; About; Content; Data  

About > Who We Are uses incorrect labels, content hierarchy, and leadership order on Android and iOS. The first section is named عن الجمعية instead of التعريف بالجمعية, the current Chairman is placed where King Salman should appear first, and the approved four-section structure is not represented correctly.

### KEL-MOB-BUG-010 — Board Members navigation opens the incorrect Who We Are members content
**Priority:** High · **Severity:** High · **Stage:** New  
*Area:* Android; iOS; Board Members; Navigation; Data  

Selecting Board Members opens members data reused from Who We Are instead of the correct Board Members destination. Users are shown the wrong official member information from a primary navigation item.

### KEL-MOB-BUG-011 — A loading-like blank gap remains after releasing the final page overscroll
**Priority:** Low · **Severity:** Low · **Stage:** New  
*Area:* Android; iOS; Scrolling; UI  

After pulling beyond the bottom boundary of the final page and releasing it, a blank loading-like gap remains visible. The content does not return cleanly to its normal scrolling boundary.

### KEL-MOB-BUG-012 — PDF viewer and download flow fails or behaves inconsistently on iOS and Android
**Priority:** High · **Severity:** High · **Stage:** New  
*Area:* Android; iOS; PDF; Viewer; Download; Governance; Resources  

PDF viewing and downloading is unreliable across iOS and Android. iOS may remain on a loading state or preview the file instead of downloading it, while Android may report that the PDF cannot be displayed or complete the download without in-app feedback. Users cannot reliably view or save official documents.

