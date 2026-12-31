
# Edumeet 4.x CHANGE LOG
All notable changes to this project will be documented in this file.
 
The format is based on [Keep a Changelog](http://keepachangelog.com/)

Releases are based on our [docker images](https://hub.docker.com/u/edumeet)

We are using a rolling release versioning:
```
<version>-<date of release>-<tag>

4.2-20261216-stable
```
The stable tag  is teseted by the development team and used by default for [edumeet-docker](https://github.com/edumeet/edumeet-docker/) repository installs.
## [Upcoming release]
### general
- Security, edumeet-docker: the bundled Keycloak is 26.8.3 instead of 26.8.2. It fixes CVE-2026-127227, where someone with an account at a connected external identity provider can sign in as any local user, including a realm administrator, knowing only the username, and CVE-2026-114461, an account takeover through passwordless WebAuthn sign-in, plus about 30 further security fixes. The dev realm shipped with edumeet-docker has no identity provider and no passwordless sign-in, so a default setup is not exposed to these two; installations that added an identity provider to the bundled Keycloak are, and should upgrade soon. To upgrade Keycloak alone: set `KEYCLOAK_IMAGE="quay.io/keycloak/keycloak:26.8.3"` in `.env` and run `docker compose up -d keycloak`; the database needs no migration. The `-XX:-UseBASE64Intrinsics` setting against CVE-2026-114938 stays, as Red Hat has not yet named a fixed JDK build (edumeet/edumeet-docker#116)
- Security, edumeet-docker: the tracker image is 4.2-20261218-stable (Node.js 24.24.0 instead of 24.22.3) and the stats dashboard image `STATS_IMAGE` 20261218-0de41f4 (Node.js 22.24.0 instead of 22.23.5, same source as 20261202-0de41f4). The Node.js security releases of 2026-12-09 fix 17 CVEs, the highest rated High. The stats dashboard is optional: installations that set `STATS_IMAGE` in `.env` should change it to the new tag (edumeet/edumeet-docker#115)
- edumeet-docker: the client image's nginx also compresses `application/wasm` files (`gzip_types`). The background effect's TensorFlow Lite runtime `tflite-simd.wasm` goes out as about 1 MB instead of 3 MB, for browsers that ask for compression. Takes effect with a client image built from this file (edumeet/edumeet-docker#114)

### edumeet-room-server
- Meeting time limit for unmanaged rooms (rooms without a room entry in the management server): `defaultRoomSettings.maxMeetingMinutesUnmanaged` ends the meeting that many minutes after the room opened, at most 1440 (24 hours). Not set or `0`: no limit, as before. A tenant defaults value takes precedence over it. When the time is up, everyone in the room and in the lobby is told why and the room closes. A signed-in participant (not a bot) who joins, or signs in during the meeting, lifts the limit for the rest of that meeting. Managed rooms have no limit.
- Attendance lists: in a managed room that keeps them, the room server reports who is there to the management server, at most once a minute and once more at the end of the meeting; bots are not listed. In every other room nothing changes. Upgrade the management server first (edumeet/edumeet-room-server#190)
- Signed-in participants: people who may let others in from the lobby (permission `PROMOTE_PEER`) are told who in the room and in the lobby is signed in. Room owners also get the account name when the tenant shows user details (`hideUserDetails` off), when the room keeps an attendance list, or when the owner is an admin. Nobody else is sent anything. The names are read in the background, so joining does not wait for them (edumeet/edumeet-room-server#191)
- Room settings changed during a meeting: the update for the clients also has the reactions setting. Before, any change, even of the description only, removed the reactions for everyone in the room until they joined again (edumeet/edumeet-room-server#192)

### edumeet-management-server
- Tenant defaults: `maxMeetingMinutesUnmanaged`, the meeting time limit for the tenant's unmanaged rooms (0 to 1440 minutes; `0`: no limit; empty: the room server setting), and `maxMeetingMinutesLock`, with which a super admin keeps tenant admins from changing it. Upgrade the management server before the client: the client's admin page sends these fields.
- Dependencies: parse5 8.1.1 and mysql2 3.25.0. parse5 fixes GHSA-wp8c-jm64-5g84: a crafted `id_token_hint` on the logout page made the HTML sanitizer throw, which ended that request with 500. mysql2 fixes GHSA-f763-mv98-7rv9, SQL injection when the MySQL server runs with `NO_BACKSLASH_ESCAPES` (not the default). mysql2 stays at 3.25: from 3.26 on it does not fetch the server's RSA key over a connection without TLS, which MySQL 8's default sign-in needs (edumeet/edumeet-management-server#109)
- Dependencies: koa 3.3.1. It fixes GHSA-xg89-7mxm-hc49, denial of service through HEAD requests on streamed responses, and GHSA-hmmp-q352-cg4j, where a crafted Host header could poison URLs built from it; the management server never builds a URL from the request's Host. axios 1.23.0 is used only by the tests (edumeet/edumeet-management-server#110)
- Attendance lists: a room can keep a list of who was in each of its meetings, and when. Off by default: a tenant allows it with `attendanceDays` in its defaults (1 to 365 days until a list is deleted, `attendanceDaysLock` for super admins), then a room turns it on with `attendanceEnabled`. A list has the display names and the times and, for people who were signed in, the name and email address of the account. Room owners, admins of the tenant and super admins can read lists; nobody can change or delete one. Adds a database migration. See `docs/attendance-lists.md` in the management server repository, and describe the lists in your privacy notice before you allow them (edumeet/edumeet-management-server#111)

### edumeet-client
- Video background: one switch Off, Blur, Image on the join page, in the lobby, in the media settings and in the camera button's menu, instead of separate blur and image buttons. Image brings back the picture chosen last; pressed while an image is on, it opens the picker. Remove all images no longer turns blur off. Closing the picker no longer turns off the camera and microphone preview behind it. The camera is closed when the background effect fails to start, and a preview stopped while the camera restarts stays off (edumeet/edumeet-client#392)
- Join page, lobby and start page: on computers and tablets the Off, Blur, Image switch sits right of the camera chooser as three icon buttons, so the name field fits on common laptop screens again; phones keep the row with words. The language button moves from its own line at the bottom into the title bar, between the calendar button and Log in (edumeet/edumeet-client#394)
- Background blur: the blur follows the short side of the picture, so it has the same strength at every camera resolution and when a phone is turned. At the default 640x360 it looks nearly as before; from 1280 wide upwards it is much stronger, at 320x180 weaker. The blur and the model's input average the camera's pixels instead of picking single ones (edumeet/edumeet-client#390)
- Background blur and image: the edge of the person no longer flickers, because the mask carries over from frame to frame. Things the model takes for a person apart from the real one, such as a poster or a projector, are blurred: the mask keeps its largest region and any region of at least a quarter of its size, so a person much smaller in the back, or a hand whose arm is outside the picture, can be blurred too (edumeet/edumeet-client#391)
- Background blur and image: a newer model, PP-HumanSegV2-Lite run by LiteRT.js, finds the person on computers. It takes a chair or a cloth next to the head for a part of the person much less often than the old model, and loses less of the person. The first use on a device starts with the old model, downloads the new one (about 5 MB compressed) and changes to it when it is there; later uses start with it. The old model stays in use on phones and tablets, on Linux with a touch screen, for pictures higher than wide, in browsers without WebAssembly SIMD, and where the new model cannot be loaded or takes more than 20 ms per frame. Web servers in front of the client should compress `application/wasm`: without it the first use downloads about 13 MB. See `docs/video-background.md` in the client repository (edumeet/edumeet-client#395)
- Self view on phones and tablets: the back camera is no longer mirrored in the own view (own tile, picture in picture, camera preview), so text in front of it reads the right way round. The front camera and cameras whose name says nothing about facing, such as USB cameras, follow the Mirrored self view setting as before, and computers are unchanged. The preview follows the camera it shows, also one picked in the settings before Apply. Which way a camera faces comes from its name, as for the switch-camera button; where a phone translates its camera names, the back camera stays mirrored. The More actions button has a name, so screen readers announce it (edumeet/edumeet-client#396)
- Join page and lobby: the camera preview comes back after the page was in the background. On Android an app in the background without a call loses the camera after about a minute; the preview then stayed on its last picture, and Join failed with "track ended" and joined without video. Now the preview starts again on the same camera when the page is shown, and Join opens the camera or microphone again when its preview has ended. A camera that ends or cannot be opened while the page is in front, such as an unplugged USB camera, turns the camera off, so Join does not start it; the camera button turns it on again. In a meeting nothing changes for the meeting camera (edumeet/edumeet-client#397)
- Dependencies: vite 8.3.7, which fixes code execution through a Vite dev server reachable over the network (GHSA-p4f5-76q4-ffq7). It concerns only `yarn start`, whose dev server listens on the network; the built client that installations serve does not contain Vite (edumeet/edumeet-client#393)
- Meeting time limit for unmanaged rooms: a warning one minute before the end that stays until it is clicked away, also for someone who joins in the last minute; after the end the join screen says why. Room information shows the limit and the end time, and the QR code of the meeting link when `qrCodeEnabled` is set. A warning closes when a signed-in participant lifts the limit. Admin, tenant defaults: the time limit and its lock.
- Automation: `window.edumeetAutomation` can start and stop the server recording, live stream and transcription (`startBotJob`, `stopBotJob`) and lists them in `state()`, for a signed-in moderator of a room that has a provider. The phone page of a SIP room system uses it for its recording and transcription buttons (edumeet/edumeet-client#401)
- Camera and room background dialogs on phones: the buttons fit again; their text wrapped onto several lines and Close was cut off, in every language. On phones Remove all images is a trash icon and Close an ✕ icon, and the image tiles fit the width; computers keep the text buttons. Add image (was Upload file; the images stay on the device) accepts images only, so phones open the photo gallery, with the file manager one step away. A spinner shows while images are stored, and a file that cannot be added gets a message instead of failing silently. Remove all images asks first and says that the image in use goes too. When the image in use as camera background is removed, one or all, the camera background changes to blur instead of showing the room behind the person; Remove all also resets the room background (edumeet/edumeet-client#402)
- Video quality on dense screens: the layer of a video (320, 640 or the full width) is chosen by the size of its tile in screen pixels, not in CSS pixels: the tile width times the screen's pixel ratio, counted as at most 2. Phones, and laptops with 125 %, 150 % or 200 % scaling, get the next larger layer for the same tile; a phone showing one person over its full width now gets 640 instead of 320. The thresholds stay at 480 and 960, and the server still sends a smaller layer when the receiver's bandwidth is too low (edumeet/edumeet-client#403)
- Native apps: the page hides its microphone and speaker choosers only for an app that announces the feature `audioRoutes` in `appInfo`, that is one that switches the audio devices itself. In any other app the choosers and the arrow of the microphone button stay, as in the browser. A mute by the system (`systemMute`, for example from a headset) ends when the page opens the microphone again, so a later system unmute cannot switch the microphone on without the user (edumeet/edumeet-client#405)
- Top bar, own problems: "Your download is saturated" shows only while a video is meant to arrive. Before, it could stay for minutes after the last incoming video had ended, also for someone alone in the room (edumeet/edumeet-client#405)
- Top bar and connection check: no "Connection problem" while nobody is sending to this client, that is alone in the room or with everyone muted and their cameras off. The receiving connection is silent then, and the client took that for a dead network path and named UDP as probably blocked. A path that is really gone is still reported (edumeet/edumeet-client#406)
- Phones and tablets: "Switch camera" changes between front and back, and the back camera is not mirrored in the self view, also when the device translates the camera names, as iOS does. Before, on an iPhone or iPad not set to English, the button went through every lens and all cameras were mirrored. The client now uses the side that the browser reports for each camera (`facingMode`), and the name only when there is none (edumeet/edumeet-client#407)
- Phones and tablets: when the headset in use is switched off or removed in a meeting, the microphone stays on and the client goes on with the microphone of the device. Before, iPhones and iPads turned the microphone off without a word. A muted microphone is not opened, and nothing is opened while the page is in the background or during a phone call. On computers the microphone turns off, as before (edumeet/edumeet-client#408)
- Phones and tablets (Android, iPhone, iPad): the microphone preview of the join screen closes when the app or the browser goes to the background, and opens again on return. Before, it stayed open also after leaving a meeting, which ends on the join screen, so a Bluetooth headset could stay in call quality for music from other apps until the app was closed. From the start of joining, in the lobby and in a meeting the microphone stays as it was (edumeet/edumeet-client#419, edumeet/edumeet-client#420)
- Picture in picture: a video plays again after its small window was closed. Before, on an iPhone, closing the small window with its X left the picture in the meeting frozen, while the meeting itself went on (edumeet/edumeet-client#420)
- Video background: the choice Off, Blur or Image stays after a reload and in the next meeting. The picture comes back too; when it is no longer stored, the camera gets blur. The plain camera is not shown before the background is ready. The camera and room background dialogs say that the images stay on the device, and to remove them when other people use it too. When the background cannot be started, the message says what to do instead of "Could not create ML Backend"; the camera then stays off, as before (edumeet/edumeet-client#409)
- Browser Back in a meeting or in the lobby asks before leaving, like the Leave button, and then goes to the join page. Before, in a room opened from the start page, Back showed the start page while the meeting went on in the background, with the microphone and camera still sending. Back on the join page closes the camera and microphone of the preview. After leaving, the join page keeps its full address, so a link with a meeting token can be used to join again (edumeet/edumeet-client#410)
- Start page: the room name, random or typed, stays after Back and after a reload. Before, each of them made a new random name, so someone who had copied the link and then went back joined another room than the people they had invited. A new tab and clearing the field still give a new random name. In the Android and iOS apps the start page shows the room opened last on that server, also one opened by a meeting link, until the app is closed (edumeet/edumeet-client#411, edumeet/edumeet-client#412)
- OSV: parse5 7.3.0 (GHSA-wp8c-jm64-5g84) is listed in `osv-scanner.toml`. It comes only with jsdom, which neither the browser bundle nor the tests load, and fabric's jsdom cannot take the fixed parse5 8.1.1 (edumeet/edumeet-client#404)
- Attendance lists: on entering a meeting that keeps a list, a message says so, who can read it and when it is deleted. During the meeting an icon in the top bar and the room information say so too. An older client shows none of this, so upgrade the client before a tenant allows lists. Admin: the setting in the tenant defaults, the switch in the room settings, and the lists of a room with a CSV download in the language of the page. The privacy notice template has a paragraph for it. Upgrade the management server before the client (edumeet/edumeet-client#413)
- Touch screens: a quick tap on an icon that only explains itself, such as encryption, moderator or connection problem, shows its text. Before, a tap shorter than about 100 ms showed nothing in Chrome (edumeet/edumeet-client#413)
- Participant list and lobby: an ID card icon next to the name shows who is signed in, for people who may let others in from the lobby. For room owners who may see it, its text gives the account name. No icon: a guest. It follows signing in and out during the call. Needs the room server of the same release; with an older one no icon is shown (edumeet/edumeet-client#414)
- Room settings, in a meeting and on the admin page: explanations are behind an info icon that opens on hover, on a tap and with the keyboard. Before, they were tooltips on the checkboxes, which touch screens did not show. Attendance lists and, on the admin page, end-to-end encryption are in their own section, From the next meeting, because a change takes effect only when the room opens the next time; all other settings apply at once (edumeet/edumeet-client#415)
- Room settings in a meeting: end-to-end encryption can be set there too, in the section From the next meeting. When a setting of that section has been changed, people who may close the meeting also get the button Save and close meeting for all: it saves and closes the meeting, and everyone can join again with the new settings (edumeet/edumeet-client#416)
- End-to-end encryption, admin page: a room without its own setting keeps following the tenant default, and a tenant default that is not set stays that way. Before, the admin page showed such a room as off and saved off with any other change, new rooms were saved as off, and saving the tenant defaults turned an unset one into off. With a tenant default of on, those rooms were not encrypted. Rooms saved that way stay off, so check them once in the room list, which now shows the tenant default for rooms without their own setting (edumeet/edumeet-client#416)
- Attendance lists: a list can be downloaded as an Excel file too, next to the CSV. The Excel file opens in columns in every region, keeps names such as 007 or 3-4 as they were typed, and has real dates and times. The CSV has semicolons also when the time zone of the browser is in continental Europe; before, the separator followed only the language of the page, so with eduMEET in English Excel put a whole row into one cell on such a computer. In the list on the page, the total time of a person has units, such as 1 hr 25 min. New dependency: fflate 0.8.4, which has no dependencies of its own (edumeet/edumeet-client#417, edumeet/edumeet-client#418)
- Start page and join screen: the imprint link is in the line of the privacy policy, with a dot between the two when both are set, no longer on the left of the Join button. On phones a long room name made the button touch the link and broke the button text into two lines, most in German, Hungarian and Turkish. Now the button has the row for itself and stays on one line; on narrow phones a long room name is cut a little earlier (edumeet/edumeet-client#421, edumeet/edumeet-client#422)

### edumeet-room-server, edumeet-media-node, edumeet-management-server, edumeet-client, edumeet-common
- Security, dependencies: ws 8.23.4 instead of 8.23.1. It fixes GHSA-rx28-c24h-x234, where anyone who can reach the server, without signing in, can make it keep far more memory than the message limit allows, and GHSA-w7p6-25gg-jppr, a crash that needs WebSocket compression, which the servers do not use. Upgrade the room server, the management server and the media nodes. js-yaml, minimatch, tar and ua-parser-js are updated too: lint, tests and the installation use the first three, and the client recognises the browser with the last one (edumeet/edumeet-room-server#193, edumeet/edumeet-media-node#81, edumeet/edumeet-management-server#113, edumeet/edumeet-client#423)
- Dependencies: semver 7.8.6, 6.3.2 and 5.7.3, which fix a slow parse of long crafted version ranges (GHSA-rfgr-cjwv-66j6), so the OSV scans pass again. No range from outside reaches semver: at runtime only jsonwebtoken uses it, with a fixed range of its own, and it is not part of the browser build (edumeet/edumeet-room-server#185, edumeet/edumeet-media-node#78, edumeet/edumeet-management-server#107, edumeet/edumeet-client#389, edumeet/edumeet-common#24)
- Dependencies: the December `ws` resolution is removed in the room server, media node, common and client. engine.io-client 6.6.9 asks for ws ^8.23 itself, so no ws 8.21 is left; nothing changes at runtime (edumeet/edumeet-room-server#188, edumeet/edumeet-media-node#79, edumeet/edumeet-common#25, edumeet/edumeet-client#404)

## [4.2-20261216-stable] - 2026-12-16
This is the current stable release.
### general
- **edumeet-docker, how to upgrade**: follow the [upgrade steps](https://github.com/edumeet/edumeet-docker/blob/main/docs/operations.md#upgrading-to-a-new-release). The database has no migration in this release, and `docker compose up -d` also gives the proxy and the client image nginx 1.31.11. Media nodes run apart from edumeet-docker are upgraded first, see the next line
- **Order of upgrade: media nodes first, then the room server.** The room server of this release sends its secret to the media nodes only in the handshake body. A media node of 4.2-20261205-stable or older reads it only from the address and refuses the room server, so rooms get no media. Media nodes of 4.2-20261209-stable or newer accept both. With edumeet-docker the media node comes with the release; upgrade media nodes you run elsewhere, also those of other operators, before the room server (see edumeet-room-server below)
- Security, edumeet-docker: the proxy and the client image use nginx 1.31.11 instead of 1.31.9. It fixes six nginx CVEs, and one of them reaches the proxy: CVE-2026-141128, where anyone on the internet could crash nginx worker processes over TLS 1.3, which drops the connections those workers held until the clients reconnect. The other five need nginx features that the edumeet configs do not use. The proxy can be updated before the release: set `NGINX_IMAGE` in `.env` to `nginx:1.31.11-alpine`, then `docker compose pull proxy && docker compose up -d --no-deps proxy` (edumeet/edumeet-docker#113)

### edumeet-room-server
- Security, end-to-end encryption: the room server reads the public header of every MLS commit and GroupInfo and takes only a commit of the room's group at the epoch it names, with the GroupInfo of the epoch it creates. Before, any participant admitted to a room with end-to-end encryption, guests included, could replace the stored GroupInfo with something no client can use, which made every other participant leave the meeting and kept newcomers out. A commit that the members cannot apply is undone, with every commit built on it, once most of the members that were there for it report it. A founder whose time ran out no longer keeps the founder role. No keys or media were exposed. Rooms without end-to-end encryption are not affected ([GHSA-553v-8pfc-vjm9](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-553v-8pfc-vjm9))
- **Changes behaviour**: the room server sends the media node secret in the handshake body (`auth`), no longer in the query of the address, where a proxy in front of a media node logged it. A media node that refuses the connection is logged with the likely cause: a wrong secret, or a media node of 4.2-20261205-stable or older (edumeet/edumeet-room-server#178)
- Security: the media kind of a stream must match its source: microphone and screen sound are audio; camera, screen and extra video are video. Before, any share permission let a participant with a modified client send audio under a video label, which taking `SHARE_AUDIO` away did not stop. Taking a share permission away now closes every stream it covers, also the sound of an extra video and a stream started at that very moment. The server cannot close a peer-to-peer stream; the official client ends it when the server closes its stream through the media node, so only a modified client keeps one (edumeet/edumeet-room-server#181)
- **Changes behaviour**: a participant's picture is either none (`''`, what the client sends) or a path on the eduMEET server. Any other value is refused, so a participant can no longer make every viewer's browser call another host. Name, picture, raised hand and reaction share a limit of 30 changes a minute per participant, also in the lobby, and the notice that a participant records locally has a limit of 30 of its own. Past it a change is refused but not written to the suspicious-clients report. The client stays far below both (edumeet/edumeet-room-server#183)
- **Changes behaviour**, suspicious clients: a connection the room server cuts because the client does not read what it is sent no longer counts, neither as a short connection nor as a limit hit. What waits for a client is mostly what others in the room send, so a flood by one participant could get the addresses of the others written to the file and banned. A client that never reads is still cut, but no longer written (edumeet/edumeet-room-server#182)
- Bots: a bot without the tenant's bot key is placed in a breakout room only where participants may go on their own, that is when the room's default role has `CHANGE_ROOM` and breakout rooms are switched on; otherwise it is refused with `botsNotAllowed`. A tenant's recorders, streamers and transcribers, which have the key, are placed as before (edumeet/edumeet-room-server#180)
- Moderators: clearing the chat or the files also empties the chat and files of every breakout room. Before, only the main room's history was emptied, so the cleared messages and file links came back for the next participant who joined or was moved into a breakout room (edumeet/edumeet-room-server#184)

### edumeet-media-node
- **Changes behaviour**: limits on client monitoring samples. A samples channel may send 64 KiB/s with bursts of 1 MiB and name at most 4 clients; samples beyond that are dropped, counted, and the first drop per channel is logged. Before, nothing bounded what a client sent there. Normal clients send a few KB/s and are not affected
- Sample uploads stream the file from disk instead of reading it into memory whole (with `compress=gzip`, a compressed copy `<file>.gz-upload` is written next to it and removed afterwards). At most 2 client files upload at the same time, the node retries a failed upload itself (network errors, 429 and 5xx), and an S3 request fails after 30 s without progress. Before, a large sample file, or several at once, could make the media node run out of memory. The size of the files and of the staging area is still not limited: give `--samplesStorePath` a volume with a size limit of its own, see `docs/sample-storage.md` in the edumeet-media-node repository. S3 uploads are now sent with `aws-chunked` encoding and a checksum trailer, tested with versitygw and SeaweedFS; check other S3-compatible stores after the upgrade (edumeet/edumeet-media-node#75)
- Security: mediasoup 3.34.1 instead of 3.32.2. mediasoup 3.33 fixes crashes of the mediasoup worker that a remote peer can trigger, among them a malformed DTLS alert with SCTP on (the media node uses SCTP for data channels), a COOKIE-ECHO while an SCTP association shuts down, a stream reset twice in one SCTP request, and RTP with SSRC 0. 3.34 fixes temporal layer switching for VP8 and H264 and details of bandwidth estimation. Media nodes on mediasoup 3.32.2 and 3.34.1 pass media to each other in both directions, so media nodes can be upgraded one at a time (edumeet/edumeet-media-node#77)
- Sample uploads over HTTP: when a collector refuses a file (for example with 401 or 413) before it has read all of it and then closes the connection, the refusal counts as its answer. A 4xx is no longer sent again, and the log shows the status instead of `ECONNRESET`. An early 2xx followed by a broken connection still counts as a failure and is tried again. If the collector resets the connection before any of its answer has arrived, the upload is still retried as a network failure; `docs/sample-storage.md` in the edumeet-media-node repository says how a collector should refuse (edumeet/edumeet-media-node#76)

### edumeet-management-server
- **Move to PostgreSQL**: a management server on MySQL or MariaDB logs at startup that their support is deprecated and ends in a release in 2027. `yarn db:mysql-to-postgres` copies its database to a new PostgreSQL database and leaves the old one unchanged. Move while your release still supports MySQL and MariaDB: the copy needs the same management server version on both sides. After the move, the e-mail addresses of accounts are compared with case. See [docs/mysql-to-postgresql.md](https://github.com/edumeet/edumeet-management-server/blob/main/docs/mysql-to-postgresql.md) (edumeet/edumeet-management-server#100)
- Security, invitations: removing a meeting or an attendee puts the cancellations on the mailbox's send queue, which builds only a few messages at a time, and the removal no longer waits for them. Before, removing large meetings built every cancellation at once and could exhaust the server's memory (edumeet/edumeet-management-server#103)
- **Changes behaviour**: a meeting title has at most 255 characters (the column, so longer titles already failed) and a description at most 10000. Longer ones are refused when saved; the client form stops at these lengths (edumeet/edumeet-management-server#103)
- Security, invitations: the reply poller reads an unread mail only once while it stays unread, and at most 100 a cycle, newest first. Before, every unread mail that was not a calendar reply was downloaded and parsed again on every cycle, so anyone who could mail the invitation mailbox could keep the server busy. Nothing changes in the mailbox: such mail stays unread, and retention works as before. A reply that no meeting here owns is still consumed after 7 days, counted from when the mail server received it instead of the date its sender wrote (edumeet/edumeet-management-server#103)
- Security, invitations: the sender and the recipient of invitation mail go to the mail library as name and address apart, so a user, tenant or attendee name can no longer add recipients or replace the sender. Headers stay as they were for real names (edumeet/edumeet-management-server#103)
- Security, users: a member of a tenant can no longer search or sort users by `ssoId`, which members cannot see; any condition on it, also inside `$or`/`$and`, and sorting by it answer 400. Before, a range condition let a member spell out another user's `ssoId` a character at a time, and where the identity provider's subject is an e-mail address, find that user's name and address in a tenant that hides user details. Tenant admins and owners, super admins and the room servers are not affected; the client never queries by `ssoId` (edumeet/edumeet-management-server#104)
- **Changes behaviour**, defaults: a tenant's defaults stay with their tenant. A patch with another `tenantId` answers 400, also for super admins, who could move the defaults to another tenant before; create defaults for the other tenant instead. A patch with `id` or `defaultRole` answers 400 instead of 500 with the SQL statement, and a tenant admin's patch that holds only fields they may not change returns the entry unchanged instead of 500. On MySQL and MariaDB a tenant admin can no longer change `managerManagedRoomNumberLimit` once it is set, as was already the case on PostgreSQL (edumeet/edumeet-management-server#104)
- Invitations: the room name in the invitation link is encoded. A link to a room with spaces, for example `ndai - audyty`, stopped at the first space in mail and calendar programs, so people who clicked it joined another room, and a meetings-only room lost its meeting token. Invitations already sent keep their link; saving the meeting sends an update with the whole link (edumeet/edumeet-management-server#105)
- Rooms: a room name is stored without spaces at its start and its end, and a name that is empty after that (empty, or only spaces) is refused with 400. Before, a name pasted with a space at the end made a room that the start page could not open, because the start page drops such spaces. Rooms that exist keep their names (edumeet/edumeet-management-server#106)

### edumeet-client
- Security, end-to-end encryption: a participant who leaves the room, or whom a moderator removes, also leaves the room's encryption group. Before, a participant with a modified client could keep the meeting's keys after leaving, until the group changed again for another reason. The client applies only commits, tries a refused removal again, compares the group with the participant list at every change and after a reconnect, and shows a warning when a participant who left is still in the group a minute later. Rooms without end-to-end encryption are not affected. The client and the room server each work with the other's older version, so the order of upgrade does not matter, but undoing a commit the members cannot apply needs both the client and the room server of this release ([GHSA-qm4c-33vf-j6jg](https://github.com/edumeet/edumeet-client/security/advisories/GHSA-qm4c-33vf-j6jg), [GHSA-553v-8pfc-vjm9](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-553v-8pfc-vjm9))
- Room systems: `/sip-login` does nothing inside another site's frame. Opened from anywhere but the SIP gateway's remote control, it asks for Continue after the login before it hands the sign-in to the room system, and `/sip-login?signout` asks for a click on Log out; from the remote control both stay one tap. The SIP gateway gets the person's sign-in (their management server token), so `sipGatewayUrl` must point to a gateway the operator runs and trusts (edumeet/edumeet-client#361)
- Phones and tablets: a Switch camera button in the bottom bar, right after the camera button, when the device has two or more cameras. Front and back alternate, and the choice is saved like a choice in the camera menu. On phones, Help moves from the corner button into the More menu, so the buttons fit on narrow screens; computers and tablets keep the corner button (edumeet/edumeet-client#362, edumeet/edumeet-client#367)
- Native apps: an interface for apps that show the page in a web view (`window.edumeetNative`). The page reports the call state, follows the app's mute, camera and leave buttons, mutes during a phone call, and shows a popup view of the active speaker. In a normal browser it does nothing. See [docs/native-app.md](https://github.com/edumeet/edumeet-client/blob/main/docs/native-app.md) (edumeet/edumeet-client#362)
- Native apps: leaving a meeting while the app shows it in its popup window, for example with the popup's hang up button, no longer crashes the page into the error page (edumeet/edumeet-client#370)
- Native apps: a phone call during a meeting closes the microphone, also a muted one, so that the phone call can use it. After the call the microphone stays off, so that the meeting does not hear the room unannounced; if it was on before the call, a note says so and has a button to turn it on (edumeet/edumeet-client#381)
- Participants on a slow device (an older phone, a busy laptop) no longer get "No media server is available" when they join, while the media nodes are fine. The room server repeats its first media request when no answer comes within 3 seconds, and every repeat made the page start its media setup again, so on a slow device the answer always came too late. All repeats now wait for the same setup (edumeet/edumeet-client#371)
- Phones and tablets: the start page and the join screen no longer put the cursor in the room name and in your name when they open. On phones and tablets that opened the on-screen keyboard, which pushed the camera preview and the top of the join screen out of view; the keyboard now opens when you tap a field. Computers keep the cursor in the field (edumeet/edumeet-client#376)
- The start page has the language button under the Join button, as the join screen and the lobby have. Choosing a language changes the text in place, as on the join screen, and keeps the room name that was typed (edumeet/edumeet-client#377, edumeet/edumeet-client#378)
- Automation: the room name field on the start page is the control `room-name`. Apps that set the page language when the page shows a control now also set it on the start page, which had no control before (edumeet/edumeet-client#379)
- Participants without video: the tile that groups them, headed "N other participants", shows every one of them by name, side by side, each with a level meter or a muted microphone, and rings the one speaking; a list too long for the tile scrolls to keep the speaker in view. Before, it showed the first three names, cut to 10 characters. With "Hide participants with no video" on, "Name is speaking…" appears at the top left under the top bar while someone without a tile speaks, but not while a video is fullscreen; recordings and streams never show it (edumeet/edumeet-client#373)
- Security: Join in "Upcoming meetings" keeps the room name one part of the address. A room named for example `/other.example` sent the invited person who clicked Join to another site. A room name with characters such as `@ : + &` now shows percent-encoded in the address; joining and the room settings find the room as before (edumeet/edumeet-client#374)
- Management, defaults: the tenant of existing defaults can no longer be changed in the edit dialog, as the management server refuses it (see edumeet-management-server above); adding defaults still offers every tenant (edumeet/edumeet-client#375)
- Start page: the copy button, the QR code and Join give the room address with the room name encoded, so a link to a room with spaces no longer stops at the first space in mail, chat and calendars, which sent part of the invited people to another room. Spaces at the start and the end of a typed room name are dropped. Room names do not change (edumeet/edumeet-client#382)
- Meetings: in the meeting form, a new start date or time moves the end with it and keeps the length of the meeting: 1 hour for a new meeting, the saved length when you edit one, the new length after you set the end yourself. Before, a new start hour left the end where it was unless the start passed it (edumeet/edumeet-client#383)
- Start page: the copied link and the QR code keep a non-default port, for example `:8443` on a test installation (edumeet/edumeet-client#384)
- Join dialog and lobby: the Join button names the room, for example `JOIN: project-review`, and the box in the lobby has the room name as its first line, so people see when they are about to join, or wait in, another room than they meant. The name is the one the client joins, in lower case; a long name is cut with "…" and shown whole in a tooltip. **Automation**: the text and the accessible name of the Join button change from "Join" to "Join: <room>". Scripts that find the button by its text have to use `data-edumeet-control="join"`, which does not change. Polish: the error text for a failed name change is readable again (edumeet/edumeet-client#385)
- In a call: whoever joins a room as its first participant gets a banner under the top bar with the room name and "Nobody else is here yet", so someone who joined the wrong room, for example `team-daily` instead of `project-review`, sees it. The banner goes away when another participant arrives (bots and recorders do not count) or when it is closed, and does not come back during that visit. A room information icon in the top bar shows the room name on hover; a click or a tap opens a popup with the room name, the room address and "Copy meeting link", which copies the link that Invite shares, with the meeting token for a meetings-only room. Below 600 px the icon and the E2EE shield are in the ⋮ menu, so the top bar keeps room for Leave. The bots popup and the room information popup look the same (edumeet/edumeet-client#386)
- A tab that was open before a deploy no longer breaks at its next step, for example at Join, because a part of the page it needs is gone: the page reloads once, without the "Reload site?" question, and comes back with the new version. It does not reload during a call or in the lobby, where a reload would end the call or lose the place in the lobby; there the error shows as before. A tab reloads this way at most once in 10 seconds (edumeet/edumeet-client#387)
- Screen sharing on phones and tablets where the browser can share the screen. Mobile browsers cannot, so they still show no screen share button; an app that shows the page in a web view and provides `getDisplayMedia` gets the normal button, which also stops the sharing (see [docs/native-app.md](https://github.com/edumeet/edumeet-client/blob/main/docs/native-app.md)). Computers are unchanged (edumeet/edumeet-client#367)
- Phones: when the bottom bar buttons do not fit the screen, for example 7 buttons with screen sharing in an app on a phone 360 px wide, the gaps between them get smaller. The page no longer gets wider than the screen, and no button is cut off (edumeet/edumeet-client#380)
- Phones and tablets: with background blur or a virtual background, turning the device no longer squeezes or stretches the picture until the camera is turned off and on; the effect follows the camera's new size. A virtual background image that finishes loading after the effect started is no longer stretched either (edumeet/edumeet-client#388)
- Phones and tablets: while you share your screen, your own screen share tile shows "You are sharing your screen" instead of the video. Phones and tablets share the whole screen, so with the meeting on screen the video showed itself again and again, also for everyone watching. The video stays in the tile, hidden, so tools that look for the shared screen still find it. Computers keep the video (edumeet/edumeet-client#369)
- Tablets no longer get the features that only computers have: local recording (it records a browser tab) and the new window button of a video. Safari on an iPad, which sends the user agent of a Mac, now counts as a tablet too, told apart from a Mac by its touch screen. Chromebooks stay computers (edumeet/edumeet-client#367, edumeet/edumeet-client#368)
- For developers: `isMobileSelector` is replaced by `makeDeviceTypeSelector({ phone, tablet, computer })`, in which every check names all three device types. Custom code that used `isMobileSelector` has to change. See [docs/devices.md](https://github.com/edumeet/edumeet-client/blob/main/docs/devices.md) (edumeet/edumeet-client#368)
- Security: a participant's picture is shown in the participant list only when it is on the eduMEET server itself, and loaded without a referrer. A participant with a modified client could set a picture on another host, and every viewer who opened the participant list called that host, which showed it their IP address, browser and the time. The client never sets a picture itself, so nothing changes for users (edumeet/edumeet-client#366)
- The meeting form stops at 255 characters for the title and 10000 for the description, the limits the management server accepts, instead of showing the server's error when the meeting is saved (edumeet/edumeet-client#365)
- mediasoup-client update 3.27.1, for mediasoup 3.34.1 in the media node and room server. It also sends the dependency descriptor for VP9, which servers before mediasoup 3.33 ignore, so VP9 works there as before; VP8, the default video codec, does not use it. The Opus frame size goes out as a media-level `a=ptime`, so older Firefox versions (ESR 153) now apply the frame size of the advanced audio settings and the 60 ms of the HiFi preset, which they ignored before; nothing changes at the default 20 ms (edumeet/edumeet-client#364, edumeet/edumeet-client#372)
- Dependencies: node-gyp 13.2.0 with tar 8, which closes the open tar advisories; neither is part of the browser build (edumeet/edumeet-client#363)

### edumeet-room-server, edumeet-media-node, edumeet-management-server, edumeet-common
- Dependencies: tar 8 instead of tar 7, through mediasoup 3.34.1 (media node, and types only in the room server) and node-gyp 13.2.0 (all four), so the tar advisories that `osv-scanner.toml` listed until tar 8 could be used are gone from it. tar is used only at install time; nothing changes at runtime. edumeet-common takes effect in the servers with its next tag (edumeet/edumeet-media-node#77, edumeet/edumeet-room-server#179, edumeet/edumeet-management-server#102, edumeet/edumeet-common#23)

## [4.2-20261209-stable] - 2026-12-09
### general
- **edumeet-docker, how to upgrade**: follow the [upgrade steps](https://github.com/edumeet/edumeet-docker/blob/main/docs/operations.md#upgrading-to-a-new-release), and after `docker compose up -d` make the proxy's container new instead of only restarting it: `docker compose up -d --force-recreate proxy`. Its template has changed, and the new container no longer has the old log lines with tokens in them (see the access logs below). There is no database migration in this release
- **Order of upgrade**: upgrade the room server before the client, or both together. A client of this release is refused by an older room server, because it no longer puts the reconnect key in the address (see edumeet-room-server, edumeet-client below). With edumeet-docker both come with the release; an installation that deploys the client apart from the room server updates the room server first. Media nodes can be upgraded before or after the room server, as before
- **edumeet-docker, action needed if your Keycloak has a realm made from the example file**: `configs/kc/dev.json` contained the realm's own keys, and Keycloak takes them over at import, so every realm made from the file, up to and including 4.2-20261205-stable, has keys that are public in the repository. This includes realms imported automatically up to 4.1 and realms cleaned up with the steps for GHSA-xxp5-2mv5-fgj7. Your realm has them if `https://<main-domain>/kc/realms/<realm>/protocol/openid-connect/certs` lists the key ID `p0-BdvXTALzHqvAULuKDkHvaFHGe2-AQbbWNiRKWFcY` (the realm is `dev` unless you renamed it). Give it new keys in the admin console and delete the old key providers, see [a realm made from the example file](https://github.com/edumeet/edumeet-docker/blob/main/docs/authentication.md#a-realm-made-from-the-example-file-up-to-42-20261205-stable). Signed-in users may have to sign in again; the client secret and the tenants' settings stay. Restoring Keycloak data saved before these steps brings the old keys back, and a copy or export of the realm kept for a later import needs its `org.keycloak.keys.KeyProvider` block removed. Upgrading does not change a realm that is already in Keycloak ([GHSA-8qrc-wp8c-xvmq](https://github.com/edumeet/edumeet-docker/security/advisories/GHSA-8qrc-wp8c-xvmq))
- Security (high), edumeet-docker: with the private keys from the example realm, anyone could sign tokens that a realm made from it accepts as its own, for any user, role or claim: Keycloak answered `userinfo` with a user's name and e-mail address for such a token, and other applications that trust the realm's signature accept it. The management server does not accept tokens on their signature alone. `configs/kc/dev.json` no longer has key providers, so Keycloak generates the keys at import. The old keys stay in the history of the repository and must be treated as public for good ([GHSA-8qrc-wp8c-xvmq](https://github.com/edumeet/edumeet-docker/security/advisories/GHSA-8qrc-wp8c-xvmq))
- **edumeet-docker, action needed on every installation with the bundled Keycloak**: Keycloak's `master` realm, the realm of its administrators, comes without brute force detection, and the proxy serves its sign-in at `/kc` to everyone, so anyone can try passwords for an administrator account as fast as Keycloak answers. Turn the limit on once, with one `kcadm.sh` command or in the admin console, see [wrong passwords at Keycloak's administrator sign-in](https://github.com/edumeet/edumeet-docker/blob/main/docs/authentication.md#wrong-passwords-at-keycloaks-administrator-sign-in). Afterwards a burst of wrong passwords locks the account for a minute or longer, at most 15 minutes; while someone keeps trying an administrator's name, that administrator cannot sign in either. A realm you created yourself needs the same step (edumeet/edumeet-docker#111)
- **Changes behaviour**, edumeet-docker: the access logs of the proxy and of the client container have the path of each request without what follows `?`, and the `Referer` cut in the same way. Sign-in and meeting tokens travelled there: join links, the room server's socket.io address, the `Referer` of each file a page loads. Tools that read the query from these logs find none. The proxy's error log still has the full address of a request that failed on its way to a service. The client container's part takes effect with this release's client image; an image built from the Dockerfile of the edumeet-client repository logs as before, see [status and logs](https://github.com/edumeet/edumeet-docker/blob/main/docs/operations.md#status-and-logs) (edumeet/edumeet-docker#110)
- **Changes behaviour**, edumeet-docker: port 80 redirects to `MAIN_DOMAIN`, with the address as it was sent. Before, it took the host name from the request and put a `/` behind the whole address, also behind a query (`/room?x=1` went to `/room?x=1/`). An installation that added host names to the proxy template (in the `map` of its `stream` block) has to adapt the redirect line as well: until then its other host names are redirected to `MAIN_DOMAIN` (edumeet/edumeet-docker#110)
- edumeet-docker: a local build (`docker compose build`) sends only `Dockerfiles/` and `docker-entrypoint.sh` to the Docker daemon as build context, no longer `.env`, `certs/` and the generated configs. The media node's command in `docker-compose.yml` no longer starts with `DEBUG=*`, which was handed to the media node as an argument it ignored and never set the variable; `MN_DEBUG` and `LOG_LEVEL` in `.env` set the debug output, as before (edumeet/edumeet-docker#112)
- edumeet-docker: `configs/app/config.example.js` has `sipGatewayUrl` for the room system sign-in (see edumeet-client below), commented out
- **Deprecation**: support for MySQL and MariaDB in the management server is deprecated. We plan to drop it in the releases from the beginning of 2027; PostgreSQL will then be the only supported database. 4.2-20261205-stable still supports MySQL and MariaDB. If your installation uses one of them, plan a move to PostgreSQL, and tell us on Discord or in an issue on GitHub if that is a problem

### edumeet-room-server, edumeet-client
- **Changes behaviour**: the client sends the sign-in token, the meeting token and the reconnect key in the handshake body of the room server connection (`socket.handshake.auth`, where the bot token already travels), no longer in the query of its address, where a proxy in front of the room server logged them. The room server reads each from the body first and from the query when the body has none, so clients from before this release keep working; the query will stop being read in a later release. Only text counts: a repeated `token` or `reconnectKey` in the query is no longer passed on as a list. When socket.io reconnects on its own, the client now presents the token of that moment instead of the one from the first connection. The room server's debug log no longer prints the reconnect key. Upgrade the room server first, see the order of upgrade above (edumeet/edumeet-room-server#175, #176, edumeet/edumeet-client#355)
- Bots: a bot page tells the room server who it hears speak each time the loudest participant changes, or that nobody speaks. While the bot runs a transcription, the room server sends these changes, with the participant's display name and the server's time, to the bot's provider at most once a second (`POST /v1/bots/<botId>/speakers`, see [BOT-PROVIDER-API.md](BOT-PROVIDER-API.md)), so the provider can put names on the transcript with any speech recognition. A provider that answers 404 gets no more for that bot. Upgrade the room server before the client: an older room server does not know the report and logs an error each time the speaker changes

### edumeet-room-server
- Rooms: roles given to a group in a managed room now reach the members of the group. The room server never read which groups a user is in, so members joined with the default role and waited in the lobby of a locked room. While a room has group roles, the room server reads the groups of a signed-in participant from the management server at join, and in the background when someone signs in as another user. A renewed sign-in token of the same user no longer resets the rights: the client sends one at every renewal and when the in-meeting menu opens, and each time the rights a moderator had given in the meeting were dropped (edumeet/edumeet-room-server#177)

### edumeet-management-server
- API reference: the sign-in and sign-out pages under `/auth` are described as well (edumeet/edumeet-management-server#92)

### edumeet-room-server, edumeet-media-node, edumeet-management-server, edumeet-client, edumeet-common
- Dependencies: advisories published since the last release that only tar 8 or glob 14 fix (GHSA-9239-v992-p74f, GHSA-343g-5v7x-x325, GHSA-5qxq-cgm8-6j7r, GHSA-c6wh-w8c3-cv3g) are listed with their reason in `osv-scanner.toml`; these packages are used only at install time and by development tools (edumeet/edumeet-room-server#174, edumeet/edumeet-media-node#72, edumeet/edumeet-management-server#101, edumeet/edumeet-client#354, edumeet/edumeet-common#22)

### edumeet-media-node
- The media node reads the room server's secret from the handshake body (`socket.handshake.auth.secret`) first, and from the query of the address (`?secret=`) when the body has none. A proxy in front of a media node that logs full addresses, for TLS for example, has the secret in its access log today. The room server of this release still sends it in the query; a later release sends it in the body and then needs media nodes of this release or newer. Upgrade your media nodes with this release, also those you run apart from edumeet-docker. A release after that stops reading the query (edumeet/edumeet-media-node#73)

### edumeet-client
- Room systems: a person can sign in on their phone for a SIP room system in a call. With `sipGatewayUrl` (the address of the SIP gateway) in the client config, the page `/sip-login?gw=<id>` shows which room system and room, runs the normal sign-in and hands it to the room system, which has their rights in the meeting until the call ends. A person who is already signed in on the phone confirms with Continue. Log out on the phone also logs the phone out of eduMEET and of the identity provider (`/sip-login?signout`). It needs `loginEnabled` and `managementUrl`, and the client pages must not send `Referrer-Policy: no-referrer` or `same-origin`. Without `sipGatewayUrl` nothing changes (edumeet/edumeet-client#356, #357, #358, #360)
- Automation: `window.edumeetAutomation` lets a script that drives the page sign in with a token, sign out on that page only, and use the moderator actions without their dialogs: admit one person or everyone from the lobby, lock, unlock, close the meeting for all, mute all, stop all video, stop all screen sharing (see `docs/browser-automation.md`, edumeet/edumeet-client#356)
- File sharing: a file can be downloaded again. The browser kept the pieces of every shared and downloaded file after the meeting, so a second download of the same file (after a reload or a reconnect, or when it was shared again in a later meeting) found them and stayed at 0 % without Save. Each tab now keeps its pieces in a folder of its own in the browser's private storage, and deletes them when the file is removed from the list, when a moderator clears all files and when the participant leaves. What closed or crashed tabs left, and the pieces that earlier versions kept, are removed when a page joins a room. Two tabs of one browser no longer share pieces: removing a file in one tab no longer stops the others in the meeting from downloading it from the other tab (edumeet/edumeet-client#353)
- Microphone chooser: on Android a hint says that choosing the microphone also chooses the speaker, and on iPhone and iPad that the speaker is changed in Control Center. (edumeet/edumeet-client#359)

## [4.2-20261205-stable] - 2026-12-05
### general
- **edumeet-docker, how to upgrade**: follow the [upgrade steps](https://github.com/edumeet/edumeet-docker/blob/main/docs/operations.md#upgrading-to-a-new-release) as for the last release, and restart the proxy after `docker compose up -d` (`docker compose restart proxy`): its template has changed. There is no database migration in this release
- **edumeet-docker, action needed if you ran 4.1 or older with the bundled Keycloak**: up to 4.1 the stack imported the example realm `configs/kc/dev.json` into Keycloak, with a user `edumeet` whose password is `edumeet`, a client secret that is public in the repository, any address allowed as redirect URI, and no brute force detection. Upgrading does not remove a realm that is already in Keycloak. Your Keycloak has such a realm if it has a client `edumeet-dev-client`: follow the steps in [the old example realm](https://github.com/edumeet/edumeet-docker/blob/main/docs/authentication.md#an-installation-that-has-the-old-example-realm) (new secret, exact addresses, brute force detection on, delete the user `edumeet`, look for a user `edumeet@edumeet.edumeet` in `/mgmt-admin`). Restoring Keycloak data saved before these steps brings the realm back ([GHSA-xxp5-2mv5-fgj7](https://github.com/edumeet/edumeet-docker/security/advisories/GHSA-xxp5-2mv5-fgj7))
- Security (medium), edumeet-docker: the example Keycloak realm, imported automatically up to 4.1, let anyone sign in as its user `edumeet` and let a sign-in code be sent to any host. `configs/kc/dev.json` no longer has a user or a client secret (Keycloak makes one on import), allows only the management server's callback, its close page after sign-out and its origin, has direct access grants off and brute force detection on; `utils/run-me-first.sh` sets the installation's domain everywhere in it. A sign-out with these exact addresses needs edumeet/edumeet-management-server#78, which is in this release ([GHSA-xxp5-2mv5-fgj7](https://github.com/edumeet/edumeet-docker/security/advisories/GHSA-xxp5-2mv5-fgj7))
- edumeet-docker: Keycloak records the visitor's address in its events and sessions, instead of the proxy's address for every visitor. `.env` sets `KC_PROXY_HEADERS=xforwarded` and drops `KC_PROXY` and `PROXY_ADDRESS_FORWARDING`, which Keycloak 26 ignores. The `/kc` location of the proxy template sets `X-Forwarded-For` itself instead of appending to the one the visitor sent, because Keycloak takes the first entry as the visitor's address. Take both changes together: an installation with its own copy of the template has to set the header in its `/kc` location before it sets `KC_PROXY_HEADERS`, see [visitor addresses in Keycloak](https://github.com/edumeet/edumeet-docker/blob/main/docs/authentication.md#visitor-addresses-in-keycloak) (edumeet/edumeet-docker#107)
- edumeet-docker: the Keycloak data migration in the operations guide also covers an upgrade from 4.1, whose container is called `edumeet_keycloak` and whose Keycloak 25 database needs `KC_DB_USERNAME=sa` and `KC_DB_PASSWORD=password` in `.env`. Without the migration Keycloak starts empty after the upgrade (edumeet/edumeet-docker#108)
- edumeet-docker: `utils/run-me-first.sh` says why it asks again when a default value such as `supersecret` is entered, and its final hint names `./utils/gen_cert.sh` (edumeet/edumeet-docker#106)
- edumeet-docker: the call quality dashboard ([edumeet-stats-dashboard](https://github.com/edumeet/edumeet-stats-dashboard)) can be added as an optional compose file, `docker-compose.stats.yml`, named in `COMPOSE_FILE` in `.env`. It brings an S3 gateway for the media node's samples, a read-only gateway for the dashboard, a janitor that keeps the samples within an age (30 days) and a size, and the dashboard at `/stats`; see [docs/stats.md](https://github.com/edumeet/edumeet-docker/blob/main/docs/stats.md). Without it nothing changes (edumeet/edumeet-docker#105)

### edumeet-room-server, edumeet-media-node, edumeet-management-server
- Dependencies: engine.io 6.6.13 with ws 8.23.1. It fixes two published denial of service problems of the WebSocket server (GHSA-37g9-w4hg-h9qr, GHSA-v775-f652-7rv6). Every installation should upgrade all three
- Dependencies: ws 8.23.1 also in socket.io-adapter and, in the room server and media node, in socket.io-client, so no ws 8.21 is left; tar 7.5.24. Advisories that only tar 8, glob 14 or minimatch 11 fix are listed with their reason in `osv-scanner.toml`: these packages are used only at install time and by development tools (edumeet/edumeet-room-server#160, #165, edumeet/edumeet-media-node#64, #71, edumeet/edumeet-management-server#61, #65)
- Dependencies: glob 13.0.7, and in the room server and media node node-gyp 13.1.0, which no longer brings cacache, glob 13 and minimatch 10, so fewer advisories are left in `osv-scanner.toml`. A weekly CI job reports when an update within the version ranges lets an entry there go (edumeet/edumeet-room-server#161, #162, edumeet/edumeet-media-node#65, #66, edumeet/edumeet-management-server#62, #63)
- Dependencies: @ungap/structured-clone 1.4.0 in the room server and media node (tests only). Media node: @smithy/core 3.41.1, used by the S3 uploader; npm marks 3.31.1 as deprecated because of a bug in the redaction of data passed to a custom logger. The uploader creates its client without a logger, so it was not affected (edumeet/edumeet-room-server#164, edumeet/edumeet-media-node#68)

### edumeet-management-server
- **Changes behaviour**: for meeting invitations the management server connects only to mail servers on public addresses. A mail server on the server's own networks (loopback, private, link-local), such as a relay container or `localhost`, has to be listed in `invites.privateHosts`; this also applies to settings saved before the update. A password is sent only over TLS: a server that is not `secure` has to offer STARTTLS. Whoever changes the server, port or TLS mode of a tenant's invitation settings has to enter the password again, so a stored password goes only to the server it was entered for. The "Test" button answers in fixed words, with the details in the log (edumeet/edumeet-management-server#94)
- **Changes behaviour**: tenants share an IMAP reply poller only when they share the mailbox with the same TLS mode and password. Before, the mailbox was told by server, port and user only, and the first tenant's settings logged in for all of them. A tenant whose stored IMAP password differs from the others' on the same mailbox now gets a poller of its own, which fails until its password is right (`mailbox ... poll failed` in the log), and replies read by the others' poller are no longer applied to its meetings (edumeet/edumeet-management-server#98)
- **Changes behaviour**: a bot provider whose address (`apiUrl`) moves to another scheme, host or port needs its API key entered again, and an address with `?` or `#` is refused (edumeet/edumeet-management-server#95)
- **Changes behaviour**: the room limits in a tenant's defaults hold. A limit of N allows N rooms (it allowed N + 1), also for creates that arrive at the same time, and tenant admins and owners are held to `managerManagedRoomNumberLimit`, which was never checked before. `0` means no rooms, no value means no limit, and a reached limit answers 403 instead of 500. A tenant or user at a limit cannot create another room until one is deleted or the limit is raised. To see the limits: `select "tenantId", "numberLimit", "userManagedRoomNumberLimit", "managerManagedRoomNumberLimit" from defaults;` (PostgreSQL; MySQL and MariaDB without the double quotes) (edumeet/edumeet-management-server#73)
- **Changes behaviour**: the host names of tenants (`tenantFQDNs`) are listed only with a valid token, and only those of the caller's tenant; super-admins see all. Without sign-in, a lookup of one exact host name still answers, with its `id`, `fqdn` and `tenantId`. A script that lists host names without a token gets 401. A super-admin who belongs to a tenant can add host names to another tenant; before, they were stored in the super-admin's own tenant (edumeet/edumeet-management-server#75)
- **Changes behaviour**: only a super-admin changes a tenant's media node regions (`allowedMediaNodeRegions`). A change by a tenant admin or owner answers 403 "Only a super admin can change the media node regions." and nothing of that request is applied. A save that sends the regions unchanged still works, so older clients keep working. Regions that tenant admins set before the update stay as they are: check them after the update (edumeet/edumeet-management-server#83)
- A signed-in user without a tenant who is not a super-admin sees only their own user, no tenant's invitation settings, and 404 for a tenant's meetings. Before, such a user could list the users of every tenant with their roles, find any of them by e-mail address, and read every tenant's invitation settings without the passwords (edumeet/edumeet-management-server#77)
- An attendee who does not manage a meeting's room gets only the room's id, name and meetings-only setting with the meeting. Before, "Upcoming meetings" carried the room's owners, user roles and group roles (edumeet/edumeet-management-server#79)
- Only tenant admins and owners read the tenant's bot keys and bot providers. Before, every user of the tenant could list them, without the token hashes and API keys (edumeet/edumeet-management-server#84)
- Sign-out through the identity provider sends an absolute `post_logout_redirect_uri` also for a tenant without a `redirect_uri`, built from the server's own callback address. Keycloak with exact redirect URIs refused the relative one with "Invalid redirect uri". A logout `tenantId` that is not a positive integer answers 400 (edumeet/edumeet-management-server#78, #96)
- Refused requests answer 401, 403, 404 or 400 instead of 500, with the same messages; over REST also when the error comes from the second copy of `@feathersjs/errors`, for example when a tenant admin renames a host name. A sign-out without a token answers 401, a sign-in without `tenantId` shows the error page, and the invitation test answers 404 for a tenant without settings and 400 when the server has no `invites.encryptionKey` (edumeet/edumeet-management-server#70, #72, #81, #85)
- Database errors no longer show values: on MySQL and MariaDB the message of a refused query carried its values, such as a password hash for a duplicate user, in the admin pages and the log. A database driver's error reaches a client with its message only, without the query, key details or stack trace (edumeet/edumeet-management-server#66, #67)
- On PostgreSQL, room owners, organizers and attendees get a meeting by its id; before, they got 404. An organizer without a name is added to the meeting's attendees; before, they were left out (edumeet/edumeet-management-server#80)
- API reference: an OpenAPI description generated from the service schemas, with access rules and errors, published at https://edumeet.github.io/edumeet-management-server/. CI runs the tests against PostgreSQL on pull requests and on main (edumeet/edumeet-management-server#69, #74, #76, #82, #86, #89, #90, #91, #93)
- Dependencies: dompurify 3.5.1. 3.4.17 is affected by GHSA-qm7q-q8h9-jg8q, a `SAFE_FOR_TEMPLATES` bypass; the management server does not use that option, so it was not affected (edumeet/edumeet-management-server#87)

### edumeet-room-server
- On MySQL and MariaDB, the owners, user roles and group roles of managed rooms apply, and removing them takes effect in running rooms: the management server returns ids as numbers there, and the room server compared them as strings. A tenant's default for end-to-end encryption applies to ad-hoc rooms, and a managed room's flags and media settings reach the client as true and false, so a switched-off feature no longer shows a stray "0" (edumeet/edumeet-room-server#166, #168, #169, #170, #171)
- **Changes behaviour**: the room server calls a bot provider only at a public address. A provider on the server's own networks has to be listed in `botProviderPrivateHosts`. A provider whose `apiUrl` has `?` or `#` is not called (edumeet/edumeet-room-server#172)

### edumeet-media-node
- `--samplesUploadUri`: a custom S3 endpoint with a user name or password in it is refused, and error messages no longer print the URI. A parameter given more than once, or an endpoint with a query string or fragment, now disables uploads with a warning instead of being used (edumeet/edumeet-media-node@9d7f65c, edumeet/edumeet-media-node#70)
- Samples in parts: with `--samplesPartMinutes <minutes>` (5 to 1440) a client's samples are uploaded in parts while the client is still there, so a long meeting shows in storage while it runs and the store path holds at most one part per client. Off by default (edumeet/edumeet-media-node#62)
- `?compress=gzip` on an `s3://` upload URI stores client sample files gzip-compressed, about ten times smaller. Off by default. The stats dashboard reads such files; take the parameter out before going back to an older media node image (edumeet/edumeet-media-node#63)
- The Dockerfile of the edumeet-media-node repository no longer sets `DEBUG=edumeet:*`, so a `DEBUG` set by the operator applies to an image built from it. The media node's own log level is set with `LOG_LEVEL`. The images on Docker Hub are built with the Dockerfile of edumeet-docker and do not change: there `MN_DEBUG` in `.env` sets `DEBUG`, as before (edumeet/edumeet-media-node#69)

### edumeet-common
- Updated development dependencies (ws, tar, cross-spawn, ip-address); this does not change the common package version used by the server images (edumeet/edumeet-common#17, #21)
- Updated development dependencies (node-gyp, @ungap/structured-clone) and the same weekly CI check as in the other repositories; the common package version stays the same (edumeet/edumeet-common#18, #20)

### edumeet-client
- Screen shares of different shapes, such as a single window or an ultrawide screen, are no longer cut off at the top and the bottom. It happened to a participant whose own screen share, extra video or drawing board was shown next to the shares of others: the rows were planned in another order than the tiles are shown in, so the browser wrapped them into more rows than fit
- Language lists show each language in its own name and script, such as Deutsch, Polski or 简体中文, sorted by that name, with the name in the language of the page beside it. A user who cannot read the current language can find their own. This applies to the language selector and to the invitation language of a meeting and of a tenant
- The video of another participant, and its full screen and own window buttons, have `data-edumeet-*` attributes, so that programs that control the page (see browser-automation.md) can find them. The own window button closes the window again when it is clicked a second time
- The connection check no longer reports a problem with incoming media when nobody is sending any: when the others are muted or have their camera off, the "Receiving media" step says so and is skipped. Before, it turned red with "No audio or video is arriving" (edumeet/edumeet-client#341)
- `config.example.js` names the media node's sample options by their current names, `--samplesStorePath` and `--samplesUploadUri` (edumeet/edumeet-client#342)
- Dependencies: react-router 7.18.7 and cross-spawn 7.1.2 (edumeet/edumeet-client@9b0395c)
- Dependencies: ws 8.23.1, tar 7.5.24, eslint 10.16 and typescript-eslint 8.74. None of them is part of the browser build; ws is used only in the tests (edumeet/edumeet-client#343, #347)
- Dependencies: glob 13.0.7 and node-gyp 13.1.0, with the same weekly CI check as the servers. Neither is part of the browser build (edumeet/edumeet-client#344, #345)
- Admin UI on MySQL and MariaDB: the room table, its yes/no filters and the room dialogs show the room settings. Before, every setting showed "No", and saving a room dialog turned its settings off, end-to-end encryption included (edumeet/edumeet-client#348)
- Admin UI: tenant admins and owners see a tenant's media node regions read-only; only super-admins change them (edumeet/edumeet-client#349)
- Admin UI: when the management server refuses a save, the invitation settings and bot provider dialogs stay open with what was typed, including passwords and a newly generated bot token. Before, they closed and everything typed was lost (edumeet/edumeet-client#351)
- Dependencies: dompurify 3.5.1. The client sanitizes chat messages with an allow-list and does not use `SAFE_FOR_TEMPLATES`, so GHSA-qm7q-q8h9-jg8q did not affect it (edumeet/edumeet-client#350)

## [4.2-20261127-stable] - 2026-11-27
### general
- **Security release**: it fixes twelve security advisories, four of them of high severity, in the management server, room-server, media node, client and edumeet-docker. Every installation should upgrade. All four images are new, and edumeet-docker has a new image for the file-sharing tracker, `edumeet/tracker:4.2-20261127-stable`. There is no database migration in this release
- **edumeet-docker, how to upgrade**: this release needs the new `docker-compose.yml` and proxy template, so changing `TAG` is not enough. Follow the [upgrade steps](https://github.com/edumeet/edumeet-docker/blob/main/docs/operations.md#upgrading-to-a-new-release). A plain `git pull` stops, because `.env` holds the values of the installation; the steps set them aside with `git stash` and put them back. After `docker compose up -d` the proxy has to be restarted (`docker compose restart proxy`), or it keeps its old template (edumeet/edumeet-docker#104)
- **Before upgrading, look for users without a tenant.** A user without a tenant who is not a super-admin counts as a guest at every tenant after the upgrade, also after signing in again. Give such users a tenant; super-admins in the list keep working as before. PostgreSQL: `select id, email, roles from users where "tenantId" is null;` MySQL and MariaDB: `select id, email, roles from users where tenantId is null;` ([GHSA-pjcj-vm3j-mf43](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-pjcj-vm3j-mf43))
- **Upgrade the management server before the room servers, and ask users to sign out and in once.** A user who signed in before the upgrade counts as a guest in rooms until they sign out and in again, because a token issued before this release names no tenant. Reloading the page does not help: the client keeps its token until shortly before it expires, one day by default. Until then an owner has no owner rights in their room ([GHSA-7v93-w94q-5974](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-7v93-w94q-5974))
- **Changes behaviour**: sign-in through a tenant's identity provider works only from https and from the port the tenant's name is registered with. A site on an https port other than 443 has to be registered as `name:port`, as a second entry next to the plain name. A site reached over http cannot sign in any more, except on the server's own computer (`localhost`) ([GHSA-x7ph-mgwg-jxg5](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-x7ph-mgwg-jxg5))
- **Changes behaviour, edumeet-docker**: the bundled Keycloak has a fixed address, `https://<MAIN_DOMAIN>/kc`, and no longer answers under the other names the proxy serves, such as a tenant's own domain; it sends everyone to the main domain. Take the new `docker-compose.yml` and `configs/proxy/nginx.conf.template`, then `docker compose up -d` and `docker compose restart proxy`: the proxy reads its template only when it starts. An installation with its own copy of the template, or with more locations under `/kc`, has to pass the main domain on to Keycloak there too (`Host`, `X-Forwarded-Host`, `X-Forwarded-Server`). If Keycloak is reached under another address, set `KC_HOSTNAME` in `.env`. A tenant whose provider settings use a discovery URL under another name has to change it to the main domain; see [address of the bundled Keycloak](https://github.com/edumeet/edumeet-docker/blob/main/docs/authentication.md#address-of-the-bundled-keycloak) ([GHSA-2h76-2832-57qc](https://github.com/edumeet/edumeet-docker/security/advisories/GHSA-2h76-2832-57qc))
- Security (high): A tenant admin could sign in as users of another tenant through the shared OAuth callback. **After upgrading, check that the authorize, token, userinfo and logout addresses of each tenant's OAuth entry belong to that tenant's identity provider**: addresses that a tenant admin set before the upgrade stay in use ([GHSA-8854-3qpj-9jq4](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-8854-3qpj-9jq4), [GHSA-8r6x-3q3x-xgq3](https://github.com/edumeet/edumeet-client/security/advisories/GHSA-8r6x-3q3x-xgq3))
- Security (high): Switching meetings-only on a room with many long recurring meetings blocked the management server for all tenants ([GHSA-w2g3-gmhv-827q](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-w2g3-gmhv-827q))
- Security (high): A participant could make a media node exit by leaving a new room at the right moment ([GHSA-g8w5-77mc-4r9x](https://github.com/edumeet/edumeet-media-node/security/advisories/GHSA-g8w5-77mc-4r9x))
- Security (high), edumeet-docker: the bundled file-sharing tracker listed the files shared in all rooms to anyone, who could then download them without access to the room, and one message stopped the tracker. Installations without a tracker address (file sharing off) are not affected. The new tracker image answers a scrape without a list of info-hashes, or a malformed one, with nothing, runs only the WebSocket tracker, uses a fixed version of `bittorrent-tracker` and runs as an unprivileged user. `docker-compose.yml` names the new image, `tracker:4.2-20261127-stable` ([GHSA-wm2r-jr2h-hh28](https://github.com/edumeet/edumeet-docker/security/advisories/GHSA-wm2r-jr2h-hh28))
- Security (medium): A user could become owner of a running meeting by creating a room with the id of its deleted room ([GHSA-2x3p-xpgg-rgpv](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-2x3p-xpgg-rgpv))
- Security (medium): Sign-in accepted http and any port of a tenant's host as the page that receives the token ([GHSA-x7ph-mgwg-jxg5](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-x7ph-mgwg-jxg5))
- Security (medium): Tenant admins could change and read data of other tenants: rules, roles, role permissions, invitation settings and replies to invitations ([GHSA-86m8-97f7-5qcq](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-86m8-97f7-5qcq))
- Security (medium): An ad-hoc room held open took the place of a managed room created later under its name ([GHSA-3rqc-pgf2-j2jr](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-3rqc-pgf2-j2jr))
- Security (medium), edumeet-docker: the bundled Keycloak took its address from the `Host` header of a request, so a password-reset e-mail could carry a link to an attacker's server ([GHSA-2h76-2832-57qc](https://github.com/edumeet/edumeet-docker/security/advisories/GHSA-2h76-2832-57qc))
- Security (low): Tenant admins of any tenant could manage rooms that belong to no tenant ([GHSA-pjcj-vm3j-mf43](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-pjcj-vm3j-mf43))
- Security (low): A sign-in token of one tenant counted at every other tenant on a shared room server ([GHSA-7v93-w94q-5974](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-7v93-w94q-5974))
- The media secret is no longer on a command line (this repository and edumeet-docker). `docker-compose.yml` started the media node with `--secret`, and in this repository coturn with `--static-auth-secret`; every account on the host could read the secret in the process list, connect to the media node like a room server and make TURN credentials. The media node now gets the secret from the `MEDIA_SECRET` environment variable only, and coturn from a file inside its container, as edumeet-docker already does for coturn. **edumeet-docker: this needs a media node image of 4.2-20261118-stable or later (`TAG` in `.env`).** An older image does not read the variable and would run without a secret. If you start the media node or coturn with a command of your own, for example in `docker-compose.override.yml`, take `--secret` and `--static-auth-secret` out there too (edumeet/edumeet#1141, edumeet/edumeet-docker#101)
- Proxy (edumeet-docker and this repository): the nginx template no longer sets aside 10 MB per connection on port 443, nor allows buffers of 128 MB and more per request to the management server (edumeet-docker). With the large values, clients that asked for data and did not read it could use up the memory of the host: 60 such connections held about 500 MB. nginx's default of 16 kB is used for port 443 now, and 16 kB buffers for the management server. An installation with its own copy of the template has to take the change over by hand (edumeet/edumeet-docker#100, #1140)
- **Proxy, changes behaviour** (edumeet-docker and this repository): the HTTPS server sends `Strict-Transport-Security: max-age=31536000` (HSTS). Before, the line was there but commented out in edumeet-docker. A browser that has visited the site uses HTTPS for this host name from then on, for a year after its last visit. For such a browser, nothing on the host name opens over plain HTTP any more, on any port, and a certificate error cannot be passed. Removing the header later does not make browsers forget it; that needs `max-age=0` for a while. If another service is reached as `http://<the same name>:<port>`, or the certificate renewal is not reliable, read [HTTPS only (HSTS)](https://github.com/edumeet/edumeet-docker/blob/main/docs/certificates.md#https-only-hsts) before upgrading ([minimal deployment](docs/minimal-deployment.md#https-only-hsts); edumeet/edumeet-docker#100, #1140)
- Proxy (edumeet-docker): nginx runs one worker per CPU core (`worker_processes auto`) and is reloaded only when the certificate has changed, as in this repository since edumeet/edumeet#1133. Before, it ran a single worker and was reloaded every six hours; each reload left the old worker running until its websocket and TURN connections had ended (edumeet/edumeet-docker#100)
- `run-first.sh` and edumeet-docker's `utils/gen_cert.sh` replace an existing certificate correctly. Before, only part of the old certificate was removed, so Certbot saved the new one under another name (`<domain>-0001`), the proxy did not find it and kept the one-day placeholder certificate (edumeet/edumeet-docker#99)
- **edumeet-docker, action needed on existing installations**: `utils/run-me-first.sh` leaves no secret readable by the other accounts of the host. Before, it restricted only `.env`; the key that signs every login (`configs/mgmt/default.json`) and the admin password, which the script wrote in clear text into `configs/_mgmt_pwchange/202310300000000_migrate.ts`, stayed readable by every account. The script now closes the installation directory (`chmod go-rwx .`), the password file reads the password from the environment and holds none, and the private key is no longer printed. On an existing installation run `git checkout configs/_mgmt_pwchange/202310300000000_migrate.ts` before the upgrade steps, and `chmod go-rwx .` after them. If other people have accounts on the host, set a new admin password and create a new key; see [files with secrets](https://github.com/edumeet/edumeet-docker/blob/main/docs/operations.md#files-with-secrets) (edumeet/edumeet-docker#102)
### edumeet-media-node
- **Changes behaviour**: the media node does not start without a secret (`MEDIA_SECRET`, or `--secret`), and it accepts a connection only if it presents that secret. Before, a media node started without a secret accepted every connection that sent none, so anyone who could reach its port could use it like a room server. A node that was run without a secret on purpose needs one now, the same as `mediaNodes[].secret` in the room server's configuration (edumeet/edumeet-media-node#61)
- The media node no longer exits when a WebRTC transport closes while its bitrate limits are being set, for example because the only participant left the room at that moment ([GHSA-g8w5-77mc-4r9x](https://github.com/edumeet/edumeet-media-node/security/advisories/GHSA-g8w5-77mc-4r9x))
### edumeet-room-server
- **Changes behaviour**: the room server does not start when a media node in its configuration has an empty `secret`, for example from `"secret": "${MEDIA_SECRET}"` with the variable not set. Before, it connected without a secret, which only worked with a media node that asked for none (edumeet/edumeet-room-server#157)
- Rooms open again for a tenant that has defaults but no default role. Before, nobody could enter any room of such a tenant, ad-hoc or managed: the participant was dropped while entering and the room server logged `addPeer() failed`. Tenants without defaults, or with a default role in them, were not affected (edumeet/edumeet-room-server#158)
- The room server ends a meeting when its room changes in the management server: when a managed room is created under the name of an open ad-hoc room, and when a managed room is deleted while its meeting runs. The participants see that the meeting has ended, and the next connection opens the room as what it is now. After the room server has lost its connection to the management server, it compares every open room with it once. A change to a room is applied only to an open room of the same tenant ([GHSA-3rqc-pgf2-j2jr](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-3rqc-pgf2-j2jr))
- **Changes behaviour**: the room server takes a sign-in token only at the addresses of the tenant named in it. A token of another tenant, or one issued before this release, counts as a guest. A super-admin's token works at every tenant, as before; that of any other user without a tenant only at addresses without a tenant ([GHSA-7v93-w94q-5974](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-7v93-w94q-5974))
- Changes in the management server reach a running meeting in more cases: what a room's default role loses is taken from every guest, also while the role gives the right to moderate; switching chat, file sharing or breakout rooms off holds for participants already in the room; a change of a user's rights reaches every session of that user in the room; a deleted user is taken out of the owners and roles of running rooms; a room lets go of a deleted meeting's token, so the link of its replacement works; and a reconnect no longer binds a meetings-only room to a meeting outside its time
### edumeet-management-server
- `yarn set-password <email>` works when a tenant has an account with the same address: it changes the account that belongs to no tenant, such as the super-admin. Before, it refused, so one such account in a tenant stopped an operator from setting the super-admin's password. `yarn set-password <email> <tenantId>` changes the account of a tenant (edumeet/edumeet-management-server#60)
- **Changes behaviour**: only a super-admin can create a tenant's OAuth entry or change its authorize, token, userinfo and logout addresses. A tenant's admins keep the client ID, the secret, the scope and the other settings ([GHSA-8854-3qpj-9jq4](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-8854-3qpj-9jq4))
- `invites.maxMeetingsPerRoom` (default 100) limits the recurring or upcoming meetings of a room. Past single meetings do not count, so a room keeps its history. When a room's meetings-only setting changes, the invites are re-sent only for meetings that may still take place, and a change during a re-send is queued into one more round ([GHSA-w2g3-gmhv-827q](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-w2g3-gmhv-827q))
- A request that creates a room can no longer choose the room's id; the database assigns it ([GHSA-2x3p-xpgg-rgpv](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-2x3p-xpgg-rgpv))
- **Changes behaviour**: a room without a tenant is managed only by a super-admin, as its meetings already were. An owner has rights only in a room of their own tenant; owners that a tenant admin added to a room without a tenant lose those rights. On an installation without tenants nothing changes. To find such rooms: `select id, name from rooms where "tenantId" is null;` (PostgreSQL) or `select id, name from rooms where tenantId is null;` (MySQL and MariaDB) ([GHSA-pjcj-vm3j-mf43](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-pjcj-vm3j-mf43))
- Every token the management server issues names a tenant (`tenantId`), at sign-in and on refresh: the user's tenant, `null` for a super-admin, `0` for any other user without a tenant ([GHSA-pjcj-vm3j-mf43](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-pjcj-vm3j-mf43))
- A rule or role of a tenant admin stays in the admin's tenant, whatever the request names. Id fields are integers in all schemas, so a number with a fraction is refused, and an id in a removal has to be a plain positive integer. The check of a tenant's invitation settings answers "not found" for a row of another tenant, whatever the request holds. On MySQL and MariaDB that check now also runs for settings that are already stored. A reply to an invitation is applied only to meetings of the tenants that use the mailbox it was read from ([GHSA-86m8-97f7-5qcq](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-86m8-97f7-5qcq))
### edumeet-client
- Admin UI: for tenant admins, the identity provider addresses of the tenant's OAuth entry are read-only, and the well-known lookup and the add button are disabled. A tenant admin can enter a new client ID and secret without deleting the entry ([GHSA-8r6x-3q3x-xgq3](https://github.com/edumeet/edumeet-client/security/advisories/GHSA-8r6x-3q3x-xgq3))
### edumeet-sip-gateway
- New repository [edumeet-sip-gateway](https://github.com/edumeet/edumeet-sip-gateway): SIP room systems (Cisco, Poly and others) join eduMEET meetings with video, sound and their presentation, through gateways based on RENATER's [SIPMediaGW](https://github.com/Renater/SIPMediaGW). It deploys a central SIP server and gateway hosts; the gateway code with the eduMEET connector is the fork [edumeet-sipmediagw](https://github.com/edumeet/edumeet-sipmediagw)

## [4.2-20261126-stable] - 2026-11-26
### general
- **Security release**: it fixes a high-severity advisory in the management server and one in edumeet-docker. Every installation should upgrade. The management server, room-server and client images are new; the media node is that of 4.2-20261118-stable. The management server adds a database migration, so back up the database first: after it, an older management server image no longer starts on that database
- Security (high): The limit on failed password logins to the management server could be passed by sending the attempts at the same time or from many addresses ([GHSA-978c-pxr4-gpcp](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-978c-pxr4-gpcp))
- Security (high), edumeet-docker: the shipped `.env` switched TLS certificate verification off in the management server, room-server and media node (`NODE_TLS_REJECT_UNAUTHORIZED=0`), so whoever could intercept the connection to a tenant's identity provider could sign in as any user of that tenant. `docker-compose.yml` now sets `NODE_TLS_REJECT_UNAUTHORIZED=1` for these services, also when an older `.env` still has the line. A server with a certificate from a private CA needs that CA in `certs/extra-ca/` and `NODE_EXTRA_CA_CERTS` in `.env`; see [certificate verification](https://github.com/edumeet/edumeet-docker/blob/main/docs/certificates.md#certificate-verification) ([GHSA-p8h7-cmgv-2rvx](https://github.com/edumeet/edumeet-docker/security/advisories/GHSA-p8h7-cmgv-2rvx), edumeet/edumeet-docker#94)
- edumeet-docker: the proxy and the client image use nginx 1.31.9 (was 1.31.6), which fixes CVE-2026-123007, CVE-2026-123634, CVE-2026-123633, CVE-2026-121810 and CVE-2026-113425 in nginx. An existing `.env` keeps its own `NGINX_IMAGE`; set it to `nginx:1.31.9-alpine` there
- `docker-compose.yml` pins the edumeet images to the stable release instead of using `latest`, so a checkout of a release tag runs the images of that release
- The release workflow moves the `latest` tag of the edumeet images on Docker Hub to each new stable release. Before, `latest` was last moved in April 2026
- `run-first.sh` and edumeet-docker's `utils/gen_cert.sh` and `utils/gen_dev_cert.sh` download Certbot's recommended TLS parameters from their new place in the Certbot repository. Since Certbot moved them, the scripts saved the text `404: Not Found` as `certbot/conf/options-ssl-nginx.conf` and `ssl-dhparams.pem`, and the proxy did not start. A failed download now stops the script, and a file left by a failed run is replaced on the next run.
- edumeet-docker: `utils/gen_cert.sh` starts all services before the proxy and waits until the proxy answers. Before, a first run failed with `host not found in upstream`, because nginx only starts when the services it forwards to are running (edumeet/edumeet-docker#97)

### edumeet-management-server
- Failed password logins are counted when the attempt starts, so of a burst sent at once only 10 are checked and the rest get HTTP 429. An IPv6 /64 counts as one address. Accounts with the super-admin or edumeet-server role also take only 10 failed logins in 15 minutes from all addresses together. Room servers are left out of that account limit: private addresses always, and the addresses in the new `ROOM_SERVER_ADDRESSES` (IP addresses or CIDR ranges, comma separated) for room servers that reach the management server from public addresses
- A meeting token opens its meetings-only room from an hour before the meeting (or each occurrence of a series) until an hour after it ends. The hour starts when the room empties, so a meeting that runs over keeps its token, and whoever enters during that hour starts it again. A migration adds the column `lastActiveAt` to `meetings`.

### edumeet-room-server
- In a meetings-only room, a valid meeting token is refused too early or too late, with the times of the meeting. A room bound to a meeting reports to the management server while it is in use and when it empties. Switching the setting off and on again no longer releases the room from its meeting; the room keeps it until it empties.

### edumeet-client
- The join dialog tells a participant with a valid meeting token when the meeting starts, or that it is over, instead of asking for the token again. For automation, the text is the control `meeting-closed`, and a headless page leaves with `meetingTokenEarly` or `meetingTokenOver`.
- Automation can change the language of the page with the `edumeet:set-locale` event, as the language menu does; a language the page does not have is ignored ([automation reference](https://github.com/edumeet/edumeet-client/blob/main/docs/browser-automation.md)).
- Changing the screen sharing frame rate while sharing no longer shows the share as stopped, and no longer shows an error when the shared screen has audio; the share continues with the new frame rate.
- Switching the camera or the microphone keeps it on, off or muted as it was. If the switch fails, the device in use keeps working and stays selected in the device menu. The device menus wait while the device is starting or switching. A microphone or camera that a moderator stops during a switch is no longer started again. A local recording keeps your microphone after you switch to another one, and records it only while you are not muted.
- Choosing a microphone in the microphone button menu while the microphone is off only selects it: the microphone is not turned on and not opened. The camera button menu no longer keeps a second copy of the chosen camera open, so the camera light goes off when the camera is turned off. On the join and lobby screens, choosing a camera or microphone while it is off only selects it; before, the preview turned on while the room then started with it off.
- Turning the microphone on, also after a reconnect or a change of the audio settings, uses the selected microphone, not the first one in the list. If the selected microphone cannot be opened, the browser's default one is used. A switched or stopped microphone is released, so the browser no longer shows it as in use.
- Screen readers announce the right label for the camera and microphone selectors; before, both selectors could get the same label.
- After a long disconnect, a muted microphone comes back muted; before, it stayed stopped and unmuting it sent nothing. A muted microphone that is started again (reconnect, change of the audio settings) now starts muted instead of unmuted for a moment. A microphone or camera that cannot start again after a reconnect shows as off. With blur or a background image, a reconnect no longer leaves the camera open. A local recording that spans a reconnect keeps the audio of the other participants.
- The threshold slider in the advanced audio settings now works and is called "Voice detection threshold" (it had the same label as the noise suppression switch): your own volume indicator and the "muted but speaking" alert ignore sound below it, as a hint under the slider says. It also works with the keyboard. The default stays -60 dB; a `noiseThreshold` outside -100 to 0 falls back to it.
- The app bar has its own logo option, `theme.appBarLogo`. On the default dark app bar, a deployment without its own logo now shows the light eduMEET logo (`images/logo.edumeet.light.svg`); join and lobby keep the dark logo. A deployment with its own logo or app bar colour sees no change ([configuration](https://github.com/edumeet/edumeet-client/blob/main/docs/configuration.md)).

## [4.2-20261118-stable] - 2026-11-18
### general
- **Security release**: it fixes a high-severity advisory in the room-server and mitigates Java4Shell in the bundled Keycloak. Every installation should upgrade. The room-server and client images are new; the management server and media node are those of 4.2-20261113-stable
- Security (high): Session recovery replay can be requested again and again, stalling the room server ([GHSA-3q2c-6p9p-wmm6](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-3q2c-6p9p-wmm6))
- edumeet-docker: Keycloak runs with `-XX:-UseBASE64Intrinsics` against Java4Shell (CVE-2026-114938), a heap overflow in the Base64 code of the Red Hat OpenJDK in every Keycloak image up to 26.8.2, on CPUs with AVX-512 VBMI. A `JAVA_OPTS_APPEND` set in `.env` is kept. The flag goes again once a Keycloak image ships a fixed JDK (edumeet/edumeet-docker#91)
- edumeet-docker: Keycloak keeps its database in the `keycloak-data` volume, so its
  realms and users survive when the container is recreated. **Before the first
  `docker compose up -d` of this release, copy the database over** using the
  [Keycloak data migration steps in the operations guide](https://github.com/edumeet/edumeet-docker/blob/main/docs/operations.md);
  otherwise, Keycloak starts empty (edumeet/edumeet-docker#91)
- edumeet-docker: the client container has a restart policy, so it comes back after a reboot of the host. Before, the proxy kept failing until it was started by hand (edumeet/edumeet-docker#90)

### edumeet-room-server
- A session recovered after a dropped connection is handed each stored message at most once, at most as often per minute as a participant may reconnect, and within a budget of replayed bytes per client address. A recovered connection that names another participant than the one its session belongs to is cut. Refused session recoveries count as limit hits for `suspiciousClients` (GHSA-3q2c-6p9p-wmm6)

### edumeet-client
- Stable `data-edumeet-*` attributes on the join dialog, the control bar, the reactions menu, the leave dialog and the chat, for room connectors and other programs that control the page (AUTOMATION.md)

## [4.2-20261113-stable] - 2026-11-13
### general
- The room-server, management server and media node images use Node.js 24.22.3
- `run-first.sh` writes `.env` readable by its owner only, also when it already exists
- `run-first.sh` sets `LOCAL_IP`, this host's own address (the private one behind NAT), which the TURN server maps `EXTERNAL_IP` to so that a media node on the same host stays reachable. A `LOCAL_IP` already in `.env` is kept when the script rewrites the file, unless it is `0.0.0.0`. edumeet-docker's `utils/run-me-first.sh` now also replaces a `LOCAL_IP` of `0.0.0.0`, with which the TURN server would relay to every peer
- The room-server mounts only `room-server/config.json.template` and builds its `config.json` inside the container, so the built file with the media secret no longer lands in the `room-server` folder; `run-first.sh` removes one left there by an earlier version

### edumeet-media-node
- mediasoup update 3.32.2. Bandwidth estimation is now mediasoup's own instead of the one from libwebrtc: when a participant's connection gets worse and then better again, the estimate is back within seconds instead of climbing slowly for more than a minute. Also fixes a worker crash on an oversized incoming packet, RTP timestamp jumps when simulcast switches layers, and SRTP errors on bandwidth probing packets. Media nodes on 3.30 and 3.32 send media to each other, so they can be upgraded one at a time
- Package upgrades to clear reported security advisories
- The media node reads the room servers' secret from the `MEDIA_SECRET` environment variable when `--secret` is not given, so the secret can stay off the command line

### edumeet-management-server
- Updated the Mocha test dependency and its transitive dependencies

### edumeet-common
- Updated test dependencies; this does not change the common package version used by the server images

### edumeet-room-server
- Closing the whiteboard keeps its drawings. They go with Erase all, or with the meeting's other content when the last participant leaves
- `suspiciousClients`: new defaults `shortConnectionSeconds` 10 and `maxShortConnections` 200, so that a large class behind one address whose network drops shortly after it joined is not written to the file
- The room-server accepts WebSocket connections only, no long-polling. A reverse proxy in front of it must pass WebSocket upgrades, as the proxy configurations of this setup and of edumeet-docker do
- A client whose connection dropped gets back what it missed only once, only from shortly before the drop, and only as much as a connection may have waiting; otherwise it rejoins the room as on any reconnect
- Whiteboard changes are passed on to the other participants with only the fields that the room-server checked
- A connection closed because more data waits for its client than allowed is no longer written to the suspicious clients file; a client that took nothing at all for a while still is

### edumeet-client
- The whiteboard opens with the pencil, and its toolbar shows the pencil, text, eraser and then the move tool. On mobile and in the headless view, where the toolbar is hidden, the board keeps the move tool
- When the whiteboard is opened again, it shows its drawings as they were when it closed; update client and room-server together
- The client connects to the room-server over WebSocket only
- Closing or reloading the page leaves the meeting at once, as the leave button does. Before, the room-server kept the participant for its reconnect window

## [4.2-20261112-stable] - 2026-11-12
### general
- **Security release**: it fixes a high-severity advisory in the room-server and one in the management server. Every installation should upgrade. The room-server, management server and client images are new; the media node is that of 4.2-20261111.2-stable
- Security (high): Reconnecting in a loop exhausts the room server's memory ([GHSA-jp8j-rw69-r9cp](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-jp8j-rw69-r9cp))
- Security (high): A long list of ids in a meeting query ties up the database for every tenant ([GHSA-pj9h-q4pg-wmqf](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-pj9h-q4pg-wmqf))
- The compose setup publishes the client (8080) and room-server (8443) ports on 127.0.0.1 only. The proxy reaches both over the compose network; on all interfaces, clients could bypass it and send the room-server their own `X-Forwarded-For` (edumeet/edumeet#1121)

### edumeet-management-server
- A request on meeting attendees or invitation replies may name at most 5000 ids, and the room check looks up only distinct ids, in one query per table (GHSA-pj9h-q4pg-wmqf)
- Password sign-in works when several accounts share an e-mail address, for example a local account and an account a tenant's identity provider created with the same address: only accounts with a password take part, and the oldest one that accepts the password is signed in. Before, an arbitrary account with the address was picked, so a passwordless account could lock the super admin or the room-server's service account out of password sign-in. An e-mail that is not text is refused (edumeet/edumeet-management-server#54)
- Invitations are sent at most four at a time per SMTP mailbox, and a message is built only when its turn comes, so a large meeting no longer fills the management server's memory, and a mailbox that cannot be reached delays only the tenants that send through it. A meeting has at most `invites.maxAttendeesPerMeeting` attendees (default 300), also when the client adds them all at once; attendee e-mail addresses may have 254 characters and names 200 (edumeet/edumeet-management-server#54)

### edumeet-room-server
- The room state sent on a reconnect or a change of breakout room, and the chat messages in the main room, are no longer kept for connection state recovery; every reconnect hands out the state again (GHSA-jp8j-rw69-r9cp)
- A connection whose client does not read what it is sent is closed, so what waits for it does not stay in memory (GHSA-jp8j-rw69-r9cp)
- Limits per participant on how often it can reconnect, change breakout room or be moved by moderators, and on its chat messages, whiteboard data and MLS requests. MLS messages are handled only in rooms with end-to-end encryption on, and an MLS commit is accepted only when it adds a joiner or removes members who left (GHSA-jp8j-rw69-r9cp)
- Limits on the size of the chat history, the shared files and the whiteboard, and on the number of breakout rooms. Control characters and broken surrogate pairs are cleaned out of chat messages and display names, and magnet links must be plain ASCII (GHSA-jp8j-rw69-r9cp)
- New optional setting `suspiciousClients`: the room-server writes the addresses of clients that behave unusually to a file, for the operator to act on, for example with a temporary firewall ban. It is off by default and blocks no one itself. See [SUSPICIOUS-CLIENTS.md](SUSPICIOUS-CLIENTS.md)
- `X-Forwarded-For` is believed only from the reverse proxies in the new `trustedProxies` setting, by default loopback and private networks. A proxy on a public address or in 100.64.0.0/10 must be listed, otherwise media node selection and the address ranges of bot tokens see the proxy's address. A forwarded entry counts only when it is an IP address (edumeet/edumeet-room-server#148)
- A change of a default role reaches the rooms that use it: what the role no longer gives is taken away and what it adds is given. Rights granted in the meeting, and the moderator's rights in an unmanaged room, stay. When the tenant's default role cannot be fetched, the room keeps the one it has (edumeet/edumeet-room-server#148)
- A guest waiting in the lobby of an unmanaged room gets no moderator rights: who arrives first at a locked room with nobody in it is let in with the default role (edumeet/edumeet-room-server#148)
- The Prometheus exporter listens on its configured `ip`. A configuration that names 127.0.0.1 no longer answers scrapes from other hosts (edumeet/edumeet-room-server#148)

### edumeet-client
- The eraser stores in each drawing it touches only the part of the stroke near that drawing, instead of the whole stroke. Erasing across handwriting sends about a tenth of the data it did and keeps the whiteboard much smaller; it looks the same, and undo and redo are unchanged. The room-server's whiteboard limits in this release rely on it: update client and room-server together, and a browser tab still running the old client that erases a lot is refused until it reloads
- Links in chat messages open in a new tab without access to the meeting tab (`rel="noopener noreferrer"`), also links written as raw HTML (edumeet/edumeet-client#330)
- The meeting page and the management view take a sign-in token only from the sign-in tab they opened themselves (edumeet/edumeet-client#330)
- Reactions from other participants are accepted only when they are one of the known reactions; an unknown one shows nothing (edumeet/edumeet-client#329)
- The client monitor clears the issues of a peer connection once it is closed

## [4.2-20261111.2-stable] - 2026-11-11
### general
- **Security release**, the third today: the compose setup now makes its own TLS key and certificate for the media node and the room-server pins that certificate, so the media secret and the media signalling go only to this media node. Before, the room-server accepted any certificate, and the media node used the demo key published with eduMeet, so someone on the network path between room-server and media node, or able to redirect the media node's address, could read the secret and steer the participants' media (see [GHSA-whxx-hmc3-j8q4](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-whxx-hmc3-j8q4)). The room-server image is new; the client, management server and media node are those of 4.2-20261111.1-stable
- Upgrading a compose setup: pull this checkout, run `./media-node-cert.sh` (`run-first.sh` also runs it), then `docker compose up -d`. The script writes `certs/media-node/` with a certificate for `LISTEN_IP` and keeps it on later runs; run it again after changing `LISTEN_IP`. If `docker compose up` ran before the script, docker has created `certs/media-node` as root: remove that folder and run the script
- A media node on another host keeps working as before, with a warning at start. Give it its own certificate and set it as that node's `ca` in `mediaNodes`; the room-server README has the command. A later release will refuse unvalidated media nodes

### edumeet-room-server
- A media node whose `ca` file cannot be read no longer stops the room-server at start. The node is not used, and the room-server does not fall back to an unvalidated connection
- The connection to the media node uses WebSocket only, so the secret is no longer sent in the URL of each long-polling request
- Clearing a shared file needs an entry of one's own for it, unless one is a moderator; before, any participant could clear the file of a sharer who had left (edumeet/edumeet-room-server#147)

## [4.2-20261111.1-stable] - 2026-11-11
### general
- **Security release**, a follow-up to 4.2-20261111-stable: it fixes two more high-severity advisories in the room-server, found by a scan of the released code. Every installation should upgrade. Only the room-server image is new; the client and management server are those of 4.2-20261111-stable, and the media node is that of 4.2-20261026-stable. No configuration changes are needed beyond those of 4.2-20261111-stable
- Security (high): Participant can join a room twice under one peer ID as a hidden twin ([GHSA-gp29-w6qr-xcpv](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-gp29-w6qr-xcpv))
- Security (high): Malformed reaction crashes other participants' clients ([GHSA-5j89-579x-4frx](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-5j89-579x-4frx))

### edumeet-room-server
- A peer that only claims to be a bot (headless) no longer passes the room lock; only verified bots do (edumeet/edumeet-room-server#146)
- The reconnect permission cache checks the peer kind, holds one entry per peer and is dropped when the room's permissions change, so a kick also ends the cached rights
- One router assignment per peer; routers of a replaced assignment stay owned until released
- Shared files are cleared by info-hash, and the file of a participant who left no longer blocks
- Whiteboard objects are checked against an allow-list per object type
- A closed connection's socket.io recovery session is dropped, so a reconnect does not replay room state

## [4.2-20261111-stable] - 2026-11-11
### general
- **Security release.** It fixes 19 security advisories in the management server, the room-server and the compose setups, five of them critical; every installation should upgrade. The management server, room-server and client images are new; the media node image is that of 4.2-20261026-stable
- Upgrading needs these steps; the release notes describe them in detail:
  - Back up the database. The management server runs two new migrations (Postgres and MySQL)
  - Use your own token key pair. The management server no longer starts with the private key published with eduMeet, and the room-server ignores its public key. edumeet-docker: `utils/run-me-first.sh`; otherwise `openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096`. Put the private key in the management server's `authentication.secret` and the public key in the room-server's `managementService.jwtPublicKeys`. If you ran with the published key, review users, tenants, tenant host names and rules
  - Set a super-admin password. Signing in with the published `supersecret` or `supersecret2` is refused: `docker compose exec -it edumeet-management-server yarn set-password edumeet-admin@localhost`, and put the same password in `MANAGEMENT_PASSWORD`
  - Compose setups: set `LOCAL_IP` in `.env` (the host's own address, the private one behind NAT, never `0.0.0.0`), run `chmod 600 .env` and run `docker compose` as its owner. In a `command:` override of the `turn` service, give only the options you change
  - Identity providers that never mark an e-mail verified but take it from a managed directory, such as Feide: set `trust_email` on the tenant's OAuth entry. An identity provider on an internal network or on `http`: list its host in the management server's `oauthPrivateHosts`
- The TURN server refuses TCP relay and relaying to private, loopback, link-local, carrier-grade NAT and IPv6 loopback, IPv4-mapped, unique-local and link-local addresses, except `EXTERNAL_IP` and `LOCAL_IP`, and allows 12 allocations per user. Media nodes on other hosts with private addresses need an `--allowed-peer-ip` each. coturn reads the shared secret from a file in its container instead of its command line
- Security (high): TURN relay lets any meeting participant reach internal networks and cloud metadata ([GHSA-c43h-w2xf-2wm4](https://github.com/edumeet/edumeet-docker/security/advisories/GHSA-c43h-w2xf-2wm4))
- Security (medium): Media secret readable by other accounts on the host ([GHSA-gjjw-h2mv-j97q](https://github.com/edumeet/edumeet/security/advisories/GHSA-gjjw-h2mv-j97q))

- The participant list shows who moderates the room: a moderator has a person-with-a-cog icon by their name, explained by a "Moderator" tooltip, and moderators are listed first, your own row included when you are one. When moderation passes on in an unmanaged room, everyone is told who the new moderator is, and the new moderator is told they now are. The room-server sends a `moderator` flag with each participant and announces a change of it, also when a moderator promotes or demotes someone during the meeting. The client and the room-server should be upgraded together; with only one of them upgraded nobody is marked
- Security: the default room role shipped in `room-server/config.json.template`, in edumeet-docker's template, in the room-server's example config and in its built-in fallback no longer gives every participant moderator rights. In an unmanaged room every participant but the first gets this role. It included `MODERATE_ROOM`, `MODERATE_CHAT`, `MODERATE_FILES`, `CHANGE_ROOM_LOCK`, `PROMOTE_PEER`, `CREATE_ROOM` and `LOCAL_RECORD_ROOM`, so anyone with the room's URL could mute, kick, unlock, admit from the lobby or close the meeting. The role now grants `SEND_CHAT`, `SHARE_AUDIO`, `SHARE_VIDEO`, `SHARE_SCREEN`, `SHARE_EXTRA_VIDEO`, `SHARE_FILE` and `CHANGE_ROOM`. The first participant of an unmanaged room and the owners of a managed room are moderators as before, and can give others more during the meeting. When the last moderator of an unmanaged room leaves, the participant who has been in the room longest becomes moderator, with the rights the first participant gets, so a room is not left without one; a bot is never made moderator. The shipped compose setup builds `room-server/config.json` from the template at every start. Before applying the restricted role, upgrade to a room-server image containing edumeet/edumeet-room-server#145 and recreate the room-server container with that image; pulling this checkout and restarting an existing container does not update its server code, and an older server can leave the room without a moderator when the first participant leaves. An installation with an edited template or its own config keeps its role and should remove these permissions from `defaultRoomSettings.defaultRole` there after upgrading
- A participant who joins a large room starts with microphone and camera off and is told why, even if both were on in the join screen. Every microphone or camera that is on, muted ones included, makes the server create a stream for each participant, so in a room of hundreds they were most of the cost of a join. The client config `largeRoomThreshold` sets the room size, counted without bots like the participant count (default 50, `-1` for no limit). A participant back after a disconnect keeps the media they had, and a short reconnect no longer turns on a microphone that was off
- Moderators can stop a server recording, live stream or transcription from the More menu too: while one runs in their session, its entry there offers to stop it, as Stop in the bot menu does
- Media keeps flowing after a media node drops in the middle of a meeting. A connection that closed before it was ready, or that a stale request timed out, left requests for a router waiting for ever, and new streams were offered to the participants one at a time, so one stuck participant held up the rest. A connection now closes only itself and fails what waits on it at once, leaving or reconnecting ends a wait for a router, and new streams go to all participants at the same time
- The documentation now states the browsers end-to-end encryption needs, those with `RTCRtpScriptTransform`: Chrome and Edge 141 or later, Firefox 117 or later, Safari 15.4 or later. An older browser is refused in an encrypted room
- How many server recordings, live streams and transcriptions a room may run at the same time, breakout rooms included, is now a setting: the room-server's `maxBotJobsPerRoom` (1 to 100, default 10 as before), which a tenant can lower for its own rooms in the tenant editor but not raise. A moderator who starts one more job than the room may run is told the limit instead of a plain failure, and a provider that answers a new job with `429` is reported to the moderators as busy. The management server part is in 4.2-20261109-stable. Upgrade the client together with the room-server, as an older client shows nothing when the limit is reached
- The example client config no longer enables transcription, which was already off by default in the code. The client README now lists its default as off and says where the speech goes: the browser's speech recognition sends the speaker's audio to the browser vendor (Google, Microsoft or Apple), outside end-to-end encryption, so it should be enabled only where the privacy notice covers that
- Package upgrades in the client and room-server to clear reported security advisories, including a denial of service in the room-server's signaling transport (Engine.IO) reachable without authentication

### edumeet-management-server
- Super admins sign in with their password only, not through a tenant's identity provider. Gain rules can no longer grant super admin; such rules are skipped with a warning
- Only super admins add tenant host names (FQDNs), and a host name can no longer be renamed or moved to another tenant. Review host names that tenant admins added before the upgrade
- An e-mail address from an identity provider counts for access rules, grants and account linking only when the provider marks it verified, or when the tenant's OAuth entry has `trust_email`
- A tenant's identity provider URLs must use https and must not point to a private or local address, also when the host name resolves to one from inside the management server; list internal providers in `oauthPrivateHosts`. The sign-in requests to the provider follow no redirects, so a profile endpoint that answers with a redirect stops the sign in. Provider errors are only logged, no longer shown on the sign-in page
- Recurring meetings need an end (`COUNT` or `UNTIL`) and use `FREQ` (daily to yearly), `INTERVAL`, `BYDAY` and `WKST` only, a daily rule with `BYDAY` only with interval 1; stored rules outside these limits count as single meetings. Invitation replies count only from the attendee's own address
- Room and tenant backgrounds and logos accept only a plain http(s) URL or a path
- Security (critical): Unverified identity-provider e-mail decides access rules and grants ([GHSA-2286-xxj3-q4hf](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-2286-xxj3-q4hf))
- Security (critical): Super-admin password and token signing key shipped publicly ([GHSA-f7h3-568w-4xvr](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-f7h3-568w-4xvr))
- Security (critical): Tenant admin can move a tenant FQDN into another tenant and capture its users' sign-in tokens ([GHSA-wmcc-xp5q-j68x](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-wmcc-xp5q-j68x))
- Security (high): Room owner can take over other rooms' meetings, attendees and RSVPs ([GHSA-75h4-h948-ph63](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-75h4-h948-ph63))
- Security (high): Any tenant user can change groups, group memberships and role permissions, and gain moderator rights ([GHSA-85c7-fv64-rxcp](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-85c7-fv64-rxcp))
- Security (high): Tenant admin can make users of another tenant admin or owner of that tenant ([GHSA-c3xr-qpgc-3vgq](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-c3xr-qpgc-3vgq))
- Security (high): Tenant admin can create or move an OAuth login configuration into another tenant ([GHSA-fvx5-qvc7-rw58](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-fvx5-qvc7-rw58))
- Security (high): Tenant admin can become platform super admin through gain rules or the tenant's identity provider ([GHSA-m7j3-qmgr-5jg4](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-m7j3-qmgr-5jg4))
- Security (high): A crafted recurrence rule or e-mail blocks the management server for every tenant ([GHSA-v9mm-c48j-r7g5](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-v9mm-c48j-r7g5))
- Security (high): Tenant admin can claim any unregistered host name for their tenant ([GHSA-x96c-pff2-j6cj](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-x96c-pff2-j6cj))
- Security (medium): Tenant identity provider URLs reach internal networks, and room background and logo inject CSS ([GHSA-3q4w-h2c3-c64c](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-3q4w-h2c3-c64c))
- Security (medium): Sign in error page injection, hidden user details bypass, cross-tenant invitation mail test and forged invitation replies ([GHSA-mgg5-p724-2f58](https://github.com/edumeet/edumeet-management-server/security/advisories/GHSA-mgg5-p724-2f58))

### edumeet-room-server
- A participant resumes a session after a reconnect only while it is still in the room, and only bots with a verified token keep the reconnect exception. Locking a room sends participants who are still waiting back to the lobby
- Limits per participant: 2 producers per media source, 8 extra videos and 8 extra audio streams, 8 data producers; messages nested deeper than 32 levels are refused. The whiteboard of a room holds up to 10,000 objects and 20 MB; a change beyond that is refused, and the client tells the person drawing that the others do not see it
- `mediaNodes` entries can set `ca` and `rejectUnauthorized` to validate a media node's TLS certificate; the room-server warns at start for every node without validation. Set one of them for media nodes on other hosts; a later release validates by default
- Security (critical): Room content and moderator rights reachable from other rooms through reconnect ([GHSA-c6p8-h5mq-8rr2](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-c6p8-h5mq-8rr2))
- Security (high): Single malformed messages from a participant stop the room server ([GHSA-pc87-98p7-c92f](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-pc87-98p7-c92f))
- Security (high): Participants can exhaust room-server and media-node resources ([GHSA-x9jq-jf88-8vv2](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-x9jq-jf88-8vv2))
- Security (medium): Participants can disrupt other participants of a meeting through unvalidated input ([GHSA-h3qc-88p8-8xh7](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-h3qc-88p8-8xh7))
- Security (medium): Room server does not validate the media node's TLS certificate ([GHSA-whxx-hmc3-j8q4](https://github.com/edumeet/edumeet-room-server/security/advisories/GHSA-whxx-hmc3-j8q4))
- The `CONFIG_FILE` environment variable now selects the configuration for everything. Before, only the validation and the live reload read that file, while the listen port, TLS and media nodes still came from `config/config.json`. Deployments that don't set it are unchanged
- TURN is optional for a media node: `turnHostname` and `turnports` can be left out, and a media node without a TURN host or ports sends clients no TURN server. Before, a missing `turnHostname` stopped the server at startup, and an empty `turnports` list sent browsers a TURN entry without addresses, which they reject. Configurations that set both behave as before

### edumeet-client
- A meeting series whose first start is more than two years ahead stays in the meetings table and the upcoming list, with its first start as the next one. The repeat interval and count fields stay within what the management server accepts (interval up to 999, count up to 9999)
- Three dividers can be dragged to share out the room screen: between the videos and the side panels, between the screen shares (also extra videos and the drawing board) and the participant videos, and between the participant list and the chat when both are open. Double-click or Enter puts a divider back to the default, the arrow keys move it (Shift for larger steps), Home and End jump to the limits, and each one is a labelled separator for screen readers. The sizes are kept in the browser's saved settings; until a divider is moved, the layout is as before. Screen shares and participant videos now go side by side or stacked by whichever shows the videos biggest (screen shares count double, with a margin so the layout does not flip near the break-even point), instead of side by side only when the video area was wider than the aspect ratio: on a wide screen with the participant list open, a screen share next to two cameras is now almost twice as big. The headless view has no dividers but follows the new rule, so a recording of a screen share with cameras shows them side by side
- Persian, the first right-to-left language: when it is chosen, the layout is mirrored, including the dividers, pop-out video windows and icons that point a direction, and the right-to-left support is only downloaded then. A language becomes right to left with `direction: 'rtl'` on its entry in the client's language list. Chat messages and names follow the direction of their own text, so a Persian message also reads correctly in a left-to-right interface. Persian is not offered as an invitation language, as the management server has no Persian invitation template; a meeting created from the Persian interface starts with English invitations
- Chinese and Danish use their real language codes (`zh`, `zh-tw` and `da` instead of `zn`, `zn-tw` and `dk`): browsers set to these languages now start in them, dates and times are formatted for them, and the management tables show Chinese texts. A Chinese or Danish choice saved in the browser before goes back to English once and can be chosen again. The page also states its language (`lang`) for screen readers
- A browser set to a regional variant now starts in that language instead of English, for example cs-CZ in Czech, el-GR in Greek, uk-UA in Ukrainian or pt-BR in Portuguese, as long as no language is saved in the browser yet. The join screen and the lobby have a language selector, so a guest can switch before entering
- In end-to-end encrypted rooms, a participant who leaves or is removed always loses the meeting's keys, whatever identity their client used in the encryption group, and a sender never reuses an encryption nonce under the same key
- Stopping browser transcription now also closes its data channel on the room-server. Before, every start and stop left one open until the participant left the meeting. After a reconnect to the room-server or a lost media server, browser transcription is now switched off and can be started again; before, it looked switched on but sent nothing.
- mediasoup-client update 3.26.0

## [4.2-20261109-stable] - 2026-11-09
### general
- Only the management server image is new in this release. The client, room-server and media-node images are those of 4.2-20261026-stable
- Keycloak update 26.8.2, which fixes CVE-2026-117691 (SAML identity broker signature bypass). The image is now pinned to an exact version, as the community `26.4` tag no longer receives fixes

### edumeet-management-server
- Security: fixes GHSA-h8x7-gv3f-57h2 and GHSA-3fww-v6qx-rxq2. Anyone who knew a user's e-mail address could sign in as that user, tenant owners and admins included, in a tenant with sign in through an identity provider. A sign in now always starts with the tenant's own provider settings, which a request can no longer override, and the callback needs an authorization code from the provider. An existing account is linked to a new identity-provider subject by e-mail only when the provider marks the address verified (`email_verified`): with a provider that leaves the claim out, such as Microsoft Entra, a user whose subject changed, or whose account was created another way first, gets an error message instead of the account being linked. A profile without `sub` or `id` is refused. Remove the `dynamic` line from `authentication.oauth.tenant` in configurations copied from the example; the server ignores it now
- A tenant admin can no longer withdraw a setting a super administrator locked on the tenant's defaults, such as end-to-end encryption: the locks themselves are now kept on the server, not only in the management views. The lock on reactions now holds as well
- The first sign in through a tenant's identity provider no longer fails with an error page right after the provider is added, and changes to a provider in the tenant editor, a new client secret for example, apply at once instead of after a restart. All tenants' providers are loaded at startup, not only the first ten
- A tenant provider without a `redirect_uri` now works: the callback address is built from `MGMT_URL` (or `authentication.oauth.defaults.origin`) as `<MGMT_URL>/oauth/tenant/callback`, the address the tenant editor fills in. Before, it was built from the server's own listen address and the sign in failed. An explicit `redirect_uri` still takes precedence, and `MGMT_URL` must be the public address the management server is reached at
- A tenant whose provider configuration is missing or incomplete gets the sign in error page instead of a server error
- A tenant can lower how many server recordings, live streams and transcriptions its rooms may run at the same time, in the tenant editor. The room-server applies it from the release that adds `maxBotJobsPerRoom`. New migration; runs on Postgres and MySQL
- Package upgrades to clear reported security advisories, including a denial of service in the signaling transport (Engine.IO) reachable without authentication

## [4.2-20261026-stable] - 2026-10-26
### general
- Participants without video are either grouped into one box (the default) or shown as a tile each, chosen with the "Group participants without video" switch in the appearance settings. Separate tiles now count towards the number of visible videos like cameras do: a speaker who is not on screen takes the place of the participant who spoke least recently, and a speaker who is already on screen leaves the layout as it is. The client config key `showAudioOnly` is replaced by `groupAudioOnly` (default `true`)
- Headless view for recorders and streamers: a page opened with `?headless=1` joins on its own and shows only the room (no dialogs, buttons, pop-ups or sounds; names stay on the tiles), saves a layout preset that `?headless=0` undoes, and stays on the background instead of reloading when it is refused, kicked or the meeting ends. The room-server treats such a peer as a bot: hidden from the participant list and count, receive-only, never the first-participant admin, not keeping a room open on its own, left out of the vote to end the meeting, and let back in after a long disconnect even when the room is locked. A bot icon in the top bar shows everyone how many bots are in the room and who they are; a moderator can open it and remove one bot or all of them. Every client now writes `data-edumeet-state`, `data-edumeet-connection` and `data-edumeet-reason` on the document for debugging. The client and the room-server should be upgraded together; with only one side upgraded a bot is an ordinary participant. A room with a bot in it stays on the media node instead of switching to peer-to-peer media, so what a bot receives does not change as people arrive and leave. New Prometheus gauge `edumeet_bots`; `edumeet_peers` counts participants only
- Bot access tokens per tenant. A tenant setting decides who may join as a bot: nobody (the default), only bots with an access token, or all bots. Tokens are created in the tenant editor with a label and the IP addresses or ranges the bot may connect from; the token is shown once, hashed in the browser and only the hash is stored. A bot presents its token in the URL fragment and the client sends it in the socket handshake body, so it is in no access log. A verified bot skips the lobby of a locked room and needs no meeting token; a bot whose token does not verify is refused, and a bot is refused until at least one participant is in the room. The management server must be upgraded first: a room-server that cannot reach the verification service refuses every bot in a tenant, and the client's tenant editor sends the new setting, which an older management server rejects. New migration; runs on Postgres and MySQL
- Bots in breakout rooms: a headless page opened with `?session=<breakout session id>` is placed in that breakout room by the room-server, even while the breakout room is still empty, and is ended when the breakout room is closed rather than moved back to the main room. One page per session records the main room and breakout rooms at the same time. The bot icon in the top bar counts the bots in the session the viewer is in
- Server-side recording, streaming and transcription, done by an outside service. A tenant configures a provider in the tenant editor (the kinds of job it offers, the bot access token, the provider's https API address and the API key it issued, stored encrypted with a new `bots.encryptionKey` in the management server config); the provider runs one bot per session, which does every job of that provider there, switching a kind of work on and off as moderators start and stop it, and leaves with its last job; moderators then get "Start server recording", "Start live stream" and "Start server transcription" in the More menu, confirmed in a dialog naming the provider and, in an end-to-end encrypted room, what it will be able to see. Everyone in the room sees a running job in the top bar, a blinking red dot for a recording and its own icon for a stream or a transcription; a moderator sees a row per job in the bot menu and stops it there, which asks the provider to finish properly instead of cutting its browser off. A session runs one job of each kind. Jobs survive a room-server restart: the provider is not told to stop, its browser rejoins, and the room-server asks the provider which jobs that bot runs and picks them up again. Only a signed-in moderator can start a job, and only in a room claimed in the management (in an unclaimed room the first participant is a moderator, so the room server does not offer providers there): the start call carries the people to notify, the room owners and the starting moderator, and the tenant's language, a new setting in the tenant editor that is also the starting language of a new meeting invitation; the provider sends the notice when the recording is ready. Every job also carries the main room's session id, so a provider can put the recordings of a meeting and its breakout rooms into one notice. The bot of a transcription-only provider receives audio only. A bot page reports itself as running while it is in the meeting, so a provider whose browser only records needs no code for edumeet; one that reports running itself takes that over. Providers are read once per room, so changes apply to the next room. Where client monitoring samples are collected, a bot now sends its own, marked as a bot's, so what a recorder received can be seen alongside what the participants sent. Without a configured provider nothing changes anywhere, and a bot started by hand works as before. The management server must be upgraded first. New migration; runs on Postgres and MySQL. The contract a provider implements is documented in BOT-PROVIDER-API.md, and what a bot's browser has to do in BOTS.md
- mediasoup update 3.30.1, which switches to a lower quality SVC layer when a higher one stops arriving, measures packet arrival times more precisely for jitter, round trip time and bandwidth estimation, spaces retransmissions out in time, and fixes unbounded memory growth on data channels while a stream reset is pending. A consuming participant's reported packet loss now counts only the loss on the way to that participant, instead of also counting what the sender lost on its way in
- Docker images are built on Debian 13 (`node:24-trixie-slim`) instead of Debian 12. On a build host with Linux kernel 7 (Ubuntu 26.04, for example) mediasoup downloads a prebuilt worker that needs glibc 2.38, which Debian 12 does not have, so the room-server and media-node images failed to build there
- Rooms can be set to admit scheduled meetings only. Every meeting has a meeting token, the invitation link carries it, and anyone arriving without it, the room owner included, is asked for it on the join screen. The first participant binds the room to their meeting until the room empties again
- End to end encryption of audio and video for rooms that opt in, per tenant or per room. Keys are agreed with MLS (RFC 9420), one group per room, breakout rooms included, so a membership change costs one commit to the room rather than one key per pair of participants. Media nodes forward frames they cannot read. Verified across Chrome, Edge, Firefox and Safari; the room server must be upgraded before or together with the client
- In an encrypted room, transcripts sent to the other participants are encrypted under the same keys. Client monitoring samples, where the operator has configured them, are sent to the media node as in any other room; display names in them can be masked with the client setting `obfuscateDisplayName`, and a media node learns the tenant and the room only when the room server's `clientMonitoring.roomInfo` is on. See E2EE.md for what is and is not covered
- Signing in through a tenant's identity provider now hands the token only to the site that started the sign in, and the tokens no longer appear in the sign in URLs. The client and the management server must be upgraded together
- Access rules are applied again at every token refresh of an SSO user, so a blocked user who stays signed in is signed out within one token lifetime, and a session lasts about `authSessionMaxDays` (30 by default) before a new sign in. Sessions from before the upgrade end at their next refresh
- The docker proxy template no longer writes sign out requests to its access log, and carries a commented HSTS header to enable for production deployments with valid certificates
- **Breaking:** coturn update 4.18.0. coturn 4.18 rejects the `--no-dtls` flag and does not start, so a deployment with its own compose file must remove `--no-dtls` and `--no-cli` from the turn service before moving to 4.18 (the compose files shipped here already do). Unpinned `coturn/coturn` images pull 4.18 since 2026-09-08 and are affected too. DTLS and the CLI have been off by default since coturn 4.17, so removing the flags changes nothing in behaviour
- Fixed TURN refusing to relay to its own host, which left participants who can only connect through TURN (for example behind a firewall that allows nothing but TCP 443) without audio or video on a media node that runs coturn next to it. With `--external-ip=<public ip>` and `--listening-ip=0.0.0.0`, coturn maps the public address to its relay address `0.0.0.0` and rewrites every peer address equal to the public address to `0.0.0.0`, which it then rejects: the permission request for the media node gets 403 Forbidden IP and coturn logs nothing. This affects every coturn version, not only 4.18. It also blocked file sharing between two participants who both relay through the same coturn, while file sharing with a participant elsewhere was never affected, as that peer address is not the coturn host's
- To avoid it when coturn listens on `0.0.0.0`, pass the external address twice: `--external-ip=<public ip>/<interface ip>` maps the public address to the host's own interface address, so a peer on that address is reached directly, and the plain `--external-ip=<public ip>` keeps the public address in the relay candidates given to clients. The interface address is the address of the interface with the default route, which is the public address itself on a host without NAT and the private one behind NAT. Installs whose `LISTEN_IP` is the real interface address, as set by `run-me-first.sh` in edumeet-docker, are not affected

### edumeet-client
- The "Visible participants" slider accepts any value, follows a room limit that changes while the settings are open, and says that the number includes you; before, the room default landed between two marks and the first touch changed it
- mediasoup-client update 3.25.3, which fixes sending failing on recent Chrome with "Attempted to stop a mandatory extension" (audio and video were overwriting each other's RTP header extensions), brings Safari simulcast in line with Chrome, and cleans up properly when starting to send fails instead of leaving a track running
- client-monitor-js update 4.9.1, which keeps monitoring live tracks through a missing stats round and quiets its detectors once a track has ended
- Client monitoring samples no longer say which tenant and room they belong to; the media node gets that from the room server
- Fixed Safari playing no audio from the others for the whole meeting after being admitted from the lobby. Leaving the lobby stopped the camera and microphone before the room started them again, and Safari only plays sound without a click while the page is using the camera or microphone. The lobby now hands its camera and microphone to the room as the join screen does, and when a browser still blocks the sound a banner asks for a click and the sound starts with it. Once a participant has spoken, their audio stays ready while they are muted, so the click is asked for at most once per speaker rather than every time they unmute
- The lobby preview follows the microphone and camera choice from the join screen (and `askForMediaOnJoin`) instead of always turning both on
- The camera and microphone of the join screen or the lobby preview no longer stay on for the whole meeting when the room does not take them over: when the participant's role may not share audio or video, when the browser is still asking for access at the moment the participant is let in, or when joining fails. A preview the browser grants after it was closed or replaced is turned off at once
- Added a "Meetings only" setting to the room settings dialog and to the rooms table in the management UI; the meetings table shows each meeting's token
- The join screen reads the meeting token from the room link and, after a refusal, shows a field to type it in
- The upcoming meetings dialog opens a meetings-only room with its token
- Encrypted rooms join an MLS group on arrival, commit departures from within the group, and derive every sender's frame key locally following RFC 9605; a sender delays its own new key briefly so that receivers never miss frames at an epoch change
- The participant list flags a peer whose signature key changes during a call, and a participant that cannot join or catch up with the group leaves the room with an explanation rather than staying unable to decrypt anyone
- In an encrypted room, transcripts are sealed before they leave the browser and a transcript that arrives unencrypted is dropped. The README notes that the browser's speech recognition itself sends audio to the browser vendor's service
- The lobby list a participant sees after being admitted is the current one; peers let in together no longer see each other as still waiting
- The quality window (Q key) shows the client monitor's score per track and for the client as a whole, with the reasons behind it. Outside it the client stays quiet: the top bar only marks problems on the user's own side that they can act on, such as a saturated upload or a device out of processing power, and the participant list only marks a peer from whom no audio or video is arriving. Other people's degraded media is never shown as a warning
- A connection check dialog, opened from the participant list or from a top bar indicator when media is not getting through, walks the steps of connecting and names the first one that fails
- Fixed sign in handing the access token to any page that opened the sign in tab, and carrying the tokens in the URL, where they could end up in proxy logs and browser history. Sign in now tells the management server which site it was started from, the token is delivered only to that site, and the URL carries a single use code instead. Requires the matching management server
- The sign in tab opens as soon as Login is clicked, before the tenant is looked up, so a slow lookup no longer gets the tab blocked, and the user is told when the browser blocks it anyway
- A token refresh the server refuses signs the user out with a notice. In a call or in the lobby they keep the permissions they joined with until they leave the room. A refresh that fails for network reasons is retried before the token expires, and a refresh answer that arrives after the user signed in or out again is ignored
- The client monitor config key is now spelled `clientMonitor`; a config still using the old `clientMontitor` spelling is ignored and the defaults apply. Sending samples to the media node is off unless `samplingPeriodInMs` is set, and `obfuscateDisplayName` masks names in the samples

### edumeet-room-server
- Managed rooms marked meetings only admit only participants who present a token of one of the room's meetings. The check runs before the lobby and before owner permissions, and switching the setting takes effect for newcomers immediately without affecting participants already in the room
- Client monitoring samples are no longer handed to participants who join after the sender; the data channel only goes to the media node
- New `clientMonitoring` setting. With `roomInfo` on, the room server tells every media node a room uses the tenant host and the room name, so stored client monitoring samples are filed per tenant and room; `obfuscateRoomName` sends the room's session id instead of its name. Off by default, in which case a media node knows a room only by its random session id
- Serves the MLS group of each encrypted room: admits joiners one at a time, orders commits by epoch, holds the group information newcomers join from, and relays it all without being able to read a key
- The list of peers waiting in the lobby is sent only to participants in the room, so a peer admitted from the lobby never carries a stale list in with it
- Screen shares are marked as discontinuous, so a share of a still screen that stops sending frames for a few seconds is no longer scored as a broken stream. mediasoup-client 3.25 stopped passing this on from the browser, so the room server sets it now

### edumeet-media-node
- The mediasoup worker binary is installed again. The repository moved to Yarn 4.18, which no longer runs install scripts of dependencies by default, so builds since then produced an image whose media node cannot start a worker at all
- A media node on mediasoup 3.30 accepts media piped from a node still on an older version. The older node announces the `toffset` header extension, which mediasoup removed in 3.28, and the newer node refused the whole stream, so during a rolling upgrade participants on upgraded nodes did not receive media from participants on nodes not yet upgraded
- Optional storage of client monitoring samples: with `--samplesStorePath` the node writes one JSONL file per client, and with `--samplesUploadUri` it uploads them to S3 compatible or HTTP storage when the client leaves, together with a summary per call and a sample per router. A node started without these flags behaves as before
- Sample ids sent by a client are checked before they become file names or storage keys, so a crafted id cannot write outside the store; a node that stores nothing no longer processes incoming samples at all; files left behind by a crash or restart are uploaded at the next start
- Stored samples are filed under `<tenantFqdn>/<roomId>/<callId>/`, one folder per tenant; samples naming a call other than the one the sender's router serves are dropped; each media node writes its own call summary, so a call spread over several nodes no longer keeps only the last one; a rejoining client no longer overwrites its earlier sample file; the summary carries the observer's issues and scores
- The tenant and room a call is filed under come from the room server and replace whatever a sample claims, so a client cannot choose its folder; a call the room server names no room for is filed under its call id, in `unknown-tenant`

### edumeet-management-server
- New meetingsOnly room setting and a mandatory, unique meetingToken on every meeting, generated on creation and added to existing meetings by migration
- Invitations for meetings in a meetings-only room carry the token in the join link and the calendar location. Switching the room setting re-sends the invitation with the updated link to attendees of meetings that are not over yet
- The sign in callback delivers the token only to a site registered as one of the tenant's domains, and redirects with a single use code instead of the tokens. A sign in started without a valid origin is stopped before the identity provider
- Token refresh checks the tenant's Block and Allow rules against the stored user for SSO users, as at sign in, and refuses a session older than `authSessionMaxDays` for everyone. Tokens record the time of the original sign in, so a token issued by an earlier release is refused at its next refresh

## [4.2-20260828-stable] - 2026-08-28

### general
- mediasoup update 3.26.0
- package upgrades across all components to clear reported security advisories, including a denial of service in the signaling transport reachable without authentication
- Optional end to end encryption of media, off by default and enabled per tenant or per room. Media nodes no longer handle decoded audio and video while it is on. This is a proof of concept and has not been independently audited

### edumeet-client
- mediasoup-client update 3.22.0
- The permissions panel can now load a tenant role into the checkboxes, so a set of peers can be given a role's permissions in one step
- The permissions panel now marks the permissions a moderator cannot grant, and leaves them out of the pending changes list
- Fixed a burst of console errors when joining with a role that is not allowed to share audio or video
- The client no longer tries to start media that the current role cannot send
- Screen audio is no longer captured when the role can share the screen but not audio
- Failed signaling requests now report the actual cause instead of an unrelated error
- Package upgrades: MUI 9, MUI date pickers 9, Vite 8, react-intl 10, marked 18 and webtorrent 3
- Fixed layouts broken by the MUI 9 upgrade: the audio gain slider, drawing menu pickers and permissions dialog stacked in the wrong direction
- Fixed chat message headers rendering at the wrong text size
- Fixed drawing toolbar and management sidebar icons showing the wrong symbol
- Fixed inline formatting being lost inside markdown links in chat messages
- Fixed file sharing not finding a shared file after a media server change
- Fixed the tenant rules editor not preselecting the saved group, and listing groups from other tenants
- Fixed the negate column in the rules list always appearing empty
- The rule parameter field now offers the attributes a login actually carries
- The tenant is now preselected when adding a rule and can no longer be left empty
- Rules now separate what a rule does from what it matches: an access rule is a Block or an Allow, chosen directly, instead of a negate checkbox that inverted the condition
- The negate checkbox is gone and negated conditions are no longer offered; a block rule and an allow rule express the same intent correctly. Rules that already use one keep working and still read correctly
- The rules list shows the rule type and its condition as readable phrases
- Added an info button to the rule dialog explaining how access and grant rules work
- Added the "matches anyone" comparison, which is how a tenant states its default as a visible rule instead of it being implied
- Added a control in the participant list to stop receiving the other participants' cameras, which saves bandwidth on a slow connection. Screen shares and audio keep arriving, the choice affects only your own client and lasts until you leave the meeting
- A top bar icon appears while camera reception is off, and starts it again when clicked
- The moderator actions that apply to everyone in the room now ask for confirmation before they run
- Stop all video now also stops a participant's extra video, which previously could not be stopped by a moderator at all
- Fixed the moderator buttons disabling one another while any one of them was running
- The screen is now kept awake during a meeting, so a device left idle no longer locks itself and interrupts audio and video
- Local recordings are now saved in the most compatible format the browser can produce, and the file name extension always matches what was actually recorded
- Added a setting to choose the recording format manually, offering only the formats the browser supports
- Recording files are now named after the room and the time the recording started
- Recordings are now repackaged while they are saved, so players show the correct length and seeking through the video works; previously neither did
- Recording no longer holds the whole file in memory on Firefox and Safari, and is written to disk while it runs
- Fixed the last seconds of a recording being discarded when it was stopped
- A recording interrupted by a crash or a closed tab can now be saved the next time the client is opened, from the room or the landing page
- Recording continues into a second file when the browser runs low on storage, instead of stopping
- Recording problems are now reported instead of failing silently
- While a recording is being written to disk, the top bar shows that it is saving and how far it has got
- Starting a recording is refused while an earlier recording is still waiting to be saved, so it cannot be lost
- A second tab no longer offers to save a recording that is still running in another tab
- The recording format settings are locked while a recording is running
- Recording is no longer offered on mobile browsers, which cannot capture a screen
- Fixed a recording becoming unplayable when the window was resized while it ran
- Fixed cancelling the leave confirmation stopping the recording
- The recording bitrate had no effect and is now applied
- Participants can now send private messages to each other. A private conversation is started from the participant list and opens as its own thread in the chat panel, next to the room chat
- Closing a private conversation hides it and keeps its messages, so reopening it, or receiving a new message in it, shows the conversation as it was
- The chat button now also counts unread private messages
- A private conversation can also be started from someone's message in the room chat, for as long as they are still in the meeting
- Receiving a private message plays the same notification sound as a message in the room chat
- The chat panel names the conversation you are reading, and shows the breakout room's name while you are in one
- A chat message that cannot be sent is now reported, and the text stays in the input instead of being discarded
- Display names and chat messages are limited in length in the input fields
- The chat input no longer takes part in the browser's form autofill, which could cover the conversation with unrelated suggestions and stored typed messages in the browser's own history
- Media is encrypted in the browser before it reaches the network when end to end encryption is on, using the WebRTC encoded transform with AES-GCM in a worker
- A room that requires end to end encryption refuses a browser that cannot support it, and removes a browser that accepts the transform but does not encrypt, rather than letting it send unprotected media
- A shield in the top bar shows whether encryption has been confirmed for the room, and the participant list flags a peer whose identity key changes during a call
- End to end encryption can be set as a tenant default, with an optional lock, and per room from the management views

### edumeet-room-server
- Private messages between participants are delivered to the recipient only, are never stored on the server, and reach a participant who has moved to a breakout room
- Private messages follow the room chat: they need the same permission and are unavailable when chat is turned off for the room
- Chat messages and display names are now checked and limited in length. A malformed value sent by a modified client could previously break the display for everyone in the room
- A participant who joins without a usable name is now shown as a guest instead of appearing nameless
- Rooms carry an end to end encryption setting, resolved from the room, the tenant default and the server configuration, and reported to clients on join and while they wait in the lobby
- Relays the end to end encryption key exchange between peers without being able to read it

### edumeet-media-node
- Fixed the unit test suite, which could not load three of its test files and so skipped the worker startup and router selection tests

### edumeet-management-server
- Group membership is no longer granted across tenant boundaries
- A group or role grant that fails is now reported in the log instead of being silently dropped, and no longer affects the login that triggered it
- Fixed a rule with a misspelled parameter blocking every login for the tenant when negated
- Fixed the selected tenant being ignored when a super admin creates a rule
- Rules that can never match are now reported in the log
- A login refused by a rule now reports a permission error instead of a server error
- Access rules are now applied at every sign in, not only when the account is first created, so access can be withdrawn without deleting the user
- Allow rules now combine as expected: listing two domains admits both, where previously a second allow rule blocked everyone
- Block rules and allow rules are separate types that compose correctly, where a single type with a negate flag did not: two allow-list rules used to cancel out and refuse everybody
- An allow rule that cannot be evaluated no longer locks out the tenant
- Existing rules are converted automatically on upgrade; see the Rules section of the management server readme for what changes
- Administrators are never refused by an access rule: the super admin and the admins and owners of a tenant can always sign in, so a rule cannot lock them out of the settings that define it
- A tenant states its default as a visible rule rather than having it implied: a tenant is open unless it holds a block rule with the "matches anyone" comparison. Existing allow lists gain that rule automatically on upgrade, so they keep restricting exactly as before
- The most specific matching rule decides, with block winning a tie, so a block rule can have exceptions: blocking a whole provider while admitting one named address from it now works
- Fixed the user groups and group roles lists showing entries from other tenants
- Role permissions and room owners are no longer readable across tenant boundaries
- Tenants carry an end to end encryption default with an optional lock, and a room can override it unless the tenant lock is set

## [4.2-20260703-stable] - 2026-07-03

### general
- mediasoup update 3.20.1

### edumeet-client
- fix for Performance Issue: All Participant Videos Consumed Regardless of Visibility #314

## [4.2-20260619-stable] - 2026-06-19

### general
- Federated webinars: 1.0 final release (validated at scale; see WEBINAR.md)

### edumeet-client
- Fixed the MeetingsDialog date display
- Fixed a too-short room-server request timeout that caused duplicate join attempts

### edumeet-room-server
- Fixed duplicate producers for the same stream when a client retries
- Fixed pipe-transport promise creation/cleanup (pipe-transport leak)

## [4.2-20260605-stable] - 2026-06-05
### general
- package upgrades (mainly react-router and axios )
  - React Router vulnerable to DoS via unbounded path expansion in __manifest endpoint 
  - React Router's vendored turbo-stream v2 allows arbitrary constructor invocation via TYPE_ERROR deserialization leading to Unauth RCE #95
  - CVE-2026-40175: Axios has Unrestricted Cloud Metadata Exfiltration via Header Injection Chain
  - CVE-2025-62718: Axios has a NO_PROXY Hostname Normalization Bypass Leads to SSRF
  - CVE-2026-29792: Feathers has an OAuth Callback Account Takeover issue
## [4.2-20260529-stable] - 2026-05-29
### general
- package upgrades
### edumeet-room-server
- fix for mgmt reconnection logic in (ilde)
- Fix unhandled promise rejection in Router.pipeToRouter
## [4.2-20260518-stable] - 2026-05-18
### general
- package upgrades
### edumeet-client
- Nginx upgraded to version 1.31.0
- Add lang selector to admin
### edumeet-room-server
- Mediasoup update
- #73 Add planned meetings and calendar invites.
- Guard against flapping media nodes
- Per-tenant media-node region binding
### edumeet-media-node 
- Fix vulns by removing unsed observerrtc
### edumeet-management-server
- Add password rate limiting for protecting against brute force attacks

## [4.2-20260423-stable] - 2026-04-23
### general
- package upgrades
- Federated webinars: beta (live presenter promotion / on-the-fly permissions)

### edumeet-client
- updated translations
- added fix for mgmt-admin typechecking (role permission assigment)
- added feature to give and take permissions on the fly

### edumeet-room-server
- added feature to give and take permissions on the fly
 
## [4.2-20260417-stable] - 2026-04-17

### edumeet-management-server
- updated dompurify dependency

### edumeet-client
- updated dompurify dependency
- updated translations
- mediasoup fix

## [4.2-20260413-stable] - 2026-04-13
### edumeet-management-server
- Fixed type issue with MariaDB backend
- Fix vulns

### edumeet-client
- Remove server query on each dropdown click - LandingPage
- Filter managed room list on landingPage

## [4.2-20260410-stable] - 2026-04-10
### general for all components
- package manager for building is now yarn 4
### edumeet-client
- Remove unused dependencies
- Update react material table to use locales
- Supported browsers update
- Added temporary fix for mediasoup bug

### edumeet-management-server
- Added field for hiding user details for non admin users, can be anbled or disable on each tenant
### edumeet-room-server
- Fixed router bug (listeners were giving out warnings)
- Fixed memory leak on sessionIdChange listener
- minor fixes

### edumeet-media-node
- improve stats
- improve layer handling 

### edumeet-common
- moved p2p repo into edumeet project repo

## [4.2-20260327-stable] - 2026-03-27
### general
- Updated translations
- Updated mediasoup to version 3.19.19

## [4.2-20260320-stable] - 2026-03-20
### general
- package upgrade on components
### edumeet-client
#### Fixed
- race condition fixed for #292 [BUG] Leaving a room logs the user out
#### Added
- #295 Merge my rooms from Florian

## [4.2-20260312-stable] - 2026-03-12
### edumeet-client
- added client reconnect feature
### edumeet-server
- added client reconnect feature

## [4.2-20260227-stable] - 2026-02-27
### edumeet-room-server
- Fixed type validation for mgmt server output(in case of mariadb backend)
## [4.2-20260220-stable] - 2026-02-20
### edumeet-docker
- Added new logging variable to room server entrypoint, and .env file. (SERVER_DEBUG_LEVEL)

## [4.2-20260213-stable] - 2026-02-13
### general
- Package upgrade
### edumeet-client
- Fix mgmt bug with sql cluster (rolePermissions have different id(s) in a cluster)
### edumeet-room-server
- Added new metrics for media-nodes in prometheus

## [4.2-20260203-stable] - 2026-02-03
### edumeet-room-server
#### Fixed
- mediasoup upgrade (logs flooding our nodes)
### edumeet-media-node
#### Fixed
- mediasoup upgrade (logs flooding our nodes)

### edumeet-docker
#### Added
- Added a bittorrent tracker to edumeet dockerhub for file shareing

## [4.2-20260202-stable] - 2026-02-02 
### edumeet-client
#### Fixed
- package upgrades (fabric.js, feather.js, MUI)
### edumeet-managment-server
#### Fixed
- issue with permission types when using mariadb cluster is now fixed
- package upgrades

## [4.2-20260130-stable] - 2026-01-30 
### edumeet-media-node
#### Fixed
- Upgraded dependencies
- Draining timeout should not exit process (#51)

### edumeet-management-server
#### Fixed
- Mariadb-operator returned roles as string instead of object (added checks to handle it)
- Upgraded dependencies

### edumeet-room-server
#### Added
- Initaial prometheus exporter with basic data (all room count, all peer count and detailed room data (roomId+medianodeusage/peercount))
- Added live config reload for prometheus config
- #120 Astagor fix breakout rooms
#### Fixed
- Updated dependencies 
- Fix unmanaged room permissions (#121)

### edumeet-client
#### Fixed
- Updated dependencies
- #276 Change default value for max active videos from 0 to 12 when creating new rooms via mgmt interface
- Fix video size in new window
- Added chooser to apply effects for extra video
- Fix locale bug (after exiting a meeting)
- Fix extra video rendered black on change

### edumeet-docker
#### Fixed
- Since the version 4.2 contianers run as edumeet user there were permission bugs with volume mounts (owned by root)

## [4.2-20260109-stable] - 2026-01-09

### general
- Federated webinars: alpha (distributed multi-node foundation + roles / view-only default role)

### edumeet-client

#### Added
- New UI theming options under `config.theme`, including:
	- `backgroundImage`
	- App bar color controls: `appBarTextColor`, `appBarIconColor`
	- Pre-call UI color controls: `precallTitleColor`, `precallTitleTextColor`, `precallTitleIconColor`
- Support for overriding Material UI theme parameters via `config.theme`
  (e.g. `palette.primary.main`)
- New configuration option `keepRoomNameOnLeave` to retain the room name in the URL after leaving
- Additional UI and behavior configuration flags (QR code, countdown timer, info tooltip, reactions)

#### Changed
- Configuration structure clarified:
	- UI/branding options are consistently grouped under `config.theme`
	- Audio presets are clearly separated from global audio defaults
- Screen sharing configuration key renamed:
	- `screenResolution` → `screenSharingResolution`
- Default webcam framerate increased to 30 FPS
- Expanded and fully commented example configuration (`config.example.js`)

#### Fixed
- Inconsistent defaults between runtime config and documentation
- Missing documentation for `audioPresets` sub-fields
- Incorrect placement of theme-related configuration options in documentation


### edumeet-management-server

#### Added
- Tenant defaults support.
- New database migrations to support reactions and tenant defaults handling.
- Logout helpers for OAuth-based authentication flows.
- Additional request validation hooks (tenant/role ownership, non-empty names).

#### Changed
- Simplified defaults schema by removing managed (`*Managed`) fields.
- Defaults service now supports safe preview (`get` / `find`) access.
- Authorization and tenant isolation hardening across services and hooks.
- ESLint modernization and dependency/toolchain updates.

#### Fixed
- Dynamic tenant handling edge cases.
- Schema inconsistencies related to defaults and permissions.


### edumeet-room-server

#### Changed
- Improved integration with management service defaults:
	- Room-server now falls back to tenant defaults when no room record exists.
	- Default room feature flags and branding are applied consistently.
- Docker base image upgraded to Node.js 24.
- Dependency updates (including `mediasoup` and `edumeet-common`).

#### Fixed
- Minor TypeScript and linting issues.
- Improved robustness when resolving room defaults.


### edumeet-media-node

#### Changed
- Docker base image upgraded to Node.js 24.
- Dependency upgrades:
	- `mediasoup` 3.19.x
	- `edumeet-common` 0.6.4
	- `socket.io` 4.8.x
- Improved structured error logging for media production paths.

#### Fixed
- Better diagnostics when producer or data producer creation fails.
- General stability improvements following dependency upgrades.




## [4.1-20251007-stable] - 2025-10-07

### Added
### Changed
### Fixed
- HTML title did not update from app config.
- if mic is muted the feedback will turn to grey color.
- mgmt-server dynamic tenant handling fix!

## [4.1-20250930-stable] - 2025-09-30

### Added
### Changed
### Fixed
- edumeet-management-server is now running with yarn start

## [4.1-20250926-stable] - 2025-09-26
Package updates (mainly mediasoup)

### Added
### Changed
### Fixed
- device change bug


## [4.1-20250811-stable] - 2025-08-11

### Added
### Changed
- google font link is no longer included in the index html file
### Fixed
- Bug fixed with multiple camera device change, caused by browser parameter change.
  
## [4.1-20250805-stable] - 2025-08-05

### Added
### Changed
- Shared files (webtorrents) can now be removed by the user(who uploaded), and stopped/removed on remote peers (after/while downloading).
### Fixed
- after removing torrent seeding was not stopped correctly. (on moderator actions)
  
## [4.1-20250728-stable] - 2025-07-28

### Added
- add file sharing limit large files  (default 100MB) for file sharing
### Changed
- type fix for webtorrent, and reworked status handling 
### Fixed
- webtorrent tracker was not configurable (for now it can be a part of the default config (-> should be part of the mgmt service later) )
- management UI fixes (role permissions were broken, owner was not listing properly)
- client UI Lobby peers were duplicated if the owner joined later
- fix avatar image empty state
- fix push to talk
- raise hand mobile view
  
## [4.1-20250718-stable] - 2025-07-18

### Added
- Draw on meet feature (Whiteboard)
- Video background from local image feature
### Changed
- database can now be configured with mysql for mgmt service backend
### Fixed
- Fix management UI - query limit was set to 10 so userquery for admins did not work correctly
- Fix login button on the room chooser UI (message listener was not started)
- Fix for edumeet client drag and drop bug in the volume slider (edumeet-client issue  255)


## [4.1-20250513-stable] - 2025-05-13

### Added
- Drag and drop functionality for breakout rooms
- Users can upload room backgrounds for local usage (TODO update it to work with video background)
- Added option to add rules to mgmt service (user creation can be blocked by conditions, user can gain permissions (Tenant admin/owner, group membership))
- Added name parameter for mgmt-service (Previously it was not stored. Depending on the Oauth source it can differ: name, nickname, displayName ... fallback is email)
- Added session end url for mgmt-service (Previously it was not stored. Currently not in use, but can be used to log out from the OIDC provider session, and not just logout from edumeet)
- Added new translations for new and old components in the edumeet-client
### Changed
- edumeet-docker got an update for certificate re-generation
### Fixed
- Fix management UI - minor bug fixes (in some cases id parameter was used instead of tenantId ).
- Fix management backend bugs.
- Some labels were mixed up



## [4.1-20250218-stable] - 2025-02-18
The mangemenet client has been integrated into the edumeet-client.
### Added
- Audio feedback on join dialog
- Countdown timer is feature is now added, but disabled by default
- Management interface is now part of the client
- Tooltip text option with (text,description and link parameters)
- ObserveRTC stats
### Changed
- Removed mgmt-client.
- QR code is now disabled by default but can be enabled
### Fixed
- Media node can now listen on 2 interfaces 
- Fixed blur bug with multiple camera devices
- Fix management UI - hide parameters that cannot be assigned (at creation).
- Fix management backend bugs (rooms are now only shown to the owners, groups and roles can be created by normal users too).

## [4.0-20241016-stable] - 2024-10-16
Generic bug fixes
 
### Added
- Impressum url can be added (in app config impressumUrl :  path/url) 
- p2p can be disabled (in app config p2penabled : true/false )
### Changed
### Fixed


## [4.0-20240919-stable] - 2024-09-19
Generic bug fixes
 
### Added
### Changed
### Fixed
- packages are upgraded

## [4.0-20240823-stable] - 2024-08-23
Generic bug fixes
 
### Added
### Changed
### Fixed
- Management server callback is now fixed

## [4.0-20240819-stable] - 2024-08-19
Generic bug fixes
 
### Added
- QR code is now displayed on the room dialog
### Changed
- TURN ports and protocols are now configurable in the room-server config
### Fixed
- translations are updated

## [4.0-20240730-stable] - 2024-07-30
Generic bug fixes
 
### Added
### Changed
### Fixed
- XSS vulnerability fixed in the mgmt server


## [4.0-20240531-stable] - 2024-05-31
Generic bug fixes
 
### Added
### Changed
### Fixed
- Edumeet hardcoded text is no longer there.
- When management service is configured logo and background is now loading as expected.
- Fixed the problem of consumers stuck in a loading state.
- Fixed recording after it got slightly broken with the P2P work. Also added support for Firefox and Safari while I was at it.
- Packages are now updated again

## [4.0-20240315-stable] - 2024-03-15
Generic bug fixes
 
### Added
- Spotlight logic
- microphone volume feedback is shown when media is not sent
### Changed
- Layout of screenshare
### Fixed
- P2P mode (codec is not hardcoded, if 2 participants are talking edumeet will use p2p)
- Packages are now updated again


## [4.0-20240308-stable] - 2024-03-08
Generic bug fixes
 
### Added
- P2P mode
### Changed
- Made participant list a bit more compact
- room layout small UI changes 
### Fixed
- media-node communication logic
- Packages are now updated again


## [4.0-20240301-stable] - 2024-03-01 
Generic bug fixes + minify size of images
 
### Added

### Changed
- Extended metric for media node
### Fixed
- Management Client had hardcoded path
- Management Client was running in development mode 
- Packages are now updated again


## [4.0-20240229-stable] - 2024-02-29
Generic bug fixes + major config change
 
### Added
- Improved background blur 
- Media node has now metric, load, healt http endpoint
- Turn support
- Made media on join configurable.
- Add support for audio output selection.
### Changed
- Room-server config is simplified.

### Fixed
- Issue, code was not building in production mode because of a bad variable check
- Media node was leaking memory because of mediasoup version bug
- Packages are now updated again

## [4.0-20240202-stable] - 2024-02-02
Generic bug fixes
 
### Added
- new Translations
### Changed

### Fixed
Updated mediasoup  

## [4.0-20240131-stable] - 2024-01-31
Rewritten the the whole codebase from scrach based on EduMEET 3.x .
 
### Added
- New local video recording code (works with Chrome).
- Background blur
- New UI
- Added managmenet service (optional)
 
### Changed
Everything...
EduMEET is now written in TypeScrip and uses Node 18.x 

### Fixed
Every package is now updated to the latest available.
 





