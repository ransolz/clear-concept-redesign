# Clear: redesign brief

Clear is an ephemeral journaling app concept designed by Rana Soliman in 2017 and 2018 as her bachelor thesis project. This file collects everything known about the concept from three sources so it can be redesigned as a modern mobile app.

**Sources**

1. Thesis paper (research): https://medium.com/@ransolz/the-use-of-ephemerality-as-a-digital-tool-and-its-psychological-effects-d3c5d3a09dec
2. Design proposal (users, objectives, first flow): https://medium.com/@ransolz/the-use-of-ephemerality-as-a-digital-tool-and-its-psychological-effects-10be39b43d93
3. Case study with the final 2018 designs: https://ransolz.github.io/clear.html

---

## 1. Instructions for Claude Code

**The job:** critique the 2018 design, then redesign Clear as a better looking, modern mobile app.

**The one fixed element is the logo.** Use `reference/clear-logo.png` as it is. Do not redraw it, re-typeset it, recolour it or change its proportions. Details are in section 2.

**Everything else is open.** Colours, type, icons, illustrations, layout, navigation, wording, features and the flow itself can all be questioned and changed. The 2018 screens are a record of the old thinking and should not be treated as a template.

**How to see the old designs:** look at every image in the `reference/` folder before proposing anything. Section 9 says what each one shows. If the folder is missing, the same files are in the public repository:

```
git clone https://github.com/ransolz/ransolz.github.io
# images are in images/projects/clear_1.jpg and clear_2.png to clear_13.png
```

**Suggested order of work** (Rana can change this):

1. Read this file and view the reference images.
2. Write a short critique of the 2018 design: what holds up, what is dated, what is risky.
3. Propose one or two design directions and wait for Rana to pick.
4. Build the chosen direction.

**Decisions Rana has not made yet.** Ask her before building:

- What form the output takes. A sensible default is a clickable prototype in HTML that runs in a phone-sized frame in the browser.
- Which phone conventions to follow (current iPhone, Android, or neutral).
- Whether the redesign covers the whole flow or a few key screens first.

**Working with Rana:** she is a product design lead with basic HTML and CSS knowledge. Explain technical terms in plain English, say what you plan to do before doing it, and ask when something is unclear. She wants direct critique, no flattery. Use Canadian spelling.

---

## 2. The logo (do not change)

File: `reference/clear-logo.png` (cropped from `reference/clear_4.png`, which shows it centred on a full teal background).

- **Mark:** a sheet of paper with the top right corner folded over. The sheet is white at the top and fades into the background colour toward the bottom, so the page looks like it is dissolving. The folded corner is a darker teal.
- **Wordmark:** the word "clear" in lowercase, white, in a rounded geometric sans serif. The exact font is unknown, so always use the image file.
- **Colours sampled from the file:** background teal `#3BBBC1`, fold `#1C9499`, wordmark `#FFFFFF`.
- **App icon:** a teal square with the same white dissolving page, no wordmark. Visible on the phone home screen in `reference/clear_12.png`.
- **In the 2018 app:** the logo sits small and centred in a teal top bar on most screens.

Limits to know about: only a raster image exists (no vector file was found in the site files). The page fades into `#3BBBC1`, so the logo only works as drawn on that teal. If a new design needs the logo on another background, raise it with Rana first.

---

## 3. The concept in short

Clear is a private journal where nothing is kept. A person writes or draws out a thought that is weighing on them, then destroys the entry. They can destroy it right away or set it to be destroyed later.

The destruction is the point. Clear turns it into something the person watches and enjoys: the entry is burned, shredded, launched into space and so on. Rana's thesis calls this catharsis through digital ephemerality.

The idea comes from a paper habit: write down a negative thought, rip up the page, throw it out. In therapy writing this is known as Free Form Writing or Release Writing.

**The four reasons Rana gave for building it as a mobile app**

- **Portability:** people can write on the go, in the heat of the moment.
- **Increased privacy:** a thrown-out piece of paper can end up anywhere. An entry in Clear is never archived. Privacy screens stop people nearby from reading over a shoulder.
- **Enhanced catharsis:** many creative ways to destroy an entry, beyond deleting it.
- **Ephemeral control:** the person decides how and when the entry goes, now or at a future time.

**Guiding statements from the case study**

- "Ephemerality is freeing; it uses the destruction of private memories to promote the feeling of casualness, security, and anonymity."
- "How can we enhance the experience of catharsis using digital ephemerality?"

