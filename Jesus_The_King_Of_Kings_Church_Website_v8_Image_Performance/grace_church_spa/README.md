# Jesus the King of Kings — Church Website Prototype (Version 6)

A responsive single-page church website built with HTML, CSS and vanilla JavaScript.

## Church details
- Name: Jesus the King of Kings
- Location: Kazinga, Bweyogerere, Uganda

## Start the website
For the most reliable video embeds and browser storage, run the folder through a local web server (for example, VS Code Live Server) rather than opening `index.html` directly with a `file://` address. YouTube can block embedded playback when the page has no HTTP referrer. The splash screen is the first page. Choose **Enter website** to open the public website. The administrator sign-in is available from the splash screen, sidebar and footer.

## Demo administrator login
- Username: `admin`
- Password: `KingOfKingsDemo!`

These are demonstration credentials only. They are stored in the front-end code and are NOT secure. Do not use them on a public/live website.

## What changed in Version 6
- The Messages and Watch pages now render church-uploaded videos inside native HTML5 video players. Visitors stay on the church website; they are not redirected to YouTube for uploaded MP4/WebM files.
- Admin → Video Library accepts a video file upload or a direct MP4/WebM URL. YouTube URLs are optional and supported for links only.
- Uploaded video files are stored in the browser's IndexedDB; their metadata is stored in localStorage. They are available only in the same browser profile/device.
- Admin → Announcements accepts a photo upload or image URL. Admin → Banner Image accepts a local image upload or image URL. Uploaded image blobs are stored in IndexedDB.
- The homepage includes a muted autoplay video preview. It uses the church's newest uploaded recording when available; otherwise it uses a clearly labelled external Uganda church video solely as a player demonstration. This is not the church's own content and is not labelled LIVE.
- The homepage and splash imagery have been changed to African/Ugandan church and worship photography. Remote images require an internet connection; review permissions and licensing before production.
- The sidebar now scrolls independently on short screens so the lower navigation items are not hidden.
- YouTube embeds use the standard YouTube player URL, an HTTP referrer policy, inline playback and muted autoplay for the live player. A fallback link is shown if YouTube refuses to embed the stream.
- The brand mark is now a simple cross; it contains no depiction of Jesus.
- The Daily Bible Verse page now includes multiple-choice Bible quizzes below the verse. Admin can add questions, set four options, select the correct answer, describe a prize/gift, review local entries and mark a winner.
- Giving is displayed in UGX. Admin can configure the church mobile-money phone number, network, payment instructions and one promo code (percentage or fixed UGX discount).
- The giving flow is manual phone-to-phone mobile money: the giver completes the transfer using their phone's own mobile-money menu, then provides a transaction reference for church follow-up. There is no payment gateway, and the site does not collect a PIN or OTP.
- The starter worship photography now uses Ugandan/African church images from Wikimedia Commons. See image credits below.

## Admin dashboard features
- Publish and delete church posts
- Upload church video files (MP4/WebM/OGG), add direct hosted video URLs, or optionally add YouTube video links
- Set the church's YouTube Live URL, title and LIVE / OFFLINE status
- Publish audio sermons using direct audio-file URLs; visitors get an HTML audio player
- Receive prayer-request submissions in the local admin inbox (same browser only)
- Publish the daily Bible verse, reference and reflection
- Create Bible quiz questions, multiple-choice answers, prizes and mark quiz winners
- Configure UGX mobile-money giving details and a promo code
- Add and delete homepage announcements with photo upload or image URL
- Publish church posts with optional photo upload or image URL
- Change the homepage banner with photo upload or image URL
- Content metadata is saved in localStorage; uploaded media files are stored in IndexedDB

## Giving and quiz notes
- The giving page is an instruction and record-reference prototype, not a payment processor. Configure the church's correct collection number and instructions in Admin → Giving Setup before displaying it publicly.
- No PIN, OTP, card number or mobile-money password should ever be entered into this website.
- The website does not independently confirm mobile-money transfers. Church administrators must verify the transaction in the church's own records.
- Promo codes are configured in Admin → Giving Setup. This prototype has one active code at a time.
- Quiz submissions, answer keys and winner flags are stored locally in the browser. Do not use this local-only quiz for a high-stakes or public prize contest until server-side answer validation and entry storage are implemented.

## Image credits
- “AFRICAN COMMUNITY CHURCH.jpg” by JASTINE OKWIR, Wikimedia Commons, CC BY-SA 4.0: https://commons.wikimedia.org/wiki/File:AFRICAN_COMMUNITY_CHURCH.jpg
- “Traditional church choir performance at a community gathering in Uganda.jpg” by Oliver Samson1, Wikimedia Commons, CC BY-SA 4.0: https://commons.wikimedia.org/wiki/File:Traditional_church_choir_performance_at_a_community_gathering_in_Uganda.jpg

