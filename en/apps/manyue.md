---
layout: app
app_id: man_yue
title: 'ManYue: Comic Reader for iPhone and iPad'
description: Learn about ManYue comic imports, offline reading, WebDAV, SMB and personal comic servers, then choose a tutorial
  for your library.
permalink: /en/apps/manyue/
modified: 2026-12-01
lang: en
source_url: /apps/manyue/
---

ManYue is a **comic reader and personal library app for iPhone and iPad**. Read imported files, add your own sources or connect a NAS or comic server. Its English App Store title is “ManYue: Manga & Comic Reader”; it is called 漫阅+ in Chinese.

**You add the comic files and sources yourself.** ManYue supplies reading and organisation tools. Available content depends on your files, sources and servers.

## Start where your comics are

| Where your content lives | A suitable starting point |
| --- | --- |
| The Files app on iPhone or iPad | [Import a local comic]({{ '/en/guides/manyue-getting-started/' | relative_url }}) in CBZ, CBR, CB7, ZIP, RAR, 7z, PDF or another supported format |
| Already imported or downloaded to the device | [Check offline reading]({{ '/en/guides/manyue-offline-preflight/' | relative_url }}) before travelling |
| A personal NAS or cloud drive | Follow the [WebDAV]({{ '/en/guides/manyue-webdav-library/' | relative_url }}) or [SMB]({{ '/en/guides/manyue-smb-library/' | relative_url }}) connection guide |
| Your own comic server | Start with [Komga]({{ '/en/guides/manyue-komga-library/' | relative_url }}) or [Kavita]({{ '/en/guides/manyue-kavita-library/' | relative_url }}); Suwayomi / Tachidesk and LANraragi are also supported |
| A source you have chosen | [Import your own comic source]({{ '/en/guides/manyue-source-import/' | relative_url }}) as a JS / .ManYue file or source URL |

For a first test, use one local file you own or are authorised to read: [import a local comic and check offline reading]({{ '/en/guides/manyue-getting-started/' | relative_url }}).

## Reading and organisation

ManYue offers single- and double-page layouts, portrait and landscape reading, image zoom and light or dark themes. Shelf groups, reading history, bookmarks and a to-read list help organise a collection and return to your place.

Reading history, favourites and app settings can sync through iCloud or WebDAV. This does not mean every comic file is copied to the other device. For offline reading, confirm that the content has been imported or downloaded on the device you will use.

## NAS, servers and membership

The store description lists iCloud / WebDAV sync, cloud-storage import and SMB among Pro benefits. Server libraries, image enhancement and batch operations are listed among Ultra benefits. Check the current in-app purchase screen and your regional store for benefits and pricing.

OPDS-PSE supports reading page by page. A regular OPDS entry that supplies only a whole-file download does not provide that same experience. Before connecting, check the interface your server actually exposes rather than treating all OPDS support as identical.

## Common questions

### Does ManYue include comics?

No. You add comic files, sources or a personal server. Content and availability vary by source.

### Can I read offline?

Yes, for content already imported or downloaded to the device. An item appearing in a remote catalogue is not proof that its file is saved locally.

### Can it read CBZ, CBR and PDF?

The public description lists these formats, as well as CB7, ZIP, RAR and 7z. The compression method, file integrity and contents still matter; this is not a guarantee for every encrypted or unusual archive.

### Can it connect to Komga or Kavita?

Yes. Public information lists Komga, Kavita, Suwayomi / Tachidesk, LANraragi and OPDS / Ubooquity libraries. You need an accessible server and the relevant account. Some capabilities require Ultra.

## Version and sources

Checked on 1 December 2026: [Apple’s China lookup](https://itunes.apple.com/lookup?id=6753895889&country=cn&entity=software) lists **2.0.8**, requiring iOS / iPadOS 15.0 or later. Its published release notes match the 2.0.7 notes retained below; this does not establish additional features or interface steps. No physical-device acceptance test was performed.


Checked on 24 November 2026: the [China public lookup](https://itunes.apple.com/lookup?id=6753895889&country=cn&entity=software) lists **2.0.7**, requiring iOS / iPadOS 15.0 or later. The release notes say downloaded comic covers are saved to the system photo library by default, describe improvements to iPad navigation, settings and the built-in web view, and add opening and importing `.js` comic-source files from the Files app. These are public release notes; permissions and device behaviour depend on the actual interface. No device acceptance test was performed here.

Rechecked on 18 November 2026: the [China public lookup](https://itunes.apple.com/lookup?id=6753895889&country=cn&entity=software&timestamp=20261118) lists **2.0.6**, requiring iOS / iPadOS 15.0 or later. Public release notes add iCloud backup recovery: export all cloud copies before choosing a backup to address sync conflicts. They also describe stronger integrity checks, preservation of original copies, interrupted-recovery continuation, and improved export progress, failure messages and setup guidance. These are release-note statements, not claims that this introduction performed actual backup recovery or acceptance tests on each device.

The earlier verification dates and release history below are retained to identify historical conditions.

Checked on 14 November 2026: the China App Store listed **2.0.5**, requiring iOS or iPadOS 15.0 or later. This introduction uses the [ManYue App Store page](https://apps.apple.com/cn/app/id6753895889), [Apple’s public lookup API](https://itunes.apple.com/lookup?id=6753895889&country=cn&entity=software&timestamp=20261110) and feature entry points. It does not claim physical-device testing.

## Public changes in 2.0.5 (history)

Local and WiFi importing improve large-file handling, with a 2 GB per-file limit for WiFi imports. This limit does not describe every source or format. The update also improves EPUB image order and comic sorting, rendering and continuous preloading, background reading-record sync, and iPad window resizing, popover placement and taps after rotation. These are public release notes; check your own small files and installed version rather than treating the notes as completed physical-device acceptance tests.