---

## 4. Research behind it (thesis paper)

**Starting question:** why is a generation known for archiving everything (photos, texts) moving toward messages that disappear (Snapchat, Instagram Stories)?

**Two terms used throughout**

- *Perpetual messaging:* apps that keep digital memories, such as SMS, Facebook, Instagram.
- *Ephemeral messaging:* apps that do not keep them, such as Snapchat, Whisper, Wickr.

**What the reading found**

- Ephemeral messaging feels like natural, in-the-moment conversation.
- It gives people a sense of control over their memories (time limits, who sees them).
- It creates casualness. People feel free because their thoughts seem to leave no digital trail.
- The catch: ephemeral does not mean private or anonymous. Whisper promised anonymity and was reported to track user locations. Digital tools were never built to forget.
- Social media shapes how people remember themselves, because what gets saved and shown is selective.
- A 2012 study (Briñol, Gascó, Petty and Horcajo, 78 Spanish undergraduates) found that digitally "deleting" negative thoughts reduced their impact.
- The Thoughts Room by Amitay Tweeto (part of The Quiet Place Project) is a website where people type a thought, press Enter, and watch it fall away and turn into stars. It is the closest precedent for Clear.

**Questions that led to the app**

- How do people handle their private memories?
- How do people deal with things they want to forget when everything feels permanent?

**Interview with a clinical psychologist** (one participant, anonymous, by phone, 8 December 2017, about 50 minutes, ten questions)

| Topic | What the psychologist said | What it suggests for the design |
|---|---|---|
| Ephemeral apps in general | They give a false sense of security. They do not trust these systems to truly forget. | Privacy claims must be true and provable. Avoid promising more than the app can deliver. |
| Wanting to forget | Forgetting is the wrong goal. People need to process what happened so it stops dominating the present. | Frame the app around processing and letting go, with less emphasis on erasing. |
| Release writing | Not something they usually recommend, but it can help. The value is a sense of agency and the distance that writing creates. | Keep the feeling of being in control. |
| Digital versus physical disposal | People do not fully trust a computer to delete. Shredding a real object feels more final than pressing delete. | Make deletion feel concrete: satisfying sound, varied destruction methods, a clear sign it is truly gone. |
| The timer | An interesting idea that needs testing. For catharsis, immediate destruction seems best. | Treat delayed disposal as an option to test, with instant disposal as the main path. |
| Follow-up prompts later ("did that thought matter?") | Fits Cognitive Behavioural Therapy (CBT), which checks predictions against later evidence. The prediction must be testable: "my friends will never invite me to a party" works, "I'm unlovable" does not. | A possible feature that was never designed. |
| Overall | "The germ of worthwhile ideas", worth pursuing and testing. | |

The thesis itself names the limits of this research: one interview, possible bias, and a need for larger samples and user testing. The interview did not cover safety topics such as a person in crisis writing in the app.

---

## 5. Who it is for

**Target users (from the design proposal)**

- Aged about 16 to 35, any gender, students through working adults.
- Care about mental health and wellness, and struggle with their own.
- Own a phone, tablet or laptop and are comfortable with technology. Online about four hours a day.
- Enjoy reading, writing or journaling.
- Have been to therapy or support groups, tried coping techniques and wellness apps.
- Find it hard to tell other people how they feel.

**Personas**

| Name | Who | What is going on | What they want from Clear |
|---|---|---|---|
| Ajit | 24, journalist in New York City | Agoraphobia and panic attacks that got worse after relocating for work. Avoids parts of the office, has called in sick, will not tell coworkers and does not want to worry family abroad. | A way to look at anxious thoughts and find peace of mind in a busy schedule. |
| Kristen | 18, grade 12 student in Hamilton, Ontario, avid gamer | Social anxiety. Has seen the school social worker and tried wellness apps without success. Feels misunderstood and pulls away from family and friends. | An anonymous place to voice fears with no judgment from relatives. |
| Dougie | 31, social media marketing consultant in Calgary, Alberta | Relationship close to ending. His girlfriend will not go to couples therapy and he struggles to raise concerns without getting angry. | A secure place to vent hostile thoughts that his girlfriend will never find. |

---

## 6. Goals set in the design proposal

**Before use:** tell people in plain text that this is an ephemeral journal. It does not archive entries or store data on the web.

