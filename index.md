---
title: YouTube OS
---

# YouTube OS — personal Shorts production pipeline

YouTube OS is a **single-user, personal automation tool** built and operated by
one individual creator. It produces original short-form videos (scripts,
narration, and editing are all created by the operator's own tooling) and
uploads them to the operator's **own YouTube channels** using the YouTube Data
API. It also reads comments on those same channels to help the operator draft
replies, and reads the operator's own channel analytics to inform future
content.

- **Users:** exactly one — the channel owner. There is no sign-up, no
  third-party access, and no hosted service.
- **Channels served:** only channels owned by the operator's own Google
  accounts, authorized via OAuth.
- **What it never does:** no scraping of other creators' data, no bulk data
  harvesting, no competitive analytics, no resale or sharing of any YouTube
  data.

## Privacy Policy

*Effective date: July 2, 2026*

YouTube OS uses YouTube API Services. By using the tool, the single operator
agrees to the [YouTube Terms of Service](https://www.youtube.com/t/terms) and
the [Google Privacy Policy](http://www.google.com/policies/privacy).

1. **What data is accessed.** Via the YouTube Data API and YouTube Analytics
   API, the tool accesses only the operator's own channel data: video metadata
   it uploads, comments left on the operator's own videos, and aggregate
   analytics for the operator's own channels.
2. **What is stored.** Video metadata, comment text, and analytics snapshots
   for the operator's own channels are cached in local files on the operator's
   personal computer, solely to run the pipeline (e.g., avoiding duplicate
   replies, tracking performance). Nothing is stored in the cloud and nothing
   is shared with any third party.
3. **No third-party users.** The tool has a single user (the operator), so it
   collects no personal information from anyone else. Commenters' public
   display names and comment text are processed only to draft replies on the
   operator's own videos and are retained no longer than 30 days.
4. **Data deletion.** All stored API data can be deleted at any time by
   deleting the tool's local state files. To revoke the tool's access entirely,
   visit [Google security settings](https://security.google.com/settings/security/permissions).
5. **Cookies / tracking.** This site and the tool use no cookies and no
   tracking.
6. **Contact.** Questions about this policy: `adriancisnerosspeed@gmail.com`.

## Terms of Service

YouTube OS is personal software operated by its owner for their own channels.
It is not offered as a service to others. Its use of YouTube API Services is
governed by the [YouTube API Services Terms of Service](https://developers.google.com/youtube/terms/api-services-terms-of-service).
