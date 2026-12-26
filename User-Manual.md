# Portal-Download: User Manual

This manual describes version 1.1.0 of the browser extension. Deutsch: [[Benutzerhandbuch]].

**Contents**

1. [Why this exists](#1-why-this-exists)
2. [What it does](#2-what-it-does)
3. [Install](#3-install)
4. [First steps](#4-first-steps)
5. [Daily use](#5-daily-use)
6. [Finding and downloading documents in a portal](#6-finding-and-downloading-documents-in-a-portal)
7. [A portal where it goes wrong](#7-a-portal-where-it-goes-wrong)
8. [Privacy in short](#8-privacy-in-short)
9. [Helping](#9-helping)
10. [Troubleshooting and FAQ](#10-troubleshooting-and-faq)

[Taking part](#taking-part)

## 1. Why this exists

The author says it like this:

> Invoices, notices and statements from many companies no longer come by post or e-mail; they sit in a portal, and I have to fetch them myself. That is an utter bad habit. Every company has its own portal, there is no common procedure, and the only reason I can think of is the belief that this proves delivery. It annoys me enormously. portal-download does not solve the problem; it only makes it bearable for me, and I am not happy with it. The [GitHub discussions](https://github.com/schlingensiepen/portal-download-extension/discussions) are open and read: please post your experience, wishes, suggestions and bugs there.

## 2. What it does

![The side panel with four jobs, from "overdue by 2 days" to "due in 18 days", beside the invoice page of a made-up utility portal](images/screenshot-1-en.png)

The extension shows your due portal downloads in one list in the browser's side panel. The portal opens in a normal tab beside it.

- You see which portal is due, the most urgent first.
- You copy the login with one click.
- The extension finds the documents in the portal page and downloads them one after the other.
- You close the run as succeeded or failed. The next due date follows from that.

It never logs in or types for you; in the portal page it only clicks the download buttons you ticked. It works only when you click.

Three words come up again and again:

- A **job** is one portal with its login and its schedule.
- A **backend** is one source of jobs. There are two kinds:
  - the **local store**: the jobs are kept in this browser only, encrypted. You need no server.
  - a **Portal-Download service**: a small circle of people shares one list of jobs. Somebody in the circle runs the service.
- A **run** is one visit to a portal that you close as succeeded or failed.

You can use the local store, one or more services, or both at once.

The panel is available in English, German, French, Spanish, Portuguese (Brazil and Portugal) and Chinese (simplified and traditional).

## 3. Install

The extension is for Chrome and Edge 121 or newer, and Firefox 140 or newer. There is no version for Safari.

### Firefox

Install it from its page on addons.mozilla.org: <https://addons.mozilla.org/firefox/addon/0ddcaa2ae78346fdb5cc/>. Click *Add to Firefox* there.

To try a newer version before it is on addons.mozilla.org, Firefox can load it for the current session only:

1. Download `portal-download-<version>.zip` from a [release](https://github.com/schlingensiepen/portal-download-extension/releases) and unpack it.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click *Load Temporary Add-on…* and choose the file `manifest.json` in the unpacked folder.

Firefox removes a temporary add-on again when it restarts. If the version from addons.mozilla.org is installed, it is switched off meanwhile, comes back after the restart and keeps its stored data. If not, the temporary one's local store may be gone after the restart. Keep your jobs on a service, or export them first (see [Back up and move jobs](#back-up-and-move-jobs)).

A release may also carry a signed file `portal-download-<version>.xpi`. To install it: download it, open `about:addons`, and in the gear menu choose *Install Add-on From File…*.

### Chrome and Edge

**Why not from the Edge Add-ons store?** Microsoft's registration for new developers is broken at the moment. *Get started* for the Edge program leads back to the Partner Center's home page, and the registration form never appears. Many developers report the same ([#901](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/901), [#905](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/905), [#907](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/907), [#908](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/908), [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/6062521/microsoft-edge-program-get-started-redirects-to-pa)); Microsoft closed the reports without a fix and points to its Partner Center support. As soon as registration works, the extension goes there too.

Load the extension from the ZIP file of a [release](https://github.com/schlingensiepen/portal-download-extension/releases):

1. Download `portal-download-<version>.zip`.
2. Unpack it into a folder that stays. The browser loads the extension from that folder at every start.
3. Open `chrome://extensions` (Edge: `edge://extensions`).
4. Switch on *Developer mode*.
5. Click *Load unpacked* and choose the folder.

The browser reminds you now and then that a developer extension is active. It may also list two manifest keys it does not know; they are for Firefox. Both are harmless.

### From the source

The browser can load the source folder as it is. Nothing has to be built first.

1. Get the source from the [project page](https://github.com/schlingensiepen/portal-download-extension): click *Code*, then *Download ZIP*, and unpack it; or clone the repository with git.
2. **Firefox:** open `about:debugging#/runtime/this-firefox`, click *Load Temporary Add-on…* and choose the file `manifest.json` in the top folder of the source (where `README.md` is, too). Firefox removes it again when it restarts.
3. **Chrome and Edge:** open `chrome://extensions` (Edge: `edge://extensions`), switch on *Developer mode*, click *Load unpacked* and choose the folder. The folder must stay where it is.

### The toolbar button

The toolbar button opens the side panel (Firefox: the sidebar). In Chrome and Edge, pin it first: click the puzzle piece in the toolbar, then the pin beside *Portal-Download*. In Firefox it starts in the Extensions menu: click the puzzle piece, then the gear beside *Portal-Download* and *Pin to Toolbar*.

### Permissions the browser asks for later

The extension asks for some permissions only when they are needed:

- **Access to one address.** The browser asks when you add a service, or the first time you search a portal. The access is for that address only.
- **Downloads.** The browser asks the first time you click *Start downloading*. If you decline, the extension only highlights.

The browser may word one permission as *read your browsing history*. That is its general text. While the panel is open, the extension only follows the address and title of the tab you are looking at, in memory. It neither stores nor sends them.

### Updating

- **Firefox, from addons.mozilla.org:** Firefox updates the extension by itself.
- **Firefox, from the `.xpi` file:** if Firefox does not update it, install the newer file the same way.
- **Firefox, loaded temporarily:** load the newer ZIP the same way, again after every restart.
- **Chrome and Edge:** download the new ZIP file. Replace the content of the folder with it. Then click the reload arrow on the extension's card under `chrome://extensions`.

Your backends and jobs stay.

The extension and a service must speak the same version of the interface. If the versions ever differ, the panel says so; then the extension or the service needs an update. See [section 10](#10-troubleshooting-and-faq).

### Removing

1. For each service: choose it in the backend menu, click **⚙**, then *Remove the service*. This also revokes the extension's access on that service.
2. Export the jobs of the local store, if you want to keep them.
3. Remove the extension on the browser's extension page.

Removing the extension deletes everything it kept in this browser. If you skipped step 1, revoke the device in the service's web application under **My devices**.

## 4. First steps

### The panel at a glance

| Where | What |
|---|---|
| Top, left | **The backend menu.** *All* shows the jobs of every backend in one list. Choosing one backend shows its jobs only. |
| Top, **+** | *Add a service or a local store*. |
| Top, **⚙** | *Manage the chosen backend*. Choose one backend first; under *All* the button is greyed out. |
| Middle | The list of jobs, the most urgent first. Under *All*, each job names its backend. |
| Foot | *Project page*, *Feedback*, the version, and the language menu. Its first entry is *As the browser*. |

### Way 1: keep jobs in this browser (no server)

1. Click the toolbar button. The panel says *No backend yet*.
2. Click *Add a service or a local store*, or **+** at the top.
3. Under *Keep jobs in this browser*, enter a passphrase of at least ten characters, twice.
4. Click *Create the local store*. The backend menu now shows *This browser*.

About the passphrase:

- **A forgotten passphrase cannot be recovered.** The jobs of this browser are then lost, unless you exported them. Export them now and then.
- The extension asks for the passphrase once after every start of the browser.
- The **passphrase** protects the store. A **password** protects an exported file. They are two different things.

Under **⚙** of *This browser* you find *Export the jobs*, *Read a file in*, *Change the passphrase*, *Lock now* and *Delete the local store*.

### Way 2: add a service

Somebody who runs a Portal-Download service gives you an invitation link.

How to set a service up, invite people and back it up is described in [the service's documentation](https://github.com/schlingensiepen/portal-download#documentation). It also says that everybody on a service sees the same jobs and logins. A [manual in German](https://github.com/schlingensiepen/portal-download/blob/main/docs/handbuch.md) covers the same ground.

1. **Make your computer trust the service's certificate first.** Follow the [certificate instructions](https://github.com/schlingensiepen/portal-download/blob/main/docs/install.md#certificates) of the service. Chrome and Edge do not count a certificate that was only accepted on a warning page. If you do not know how, ask the person who runs the service; they give you the certificate file and the steps.
2. Open the invitation link in a tab. The page *Accept the invitation* appears. Leave it as it is; you need not accept anything on that page.
3. Click **+** in the panel, then *Take the invitation from the current tab*.
4. The browser asks whether the extension may access the service's address. Allow it.

The backend menu now shows the service, and the list shows its jobs.

- If you already use the service's web application, open **My devices** there and click **Add to the browser extension** instead of step 2. That link serves once, within the hour.
- The extension gets an access of its own. It shows up among your devices in the service and can be revoked there.
- **On a service, the logins are kept in plain text and are visible to everybody who uses it.**
- Under **⚙** of a service you find *Open the web application*. People, devices, agents and the full backup of a service are managed there.

### Your first job

1. **Choose a backend** in the backend menu, for example *This browser*.
2. **Open the portal's login page** in a tab.
3. **Click *Add the current page as a job*.** The form *New job* opens. The title and the address come from the tab.
4. **Fill in the form** and click *Create*:

   | Field | Meaning |
   |---|---|
   | *Title* | The name in the list. |
   | *Entry page (URL)* | The portal's address. |
   | *Every how many weeks?* | How often the download is due. Four weeks unless you change it. |
   | *After a failure, days* | When to try again after a failed run. Two days unless you change it. |
   | *Username*, *Password* | The portal login. |
   | *Instructions* | A note for yourself: what to file where. |

The job is due today and appears in the list.

*Add the current page as a job* is greyed out under *All*. Choose one backend first.

### Back up and move jobs

Jobs travel as a ZIP file: from the local store to a service, between two services, or to another browser. Choose a backend, then click **⚙**.

**Export the jobs**

- **With a password:** enter a password for the file and click *Download encrypted*. The file is encrypted with AES-256.
- **Without a password:** click *Download without password*. The button then reads *Logins in plain text – really?*. Click it a second time within four seconds; otherwise nothing is written.

The file is named `portal-download-jobs-<date>.zip`. The browser saves it where it saves downloads. It holds every job with its login, its history and the deleted jobs. **Without a password, the logins in it are in plain text.**

The password has 8 to 200 characters: letters A to Z and a to z, digits, punctuation and spaces. Umlauts and other non-ASCII characters are not allowed, nor a space at either end.

**Read a file in**

1. Under *Read a file in*, choose a file from this extension or from any Portal-Download service. Enter its password, if it has one.
2. Click *Show what would change*. Nothing is changed yet.
3. The preview shows three groups: *Taken over, because new*, *Taken over, because the same*, and *Please decide*.
4. For the jobs of the third group, choose per field between *Here* and *In the file*. The newer side is chosen for you; for a due date, the nearer one.
5. Click *Read in*.

No run is lost. Reading in copies. To move jobs, read them in on the other backend and then delete them where they were. If you later read in a file that still holds a job you deleted here, the preview says *Deleted here on …* and leaves it out, unless you choose *bring it back*.

## 5. Daily use

### The due list

Click the toolbar button. The list shows your jobs, the most urgent first. Each job says when it is due, for example *due today*, *due tomorrow*, *due in 5 days* or *overdue by 3 days*.

If you have a local store, the panel first shows the card *Locked* after a start of the browser. Enter the passphrase and click *Unlock*.

### Opening a portal

1. **Click the job** in the list.
2. **Click *Open the portal in a new tab*.** The panel stays beside the portal.

### Copying the login

Click *Copy* beside the username and paste it into the portal. Do the same for the password. *Show* reveals the password; *Hide* hides it again.

You log in yourself, by hand. The extension never does.

### Downloading

Download what you came for. The extension can find and download the documents for you: see [section 6](#6-finding-and-downloading-documents-in-a-portal). You can also download by hand.

### Closing a run

1. Write a note first, if you like (*Note (optional)*).
2. Click *Succeeded* or *Failed*.
3. The button asks *Really?*. Click it again within four seconds.

The panel then says *Closed – due again on …*. After *Succeeded* that is today plus the weeks of the job. After *Failed* it is today plus the retry days. *Next job* returns to the list.

Downloading documents does not close a run. You always close it yourself.

### Changing and deleting a job

*Edit* and *Delete* under a job change or remove it. *Edit* also has the *Next due date*: that is where you move a due date. *Delete* then reads *Really?*; click it again within four seconds.

## 6. Finding and downloading documents in a portal

Once you are logged in to the portal, the extension can find the documents in the page and download them for you.

### Step by step

1. **Log in to the portal** and open the page with the documents, for example the list of invoices.
2. **Click *Find documents on this page*.** The button is in an open job, below *Open the portal in a new tab*; from there the files go into the job's folder. It is also in the list of jobs, for a page that belongs to no job. The first time for a portal, the browser asks whether the extension may access that site. If you decline, nothing is searched.
3. **Look at the list.** The panel lists everything that looks like a document, with a number. Click a name to scroll to it.

   ![The panel's card "Documents on this page": 7 found, the button "Start downloading (7 ticked)", and below it the ticked documents with their numbers and the button "Only this one"](images/docs-found-en.png)

   What is ticked is highlighted in yellow in the page and carries the same number there. Only the ticked documents are highlighted.

   ![The invoice page of a made-up portal: seven invoice links, each framed in yellow with a numbered badge from 1 to 7](images/page-highlighted-en.png)

4. **Choose.** Ticked are the documents that are new and surely downloads. Untick what is no document, and tick what you want as well. *Tick all* ticks every sure one, also those downloaded before, and leaves the doubtful ones alone. *Tick none* takes every tick away.
5. **Click *Start downloading*,** or *Only this one* beside a single document. The first time, the browser asks for the permission to download. The extension then works through the list one document at a time, with a pause of one and a half seconds after each, and shows beside each what happened. *Stop* ends it at once; a download already under way may still finish. Leaving this view stops it too.
6. **More pages:** if the portal spreads its documents over several pages, open the next page and click *Search again*.

*Remove the highlighting* takes the yellow marks off the page. Closing the panel does the same and ends the downloads.

Afterwards, close the run with *Succeeded* or *Failed* as always.

**Only https pages are searched.** The only exception is an `http://` page on this computer (`localhost` and `127.0.0.1`). The same holds for the observation mode in section 7.

### What is found

The panel names the kind of each entry and the reason, such as *Link, probably a file · address*.

| Kind in the panel | What it is | Ticked? |
|---|---|---|
| *File* | A link the page marks for download or gives a document type, or a link whose address ends in a file name: PDF, Word, Excel, OpenDocument, RTF, CSV, TXT, XML, ZIP, TIFF, JPEG, PNG, EML, MSG, P7M or XPS. | Yes. |
| *Link, probably a file*, reason *address* | A link without a file ending whose address looks like a download, such as `…/documentDownload?documentId=…`. A link that ends in `/downloads` is taken as a menu and is not found. | Yes. |
| *Link, probably a file* or *Button*, reason *words or icon* | A link, button or icon whose words or icon say *download*, in any of the panel's languages. | Yes. |
| the same | One that only says *PDF*, *DOC*, *XLS*, *ZIP* or *Export*. | No. |

### What is not ticked

Some entries are listed without a tick, with a note:

- **Documents downloaded from this job before**, with their date: *Downloaded on …*. Tick one to download it again.
- **Doubtful ones:** *Not ticked: it may not be a download. Tick it if it is.* An entry is doubtful when one of these holds:
  - The button sends a form.
  - Its words also name an action, such as *Save as PDF*, *Send* or *Pay now*.
  - Its address path holds the word `archive`, `share`, `send`, `pay` or `sign`.
  - It shows an icon of an action, such as a bin, a pencil or a disk.
  - It only says *PDF*, *DOC*, *XLS*, *ZIP* or *Export*.
- **An address found twice:** *Found twice; ticked only once.*

A *File* is always ticked, unless it was downloaded before or found twice.

### What is never offered

Elements whose words name a destroying action (delete, remove, log out, cancel, revoke, unsubscribe and the like) are never offered. Neither are links whose address path names one (delete, cancel, logout, upload, submit and the like). The panel says how many it left out. A link straight to a file is offered whatever its address says.

### Where the files go

Into the folder `Portal-Download/<job title>` inside the folder your browser saves downloads to (usually *Downloads*). For a page without a job, into `Portal-Download/<site>`. The panel names the folder above the list.

- **`<job title>`** is the job's title, made fit for a folder name. The characters `< > : " / \ | ? *` become a space, several spaces become one, dots and spaces at either end go, and the name is cut to 60 characters. If nothing is left, the folder is named `Portal`.
- **Two jobs with the same title** share one folder. What was downloaded is still remembered for each job by itself.
- **`<site>`** is the site's name as it stands in the address, with `www.` if the address has it, and without a port: `Portal-Download/www.example.com`.
- **The file name** comes from the portal: the name it gives the file, else the end of the address. A name without an ending gets one from the file's type, such as `.pdf`, where the type is a known document type.
- **Equal names:** nothing is overwritten. If a file of that name is there already, the browser adds a number to the name of the new one.

In Chrome and Edge, all documents land in that folder. Firefox differs; see below.

### What the extension remembers

It remembers which documents were downloaded, per job, or per site for pages without a job. This is kept in this browser only, as checksums that name no address and no document. *Forget which documents were downloaded* at the end of the list clears it for the job. The button shows only when the list holds a document downloaded before.

### Links and buttons

- **Links** are downloaded with the browser's download function and your login cookies of the portal.
- **Buttons** are clicked in the page, as you would. The first download from the portal that follows counts as that document. If the button opens a new tab, a download from that tab counts; else the extension downloads the tab's address and closes the tab.

### Differences in Firefox

Firefox lets an extension choose the folder and the name only for a download the extension starts itself, and then takes the name from the address only. So Firefox differs:

- **Buttons:** the document lands in the download folder itself, not in the *Portal-Download* subfolder, under the name Firefox gives it.
- **Links whose address ends in a file name,** such as `…/invoice-march.pdf`: into the subfolder, under that name.
- **Links without a file name in the address,** such as `…/documentDownload?documentId=…` or `download.php?id=…`, on the portal's own site: the extension fetches the document itself, with your normal login cookies of the portal, and saves it into the subfolder under the name the portal gives. If the portal gives no name, the end of the address serves.
- **If that does not work,** Firefox downloads the link. That happens when the portal refuses the extension's request, the portal redirects it to another site, or the file is larger than 200 MB. It also happens when the link itself points to another site. The file is then named after the end of its address. Without a file ending there, it lands in the download folder itself, under a name such as `documentDownload`, without an ending. Give it the ending yourself: if it is a PDF, rename it to `documentDownload.pdf`.
- **In a container tab,** links are not downloaded. The panel says why. Buttons are clicked in the page and work as usual; only a button that opens the document in a new tab without downloading it fails with the same message. Open the portal in a normal tab.
- **In a private window,** Firefox saves links privately, named after the end of their address. The extension does not fetch them itself there. Buttons work as usual.

The panel says it in short above the list: *Links are normally saved into … in your download folder; documents from buttons straight into your download folder.*

### Private windows in Chrome and Edge

The extension runs in a private window (incognito, InPrivate) only if you switched on *Allow in Incognito* (Edge: *Allow in InPrivate*) on its details page (under `chrome://extensions`, *Details*). There, links are not downloaded, and the panel says why. Buttons are clicked in the page and work as usual; only a button that opens the document in a new tab without downloading it fails with the same message. Open the portal in a normal window.

## 7. A portal where it goes wrong

Every portal is built differently. Sometimes the extension misses a document, ticks something that is no document, or a download fails. Please tell us. The rules for what counts as a document can only get better with real portals.

The extension can write the details for you. It watches you download one document and makes a text of what it saw. Nothing is sent. You read the text, and you decide whether to post it.

### The observation mode, step by step

1. **Open the portal page with the document.** In the panel, click *Something missing or wrong? Show me how you download*. The button is below *Find documents on this page* (in an open job, in the list of jobs and on the welcome card) and at the end of a list of found documents, also when the search found nothing.

2. **Read the card *Feedback on this portal*, then click *Start watching*.**

   ![The card "Feedback on this portal": it explains what is watched and what is noted, with the buttons "Start watching" and "Cancel"](images/watch-ask-en.png)

   The browser asks for access to the site and for the downloads permission, unless it has them already. Both are needed. The downloads permission stays afterwards; you can remove it in the browser's extension settings.

3. **Download one document in the page, the way you normally do.** If the button you use is the one the extension missed, click it anyway: that click is what we need to see. Click only what you need on the way, because the text keeps only the last five clicks. The panel counts along: *Clicks noted: 3*.

   Watching ends:
   - at the first download,
   - after two minutes,
   - when you click *Stop and show the text*,
   - or when the tab is closed.

   If you leave the view or close the panel, it ends too, and the notes are gone.

   If the portal only shows the document in a tab and nothing is downloaded, click *Stop and show the text* once it is shown. That text is worth sending too.

4. **Read the text.** It is in English, whatever the panel's language.

   ![The card after watching: "A download started; watching has ended.", the tick "Name the portal", the text in a box, and the buttons "Copy the text", "Open the feedback form" and "Back"](images/watch-text-en.png)

   - Untick *Name the portal* if you want the site's name left out. Do that first, because it makes the text anew.
   - Then read the words in quotes of each click. They are what the link or button says, and may name you or your contract.
   - Delete in the box what is personal: a button reading `"Invoice for Anna Meier"` becomes `"Invoice for"`.

5. **Click *Copy the text*, then *Open the feedback form*.** The form opens on GitHub. Paste the text into the field *The text from the panel (optional)*, not into *What the panel said*. Fill in the other fields as the table below says. Nothing is sent before you post it.

### What is watched, and what the text holds

- **Watched** are the tab that was active when you started, with every part of its page including embedded parts (frames), and the pages it loads. Also a tab opened from it within five seconds after a click; in Chrome that includes a tab you open yourself in that moment.
- **Noted** are only your own clicks, nothing you type.
- **For each click** the text says: what kind of element it was (a link, a button or another element), its words, a few yes-or-no marks such as "opens a new tab", and what the search made of it. Then what followed: a new page, a new tab, and a download as its kind and size only, such as *a PDF of 240 KB*.
- **Nothing else is taken** from the element or the download: not its address, file name, id, class name or script text. Never the content of a text field, a password field or a text area, nor an entry you chose from a list.

The words are what the link or button says. A file name or a name may stand there, if the portal writes one on the link. In the words:

| What stands there | What the text shows |
|---|---|
| any run of digits | `#` |
| an e-mail address | `[e-mail]` |
| an address, such as `https://…` or `www.…` | `[address]` |
| a long code of letters and digits mixed, 20 characters or more | `[long]` |
| a file name, such as `invoice_2024.pdf` | it stays, with its digits as `#`: `invoice_#.pdf` |
| a name, such as *Anna Meier* | it stays: it cannot be recognised, so read the text and delete it |

The words are cut to 80 characters. The notes are kept in the panel's memory only. Nothing is sent anywhere.

### The feedback form

The form is called **Feedback on a portal**: <https://github.com/schlingensiepen/portal-download-extension/issues/new?template=portal-feedback.yml>

Posting needs a GitHub account, and what you post is public. Do not include your name, customer or invoice numbers, addresses with session parameters (long addresses with `?…=…` after the page name), or screenshots with personal data.

| Field | What to enter |
|---|---|
| *Portal* | The site's name only, such as `www.example.com`. It is separate from the tick *Name the portal* in the panel: to keep the portal private, untick that and leave this field empty. |
| *What happened* | One or more of the entries below. This field must be filled in. |
| *The element* | What the link or button says, or what icon it shows; whether it is a link, a button or something in a menu; whether it opened a new tab. Plain words are enough. Write "see below" if you pasted the text from the panel. |
| *The text from the panel (optional)* | The text the extension made. Leave it empty if you have none. |
| *What the panel said* | The message beside the document, such as *Not downloaded: the click started no download*, or the line that says how many were left out. |
| *Extension version and browser* | Such as `1.1.0, Firefox 147`. This field must be filled in. The first line of the text from the panel says both, after *Observed with Portal-Download*. |

The entries of *What happened*:

| Entry | Choose it when |
|---|---|
| *A document was not found* | The list in the panel lacks a document that is in the page. |
| *Something was offered that is no document* | The list holds a link or button that downloads nothing. |
| *A document was offered unticked or hidden, but is a document* | A document read *Not ticked: it may not be a download. Tick it if it is.*, or was among those left out. |
| *The download failed or brought a web page* | The panel said *Not downloaded:* beside it. |
| *The file landed in the wrong folder* | The file was saved, but not where this manual says. |
| *Something else* | None of the others fits. |

**Where the versions are.** The extension's version is at the foot of the panel. The browser's version: in Firefox, open the menu, then *Help*, then *About Firefox*. In Chrome, open `chrome://version`, or the menu, then *Help*, then *About Google Chrome*.

### Without the text from the panel

Sometimes the extension cannot write the text:

- **The page cannot be watched.** The panel then says *This page cannot be watched: the extension cannot get into it (a page of the browser itself, or a site it has no access to).*
- **Nothing can be downloaded by hand either,** so there is no download to watch. If you can still click the thing that should download, start watching, click it, and then click *Stop and show the text*: that text is worth sending.

In both cases, or if you prefer not to be watched, open the [form](https://github.com/schlingensiepen/portal-download-extension/issues/new?template=portal-feedback.yml) yourself and fill it in by hand. Under *The element*, describe in your own words what you click and what happens then: for example "a grey button with a PDF icon in each row; a click opens a small window with the invoice, and nothing is saved". Leave *The text from the panel (optional)* empty. If nothing fits under *What happened*, choose *Something else*.

Everything that is not about one portal goes to the [discussions](https://github.com/schlingensiepen/portal-download-extension/discussions).

## 8. Privacy in short

- The extension collects no data. It has no analytics, no telemetry, no advertising and no servers of its author.
- Everything stays in your browser, or goes to a Portal-Download service that you, or the people you trust with it, run yourselves. The author never receives any of it.
- With a local store, your jobs, their logins and your services' access tokens are encrypted with your passphrase. Only your language choice and the checksums of downloaded documents are not encrypted; the checksums name no address and no document. Without a local store, the access tokens of your services lie unencrypted in the browser's storage, as a browser keeps its cookies.
- On a service, the portal logins are kept in plain text. Every person of the circle sees them. If you do not want that, keep your jobs in the local store.
- The extension reads a portal page only when you click *Find documents on this page* or *Start watching*, and clicks buttons in it only when you click *Start downloading*. The page's content, the documents and the cookies go nowhere else.
- In Firefox the extension fetches some documents itself (see section 6). That request goes to the portal only, with the cookies your browser sends the portal in a normal tab. The extension does not read them.
- It writes a username or password to the clipboard only when you click *Copy*.
- The feedback text of the observation mode is not sent. You decide whether to copy and post it.
- Removing the extension deletes everything it kept in this browser.

The full text, in English and German: [PRIVACY.md](https://github.com/schlingensiepen/portal-download-extension/blob/main/PRIVACY.md).

## 9. Helping

The extension is not finished, and the author is not happy with it yet. You can help in three ways:

- **Discussions.** Experience, wishes, suggestions and bugs go to the [GitHub discussions](https://github.com/schlingensiepen/portal-download-extension/discussions). They are open and read. The link *Feedback* at the foot of the panel leads there.
- **Feedback on a portal.** If the extension misses a document, offers something that is no document, or a download fails, use the form [Feedback on a portal](https://github.com/schlingensiepen/portal-download-extension/issues/new?template=portal-feedback.yml). The observation mode writes the details for you: see [section 7](#7-a-portal-where-it-goes-wrong). Every portal is built differently. The rules for what counts as a document can only get better with reports from real portals, and each report makes them better for everybody who uses that portal or one built like it.
- **Translations.** The translations other than English and German were made by machine. Corrections are welcome. Each language has a review issue of its own in the [issues list](https://github.com/schlingensiepen/portal-download-extension/issues).

Posting on GitHub needs a GitHub account, and what you post is public.

## 10. Troubleshooting and FAQ

### The panel and the store

**I cannot find the toolbar button.**
Chrome and Edge: click the puzzle piece in the toolbar, then the pin beside *Portal-Download*. Firefox: click the puzzle piece, then the gear beside *Portal-Download* and *Pin to Toolbar*.

**The panel says *Locked*.**
The local store is locked after every start of the browser. Enter the passphrase and click *Unlock*.

**"The passphrase is wrong."**
Type it again. If you really forgot it: it cannot be recovered. The unlock card offers *Forgot the passphrase?* and there *Delete the store and the services*. This deletes the local store with its jobs, and the services' tokens in this browser. Your accesses stay valid on the services, though. Revoke them in each service's web application under **My devices**, then add the services again with new links. If you exported the jobs before, read that file in again.

**"The passphrase needs at least 10 characters." / "The two passphrases differ."**
Choose a longer passphrase, or type the same one twice.

**"The passphrase fits, but the store cannot be read; it is damaged."**
Delete the store under *Forgot the passphrase?*, create a new local store, read in your last export of the jobs, and add your services again with new invitation links.

**"The store is being changed in another window. Try again in a moment."**
Wait a moment and try again.

**⚙ or *Add the current page as a job* is greyed out.**
*All* is chosen in the backend menu. Choose one backend first.

**"The browser did not allow copying."**
The browser refused to write to the clipboard. Click *Show* and copy the login by hand.

**A job shows no login.**
The panel says why: *No login stored.* means the job has none; add it with *Edit*. *This backend shows no logins to this device.* means the service does not show them to this device.

**The browser says the extension can "read your browsing history".**
That is the browser's general text for one permission. The extension follows only the address and title of the tab you are looking at, while the panel is open, in memory. It reads no browsing history.

**Can I change the language?**
Yes, with the language menu at the foot of the panel. Changing it reloads the panel. If you have typed something, the panel asks first, because it would be lost. Messages that come from a service are in English.

### Services

**"The service cannot be reached."**
Is the service running? Does your computer trust its certificate? Chrome and Edge need the service's certificate authority imported as a trusted root. See the [certificate instructions](https://github.com/schlingensiepen/portal-download/blob/main/docs/install.md#certificates).

**"The current tab shows no invitation link of a Portal-Download service."**
Open the invitation link in a tab and leave that tab shown while you click *Take the invitation from the current tab*.

**"Without the permission the extension cannot reach the service."**
You declined the browser's question. Click *Take the invitation from the current tab* again and allow it.

**"This extension's access is no longer valid." / "This extension's access to the service was revoked or the person deactivated."**
Remove the service under **⚙** and add it again with a new link.

**The panel says the service speaks another version of the interface.**
The extension and the service must speak the same version. The panel names both versions. You still see the jobs of that service, but you cannot change them, close runs or read files in. Update the side that is older.

### Finding documents

**"Open the portal page in the active tab first."**
The active tab shows no web page, but for example a page of the browser itself. Switch to the tab with the portal.

**"This page is not on https. The extension searches only https pages, and http pages on this computer."**
The page has an `http://` address. Pages on this computer are those at `localhost` and `127.0.0.1`. The same holds for the observation mode.

**"Without access to this page the extension cannot search it."**
You declined the browser's question. Click *Find documents on this page* again and allow it.

**"Without the permission to download, the extension can only highlight."**
You declined the downloads permission. Click *Start downloading* again and allow it.

**"Nothing found that looks like a document."**
Check that you are on the page with the documents and logged in. If the documents are there and the extension does not see them, please show it how you download: see [section 7](#7-a-portal-where-it-goes-wrong).

**"… more left out, because their words or address name an action such as delete, log out or upload."**
This is on purpose. Such elements are never offered. If one of them is a document after all, tell us with the feedback form.

**A document is listed but not ticked, and it is not highlighted in the page.**
Only the ticked documents are highlighted. See [What is not ticked](#what-is-not-ticked). Tick it yourself if it is a document you want.

### Downloading

Beside a document the panel says *Waiting.* (its turn has not come yet), *Downloading…* or *Saved as …* with the file name.

A download that failed reads *Not downloaded:* and then one of these reasons. It stays ticked, so that *Start downloading* tries it again.

| Reason after *Not downloaded:* | Meaning | What to do |
|---|---|---|
| *the click started no download* | The button did nothing the browser counted as a download within 20 seconds. Some portals block automatic clicks, or open a pop-up the browser blocks. Chrome may also ask once whether the site may download several files. | Download it by hand. |
| *it opened a tab without a document* | The button opened a tab, but no document came from it. The tab stays open. | Look at the tab; download by hand. |
| *a web page came back instead of a document, perhaps because the login expired; it was deleted* | The portal sent a page, not a file. Usually the login expired. | Log in again, search again. |
| *the page went to another address; the rest is stopped* | The click left the page or loaded it anew. | Go back to the page with the documents and search again. |
| *the element is no longer in the page; search again* | The page changed since the search. | Click *Search again*. |
| *the tab is a container tab: Firefox lets the extension download links only with the normal cookies; open the portal in a normal tab* | Firefox only. In a container tab the portal knows you by other cookies than the extension may use. | Open the portal in a normal tab, log in there, search again. |
| *this is a private window: Chrome would download links with the cookies of your normal window; open the portal in a normal window* | Chrome and Edge only. The download would not carry the login of the private window. | Open the portal in a normal window, log in there, search again. |
| *stopped; the browser may still finish this download* | You clicked *Stop*, or left this view. | Start again for the rest. |
| *still not finished after five minutes* | A very large or stuck download. | Look at the browser's downloads. |
| other words, such as *NETWORK_FAILED* or *interrupted* | The browser's own reason. | Try again later, or by hand. |

**In Firefox, some files are in the download folder, not in *Portal-Download*.**
That is a limit of Firefox for documents from buttons, and for some links. See [Differences in Firefox](#differences-in-firefox).

**In Firefox, a file has no ending, such as `documentDownload`.**
Firefox named it after the end of its address. Give it the ending yourself: if it is a PDF, rename it to `documentDownload.pdf`.

**The extension offers a document again that I already have.**
It remembers downloads per job, in this browser only. In another browser, or after *Forget which documents were downloaded*, it does not know them.

**If a message keeps coming back on one portal,** please use the feedback form: see [section 7](#7-a-portal-where-it-goes-wrong).

### The observation mode

**"Without access to this site and to the downloads, nothing can be watched."**
Both permissions are needed. Click *Start watching* again and allow them.

**"This page cannot be watched: the extension cannot get into it (a page of the browser itself, or a site it has no access to)."**
The browser does not let the extension into this page. Start again on the portal page itself. If that does not help, fill in the feedback form by hand: see [Without the text from the panel](#without-the-text-from-the-panel).

**"No download within two minutes; watching has ended."**
Watching ends after two minutes. The text is shown anyway. If it helps, start again and click only what you need.

**My notes are gone.**
If you leave the view or close the panel while it watches, the notes are gone. Start again.

**The text is in English, but my panel is not.**
That is on purpose. The text is always in English.

### Other browsers

**Safari.** There is no version for Safari. Firefox and Chrome run on Apple devices.

**Edge.** There is no listing on Edge Add-ons yet, because Microsoft's registration is broken (see [Chrome and Edge](#chrome-and-edge)). Edge loads the ZIP file from the releases, as Chrome does.

## Taking part

Portal-Download does not solve the problem of the portals; it only makes it bearable. It gets better when people who use it say what happens:

- Post your experience, wishes, suggestions and bugs in the [discussions](https://github.com/schlingensiepen/portal-download-extension/discussions).
- Report a portal where it goes wrong with the [feedback form](https://github.com/schlingensiepen/portal-download-extension/issues/new?template=portal-feedback.yml). Reports from real portals improve the rules for everyone.
- Correct a translation in the review issue of your language in the [issues list](https://github.com/schlingensiepen/portal-download-extension/issues).