**During use:** invite people to write by keyboard or digital pen. No rules about what or how to write. The walkthrough says there is no right way to vent: scribble, write, draw, anything.

**After use:** offer disposal now or on a timer, then reassure the person that the entry is gone or locked away.

**How it should feel**

- The person feels in control from the moment they start writing to the moment the entry is destroyed.
- Sound and visuals convince them the entry is truly gone. The proposal mentions entries slowly fading and "trash noises" such as crumpling paper or something being thrown away.
- The app is clear that a destroyed or timed entry can never be opened again.

**Platform plans at the time:** iOS App Store and Google Play. A tablet version for pen writing was planned and then dropped for lack of time. The app was never released; the store listing in the proposal is hypothetical.

---

## 7. The flow

### 7a. First flow, from the design proposal (before testing)

1. Open the app. Skip the walkthrough or read it. It welcomes the person and describes a space for venting negative thoughts.
2. The app says there is no right way to vent.
3. Set a passcode (changeable in settings).
4. The app explains input options: built-in keyboard, digital pen, or an external Bluetooth keyboard.
5. The app asks the person to turn off Wi-Fi, as proof that entries are not sent anywhere.
6. The journaling space opens. No instructions, no limits.
7. Tap **Done**, then choose:
   - **Delete:** "Are you sure you want to delete this entry? This cannot be undone." On Yes, a crumpling sound plays and the entry disappears.
   - **Timer:** pick hours, days, weeks or months. "Are you sure you want to set this timer? This cannot be undone, and you cannot access this entry during this duration." On Yes, the entry locks and visibly fades.
8. The app says the person has let go of their thoughts and their secret is safe.
9. "Write another?" Yes opens a new space. No returns home.

### 7b. Final 2018 flow (from the flow chart, `reference/clear_13.png`)

```
Welcome to Clear
   ├── Walkthrough ──┐
   └── Skip ─────────┤
                     ▼
                   Home  ◄──────────────────────────────┐
                     ▼                                  │
              Write New Entry                           │
                     ▼                                  │
               Journal Mode                             │
                     ▼                                  │
              Disposal Screens                          │
          ┌──────────┴───────────┐                      │
   Delete Immediately     Delete Ephemerally            │
          ▼                      ▼                      │
   Choose method           Choose method                │
          ▼                      ▼                      │
   Are you sure...?        Are you sure...? ── back to Home, entry locked
          ▼                      ▼
   Watch the disposal  ◄── Later: tap the push notification
          ▼
     "It's gone!" ── write another, or go Home
```

### 7c. What changed between the proposal and the final design

- Touch ID was added beside the passcode.
- A mood picker was added before writing. The chosen moods decide which prompts appear.
- Writing prompts were added at the top of the journal page.
- A plain delete became a choice of destruction methods with animations.
- A timed entry no longer fades by itself. The person gets a notification and comes back to watch it be destroyed.
- A privacy screen was added to the journal page.

---

## 8. The 2018 screens in detail

All wording in quotation marks is the copy shown on the old screens.

**Walkthrough** (teal background, white text, three illustrated points)

- Notebook and pencil icon: "**Let out all your thoughts** into the provided journal space. Don't hold back on anything."
- Bin with crumpled paper icon: "**Destroy, rip-up, or dispose** of your entry in many ways. This will help you let go of those burdening thoughts. You can choose to let go now, or later."
- Padlock icon: "**Your secret is safe** and never archived."
- "back" link at the bottom left.

**Security setup**

- Fingerprint screen with "use passcode instead" and "set up later".
- Passcode screen: "enter passcode", four dots, number pad.

**Home**

- Empty: a notebook illustration, "Looks like you haven't written anything lately." and a "write new entry" button.
- With a timed entry: a row showing a locked notebook icon, the date ("26 December 2017") and a live countdown ("13:23:59:54 left until disposal"). The "write new entry" button stays at the bottom.

**Before writing**

- A reminder to turn off Wi-Fi so no other app can use what is written.
- Mood picker titled "I feel...", a three by four grid of round face icons. More than one can be chosen. The twelve options: Angry, Scared, Sad, Depressed, Shocked, Anxious, Stressed, Jealous, Hurt, Confused, Distressed, Other.

**Journal mode**

- Teal top bar with a back arrow, the logo, and a checkmark to finish.
- A prompt under the bar with a small arrow. Tapping it opens a scrolling list of other prompts, and people can swipe between them. Prompts seen in the designs:
  - "What happened?"
  - "Why did they hurt you?"
  - "What are you jealous of?"
  - "What do you wish you can tell them?"
  - "What makes this worse?"
  - "What worries you?"
  - "What would you like to tell yourself?"
  - "What can you do to..." (cut off in the image)
