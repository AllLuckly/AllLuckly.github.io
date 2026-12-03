---
layout: app
app_id: nas_book
title: 'Book Isle: Ebook Reader for iPhone and iPad'
description: Learn about Book Isle local imports, WebDAV, SMB, OPDS, Calibre, notes and reading-data sync through a tutorial
  learning path.
permalink: /en/apps/nasbook/
modified: 2026-12-03
lang: en
source_url: /apps/nasbook/
---

Book Isle brings local ebooks and personal NAS libraries onto an iPhone or iPad bookshelf. It is for readers who already have book files and want to organise them, read and keep notes. The Chinese app name is 书屿.

## Begin with a local book or a server?

For your first use, prepare one DRM-free TXT, EPUB or PDF and check its title, table of contents and text. Once reading works as expected, add a remote source. WebDAV, SMB, OPDS and Calibre expose different services; choose the interface your server actually enables rather than configuring every entry point.

| Where your books are | Choose a tutorial |
| --- | --- |
| Local files on iPhone or iPad | [Import an EPUB and resume reading]({{ '/en/guides/nasbook-getting-started/' | relative_url }}) |
| A NAS or private cloud folder | Connect through [WebDAV]({{ '/en/guides/nasbook-webdav-library/' | relative_url }}) or [SMB]({{ '/en/guides/nasbook-smb-library/' | relative_url }}) |
| An ebook catalogue | [Browse an OPDS library and download a book]({{ '/en/guides/nasbook-opds-library/' | relative_url }}) |
| A Calibre library on your computer | [Connect to Calibre Content Server]({{ '/en/guides/nasbook-calibre-server/' | relative_url }}) |

Seeing a title in a remote list and having a complete download are different states. Before reading offline, disconnect the network and open the chapters you need. When changing devices, handle reading data and book files separately.

## Understand what each format supports

Alongside TXT, EPUB and PDF, Book Isle has handling options for Markdown, HTML, FB2, RTF, DOCX, CBZ and other formats. A converted document may read differently from its original layout. Check paragraphs, images and the table of contents after importing.

In the checked version, **MOBI, AZW, AZW3, CBR and DJVU mainly support management and sync**. A format appearing on the shelf does not establish full reading support. To read now, supply a supported format; changing a filename extension does not convert a file.

## Keep your reading records

Bookmarks mark places to revisit, notes hold your thoughts, and tags or reading status help organise the library. Try each with one test book before organising a large collection so the different records are easy to understand.

[WebDAV sync]({{ '/en/guides/nasbook-webdav-sync/' | relative_url }}) handles reading data. After syncing, check that the second device has the same book, that its contents correspond and that progress opens in the right place. A success message does not mean all book files have moved across.

## Learning path

The [Book Isle tutorials]({{ '/en/guides/nasbook/' | relative_url }}) cover a first import, shelf organisation, reading different formats, NAS connections, Calibre and data sync. Each focuses on a task and includes a way to check the result.

Book Isle centres on ebooks and reading records. For a collection mainly made of comics, also see [ManYue]({{ '/en/apps/manyue/' | relative_url }}) and choose according to your file types and library source.

## Version and sources

On 3 December 2026, Apple’s China lookup listed **1.1.7**. Release notes describe audiobook libraries for Cangshujia Pro members using WebDAV folders, Audiobookshelf or Jellyfin, chapter streaming and resume, and whole-book offline downloads where the server permits them. TXT title and author detection and chapter display are also improved. Availability depends on the installed version, membership and server permissions; no device or server test is claimed.

On 26 November 2026 Apple’s China lookup listed **1.1.6**. Its release notes describe improved cross-device reading and audiobook progress sync; synced NAS books can retrieve their original files, with manual connection and path selection when the source cannot be determined. They also describe fixes for some EPUB SVG illustrations and CSS backgrounds, and responsiveness improvements for startup, import and full-text indexing. Actual behavior depends on the installed version and environment; no device or private-server testing is claimed.

On 21 November 2026, fresh Apple lookups for China, Finland and the US listed **1.1.5**, requiring iOS/iPadOS 15.6; one unparameterized lookup still returned 1.1.4. The 1.1.5 notes describe Reading and Note Review Home Screen widgets, local and public addresses for one NAS library, and merging progress from existing connections. Actual controls, connection conditions and widget behavior depend on the installed version; this is not a physical-device test.

Checked on 14 November 2026: the China App Store listed **1.1.4**, requiring iOS or iPadOS 15.6 or later. This introduction uses the [Book Isle App Store page](https://apps.apple.com/cn/app/id6766198898), [Apple’s lookup API](https://itunes.apple.com/lookup?id=6766198898&country=cn) and relevant feature entry points. You provide the book files and servers; Book Isle does not include an online bookstore.

## Checks for version 1.1.4

The public update covers reader menus and return interactions, smart-shelf groups and filters, note-result counts and export selection, individual failed-import retries and readable-version identification. Check interface state, actual results and completion separately. Requeued does not mean successfully imported, and a managed format is not necessarily directly readable.