## Media setup notes
- **Church recorded videos:** Upload the church's own video file in Admin → Video Library. It will play using the browser's native video player on the Messages and Watch pages. Large files can consume browser storage; for production, upload to managed object storage and save the hosted URL in a database.
- **Live stream:** Start the church broadcast in YouTube Studio, copy the actual live video URL (normally a `youtube.com/watch?v=...` URL), paste it into Admin → Live Broadcast Control and enable LIVE. The player attempts autoplay while muted because browsers commonly block autoplay with sound. Visitors can turn the sound on. The website embeds the stream; it does not broadcast from a camera itself.
- **YouTube restrictions:** Some videos cannot be embedded because of owner settings, age restrictions, copyright restrictions or platform rules. Use the fallback link to open the video on YouTube. Test on a page served over HTTP/HTTPS, not directly from a `file://` address.
- **Practice video:** The homepage uses a public Watoto Church Uganda recording for player testing when no church video has been uploaded. It is external demo content, not an official Jesus the King of Kings message or live stream. Replace it by uploading your church's own recording.
- **Audio sermons:** Host MP3/M4A files and paste their direct file URL under Admin → Audio Ministry.
- **Prayer requests:** Requests submitted in this local prototype are stored only in the visitor's browser; the pastor cannot receive requests from other devices until a backend and database are connected.

## Important prototype limitations
Posts, media metadata, live settings, daily verses, prayer requests, quiz entries and giving transaction references are local to the current browser/device. Uploaded video and image files are stored in that browser's IndexedDB. They do not sync to other visitors, browsers or devices. Clearing browser storage can remove the content. This is not yet a multi-user dynamic website.

Before launch, replace demo authentication with secure server-side login and role permissions, store content and prayer requests in a database, add a backend API and notifications for the pastor, and use managed media storage. Configure access controls and a privacy notice for prayer requests. Do not store real passwords or sensitive data in localStorage.

## Project structure
- `index.html` — SPA shell
- `css/styles.css` — visual design and responsive layouts
- `js/app.js` — routing, page templates, admin tools and local content storage


## Photography and image credits (Version 6 image refresh)
The website uses distinct photographs for the homepage, story, message cards, ministries, and events instead of repeating one image. Images are linked from Wikimedia Commons; review each file page for author and license details and retain attribution when publishing:
- [Traditional church choir performance at a community gathering in Uganda](https://commons.wikimedia.org/wiki/File:Traditional_church_choir_performance_at_a_community_gathering_in_Uganda.jpg) — CC BY-SA 4.0.
- [Adungu choir](https://commons.wikimedia.org/wiki/File:Adungu_choir.jpg) — CC BY-SA 4.0.
- [AFRICAN COMMUNITY CHURCH](https://commons.wikimedia.org/wiki/File:AFRICAN_COMMUNITY_CHURCH.jpg) — CC BY-SA 4.0.
- [Freedom church Kampala](https://commons.wikimedia.org/wiki/File:Freedom_church_kampala.jpg) — CC BY-SA 4.0.
- [AAC Worshippers](https://commons.wikimedia.org/wiki/File:AAC_Worshippers.jpg) — CC BY-SA 2.0.
- [Spiritual wellness](https://commons.wikimedia.org/wiki/File:Spiritual_wellness.jpg) — verify current file-page terms before reuse.
- [A church in the Ghetto](https://commons.wikimedia.org/wiki/File:A_church_in_the_Ghetto.jpg) — CC BY-SA 4.0.
- [Prayer Among Youths](https://commons.wikimedia.org/wiki/File:Prayer_Among_Youths.jpg) — check file page for current license/attribution.
- [Woman Reading the Bible 1](https://commons.wikimedia.org/wiki/File:Woman_Reading_the_Bible_1.jpg) — check file page for current license/attribution.
- [Clergy and faithful in a parish procession, Uganda](https://commons.wikimedia.org/wiki/File:Clergy_and_faithful_in_a_parish_procession,_Uganda.jpg) — CC BY-SA 4.0.
- [Joint Anglican choir from Eastern Uganda](https://commons.wikimedia.org/wiki/File:Joint_Anglican_choir_from_Eastern_Uganda.jpg) — check file page for current license/attribution.

For a production launch, confirm the current license and attribution on every source page, and consider replacing illustrative stock/Commons photos with photographs taken by the church with permission from the people pictured.


## Version 8 image refresh and loading improvements
- Replaced the welcome/splash image with a Ugandan community choir photograph; the homepage hero uses a separate Kampala worship photograph.
- Replaced the admin sign-in image with a different European choir photograph, adding visual variety.
- Updated ministry, sermon, event, and announcement imagery to avoid repeating the same photograph across sections.
- Changed Wikimedia redirect links to direct upload/thumbnail URLs where possible, using smaller source sizes.
- Added image preconnect/preload for the first splash image, lazy loading and async decoding for update images, and lazy loading for embedded video iframes.
- Some photos are Wikimedia Commons images and remain internet-hosted; image delivery speed still depends on the visitor's connection. For the fastest production site, download approved photos, resize/compress them to WebP/AVIF, and serve them from the site's own hosting/CDN.

### Image credits
- Spiritual wellness / worship at UCF Church, Kampala — Nshemeire Addah, CC BY-SA 4.0: https://commons.wikimedia.org/wiki/File:Spiritual_wellness.jpg
- Choir in church — Peter van der Sluijs, CC BY-SA 3.0: https://commons.wikimedia.org/wiki/File:Choir_in_church.jpg
- Traditional church choir performance in Uganda — Oliver Samson, CC BY-SA 4.0: https://commons.wikimedia.org/wiki/File:Traditional_church_choir_performance_at_a_community_gathering_in_Uganda.jpg
- Prayer Among Youths — Tonny Mpagi, CC BY-SA 4.0: https://commons.wikimedia.org/wiki/File:Prayer_Among_Youths.jpg
- Woman Reading the Bible 1 — Tonny Mpagi, CC BY-SA 4.0: https://commons.wikimedia.org/wiki/File:Woman_Reading_the_Bible_1.jpg