- A white writing area. Mockups show messy handwriting done with a finger or pen.
- A teal bottom toolbar with a drag handle: pencil, eraser, "Aa" for the keyboard, and a window blind icon on the right for the privacy screen.

**Privacy screen** (the "curtain")

- First-time prompt over a dimmed screen: "Would you like to hide your writing? You can always change this option using the curtain icon in the menu below to the right." with "yes" and "no".
- When it is on, the whole writing area is covered in teal. Only a small soft white oval is revealed, and it follows the pen so the person can see just the few words they are writing.

**Finishing an entry**

- "You've written an entry!" with a notebook illustration.
- "When would you like to dispose of this?" then an "instantly" button, "or in..." and a number picker with a unit picker (example: 2 weeks), then "continue".

**Choosing how to destroy it** ("creative destruction")

- "How would you like to dispose of this entry?" with an illustration of a notebook page, a rocket and a flame.
- "Choose as many as you would like."
- A scrolling list. Options visible in the designs:
  - Run it over with a car
  - Put it in a blender
  - Use it as a target practice in a gun range
  - Send it to outer space
  - Step on it
  - Scribble all over it
- Other methods named in the case study text: burning, ripping, shooting, watching the paper being thrown out.

**Watching it go**

- A full-screen animation. Examples in the mockups: a grey rocket with a flame on a dark navy starry sky, and a notebook inside a large red flame.

**Afterward**

- On the dark starry background: "It's gone!" then "Letting go feels good, doesn't it? Kudos to you for having power over your thoughts!" with two buttons, "write another" and "go home".

**Timed disposal notification**

- A notification on the phone's home screen: "Time's Up! Come on in and watch the fireworks!"

**Demo videos** (five screen recordings of the prototype; they sit above these headings on the case study page, so the pairing below is based on page order)

| Video | Likely shows |
|---|---|
| https://player.vimeo.com/video/265865621 | Walkthrough and security setup |
| https://player.vimeo.com/video/265865703 | Setting up for journaling (Wi-Fi, moods) |
| https://player.vimeo.com/video/265865731 | Journaling options (pen, keyboard, privacy screen) |
| https://player.vimeo.com/video/265865880 | Instant disposal |
| https://player.vimeo.com/video/265865906 | Timed ("ephemeral") disposal |

The videos were not viewed when this file was written, so the motion and timing of the old animations are not described here.

---

## 9. What the old design looked like

**Reference images**

| File | What it shows |
|---|---|
| `reference/clear-logo.png` | The logo. Fixed, see section 2. |
| `reference/clear_1.jpg` | Hero image: about ten final screens on angled white iPhones against teal. The best single overview of the 2018 look. |
| `reference/clear_2.png` | Research notes and a mind map of social media categories. Background only. |
| `reference/clear_3.png` | Screenshots of Snapchat, Whisper and Wickr, the ephemeral apps studied. Background only. |
| `reference/clear_4.png` | The logo on a full teal background. |
| `reference/clear_5.png` | Process: pencil paper prototypes on top, an earlier blue version of the screens below. |
| `reference/clear_6.png` | Journal mode toolbar: pencil, eraser, keyboard. |
| `reference/clear_7.png` | Privacy screen icon (blind open). |
| `reference/clear_8.png` | Privacy screen turned on, with the white oval reveal. |
| `reference/clear_9.png` | The writing prompt at the top of journal mode. |
| `reference/clear_10.png` | Disposal method picker. |
| `reference/clear_11.png` | Home screen with a locked, timed entry and countdown. |
| `reference/clear_12.png` | Push notification and the app icon on a phone home screen. |
| `reference/clear_13.png` | The app flow chart. |

**Colours** (sampled from the image files, so treat them as close estimates)

| Use | Hex |
|---|---|
| Main teal: backgrounds, bars, buttons, body text on white | `#3BBBC1` |
| Darker teal: logo fold | `#1C9499` |
| Deep teal: headings, selected list row, pencil and eraser bodies | `#094149` to `#156C70` |
| Pale teal tints | `#C5EAEC`, `#E4F1F4` |
| White: writing area, text on teal | `#FFFFFF` |
| Navy: space and "It's gone!" screens | `#000026` |
| Red: flame | `#EB312F` |
| Greys: rocket | light to mid grey gradient |

**Type**

- Prompts, questions, walkthrough text and list items are set in a friendly slab serif (a serif with blocky ends). The exact font is unknown.
- Buttons and small labels use a plain sans serif, in lowercase ("write new entry", "go home", "yes", "no").
- Screen titles are short questions, centred.

**Icons and illustration**

- Flat shapes with soft gradients: spiral notebook, pencil, eraser, bin with crumpled paper, padlock with a dial, window blind, rocket, flame.
- Mood faces are simple line faces inside teal circles.

**Layout and device**

- Designed for the iPhone 6 era: home button, Touch ID, a short screen with a square-cornered display, old status bar.
- A teal bar with the logo on nearly every screen.
- Mostly teal and white, with full teal screens for the walkthrough and privacy mode, and dark navy for the space animation and the ending.

**Earlier versions, shown in `clear_5.png`**

- *Paper prototypes:* pencil sketches of the home screen with a dated locked entry ("2 days left") and a "write new entry" button, a "no entries" empty state, a padlock page explaining protected journaling, Touch ID setup with "use passcode instead", "When would you like to dispose of this? Instantly / Later", a number and unit timer picker, and "You're all set".
- *Blue mid-fidelity version:* the same screens in a mid blue with thin outline icons on a white to light blue gradient. It had a dark version of the privacy prompt and a notebook with a wallet-style clasp as the home icon. The final design swapped blue for teal and outlines for filled shapes.

---

## 10. What user testing changed in 2018

Paper prototypes and low-fidelity screens were tested with peers.

- The walkthrough was shortened.
- More security was added: the Wi-Fi reminder, and the idea that Clear never archives was stressed more.
- The privacy screen was added for people writing in public.
- Testers suggested adding game elements. This was dropped once it was clear that watching an entry be destroyed in a funny way was already the reward.

---

## 11. Starting points for critique

These are observations from reviewing the old material, written to give the critique somewhere to begin. Rana has not agreed to any of them. Challenge them too.

**Dated**

- The phone itself: home button, Touch ID, old screen shape. Current phones use Face ID or fingerprint under the screen, taller displays and gesture navigation.
- Writing by hand with a Bluetooth pen on a small phone. Most people will type. Voice is a newer option that did not exist in the old concept.
- The timer picker and list styles follow older iOS patterns.

**Trust and privacy**

- Asking people to turn off Wi-Fi is the app's main proof that nothing is saved. It adds a chore and proves little, since data could be sent once Wi-Fi is back. The psychologist's warning about a false sense of security applies here. A redesign needs a more honest way to show that entries stay on the phone and are truly deleted.
- The notification "Time's Up! Come on in and watch the fireworks!" appears on the lock screen, where other people can read it. That sits badly with an app built on secrecy.
- A locked entry with a visible countdown on the home screen tells anyone who opens the app that something is being held.

**Tone and wellbeing**

- Some destruction methods are violent ("Use it as a target practice in a gun range", "Run it over with a car"). The users include people dealing with anger toward a partner and people with anxiety. The humour may land well or badly; it should be a deliberate choice.
- Every mood on the picker is negative, and "Depressed" is a clinical word used as a mood.
- Prompts such as "Why did they hurt you?" assume a situation the person may not be in.
- The psychologist said the goal should be processing, and that immediate destruction works best for catharsis. The old design gives equal weight to timed disposal.
- Nothing in the old design considers a person in real distress. The interview did not cover it either. A redesign should decide how the app responds, given who it is for.

**Usability**

- White text on the main teal has a contrast ratio of about 2.3 to 1. The accessibility standard for body text is 4.5 to 1. The logo is exempt from that rule, but interface text is covered by it.
- "Choose as many as you would like" for destruction methods leaves it unclear what happens when several are picked.
- The mood picker and the Wi-Fi step both sit between the person and the blank page, at the moment they most want to start writing.

**Ideas raised in the research and never designed**

- Sound. The proposal wanted crumpling and trash noises. Phones now also offer haptics (small vibrations that give a physical feel).
- A later check-in on whether a worry came true, as the psychologist described.
- A tablet version.

---

## 12. Credits

Designed by Rana Soliman, 2018, type: UX/UI. Thanks listed on the case study: Professor Adam Antoszek-Rallo, the interview participants, and the participating clinical psychologists.
