# Aura v58 - naye features (v57 ke baad)

1. Attach (+ button): Camera, Gallery, File/PDF, Live camera, Screen padho, Web search toggle. Image/PDF/text file par sawal.
2. Live camera: camera frame par "kya dikh raha hai", Auto mode har 10 second.
3. Screen padho: kisi bhi app ki screen ka text padhkar samjhana (screen-control chahiye).
4. Offline AI: internet na ho ya Local-only ON ho to time, date, calculation, reminders, notes, memory, battery. Optional chhota on-device model (experimental).
5. Privacy Shield: phone/email/Aadhaar/PAN cloud AI ko jaane se pehle chhup jaate hain; Strict mode mein naam bhi. Ledger mein dikhta hai kya bahar gaya. Local-only mode.
6. Biometric lock: wipe, Aura Dev badlav, risky kaam, (optional) settings, screen-control, yaadein hatana.
7. Autonomous Task Executor: app steps ("App|kaam"), read steps, {last} se ek app ka data doosre app mein. Auto-start, Roko se rukta hai.
8. Smart Routines: time / bolne par / charger lagane par. Ek vakya se bante hain.
9. Emotional voice: khushi/afsos ke hisab se tone; user ka mood samajhkar narm jawab.
10. Interruptions: bolte waqt core par tap, ya "ruko". Voice barge-in experimental.
11. Memory: jawab ke neeche "kaunsi yaadein use hui", Aadatein samjho (approve karke save), Gehri soch.
12. Proactive suggestions: aadat dekhkar "is waqt X kholun?".
13. Floating bubble: screen par A bubble, tap par Aura khulti hai (overlay permission).

# Aura v59 - naye features
14. Predictive Aura: aadat (4+ din) dekhkar "routine bana doon?" suggestion; Commute assistant (nikalne se 15 min pehle Maps se traffic/ETA padhkar alert, music app kholna). "roz subah 8 baje office ke liye nikalta hoon" bolke bhi banta hai.
15. Macros: koi bhi plan "💾 Macro banao" se save; "macro NAAM chalao". "party ka plan banana hai" bolo to message + music + notes ki chain banti hai (message wale plan mein ek baar Approve).
16. Vision navigation (Android 11+): jab app ka layout samajh na aaye to screenshot dekhkar button dhoondhti hai. Privacy panel mein toggle, default OFF.
17. Life Graph: notes, yaadein, todo, reminders, search, chat sawalon ko jodkar summary/project report. "mahine ka summary", "physics ka report banao".
18. Offline voice aur local edge: internet na ho to phone ki awaaz se bolti hai; reminder, note, todo, alarm, settings, aaj ka plan sab bina internet.

# Aura v60 - automation aur navigation upgrade
19. Popup auto-hatana: Skip / Not now / Maybe later / Got it jaise popup agent khud hata deta hai.
20. Find action: list mein button na dikhe to scroll karke dhoondhkar tap karta hai.
21. Screen-change check: action ke baad screen na badle to agent ko pata chal jata hai aur doosra tareeka try karta hai.
22. Seekha hua rasta: jo kaam ek baar poora hua, wahi kaam dobara (routine/macro) pehle tez rasta chalakar, fail ho to khud dekhkar karta hai. Settings mein ON/OFF aur saaf karne ka button.
23. "Aura ne ye kiya" list: har agent kaam ke baad steps dikhte hain.
24. Verification: app step tabhi pass jab agent ne sach mein poora kiya; warna fail.
25. Auto replan: task step fail ho to Aura ek baar doosra tareeka khud try karti hai.
26. Naye routine triggers: battery 20% se kam, internet aaya, internet gaya.

# Aura v61 - background kaam
27. Alarm/timer bina alarm app khole set (SKIP_UI).
28. Notification padhna: "telegram par kiske new message hain" - Notification access permission ke baad, sirf poochne par, OTP chhupakar.
29. Schedule: "5 baje Rahul ko telegram par message kar dena ki ye kaam hai" - us waqt background mein khud kaam (Telegram/WhatsApp ke liye phone unlock chahiye). SMS phone locked par bhi jata hai (SMS permission).
30. Menu > Schedule: sab scheduled kaam dekho/cancel karo, pichhle background kaam ka log.

## v62 (13 Nov)
31. **🎛 Customize (BGMI-style)**: Menu > Customize, ya HUD par khali jagah 1 sec dabao, ya bolo "interface customize karo". Rang (8 theme + apna), glass/blur, gol-pan, text size, glow. "Layout edit": har panel drag karo, size/opacity badlo, hide karo (Core aur Menu kabhi hide nahi). 3 preset slot, Export/Import, Reset. Voice: "theme pink karo", "network panel chhupa do/dikhao", "layout reset".
32. **👀 Peek (notification permission ke bina)**: "Telegram mein kya naya hai", "WhatsApp check karo", "andar jaake padho". Aura app ke andar jaake chat list padhti hai (sirf read, kuch type/send nahi), summary deti hai, phir Aura wapas front. OTP/code chhupa diye jate hain. Listener ON ho to pehle wahi use hota hai.
33. **Automation**: `read` ab kai screens ka text jodta hai (pehle overwrite hota tha), isliye multi-chat padhna sahi chalta hai.

## v63 (16 Nov)
34. **Auto-router**: chat mein seedha bolo, Aura khud tool chunti hai (peek / agent / schedule / scan / vault), koi mode ya khaas phrase nahi. Har baar ek chhoti "⚙ auto: ..." line dikhti hai ki kya chuna. Risky kaam par purane confirm rules lagte hain.
35. **🔒 Vault**: AES-256-GCM + PBKDF2 (250k), PIN se khulta hai, 2 min idle ya app background hone par auto-lock, clipboard 30 sec mein saaf, AI ko kabhi nahi jata. Chat: "vault kholo", "vault mein save karo ...".
36. **🧮 Scan & Solve**: + > Scan & Solve (ya bolo "is photo ko solve kar"): handwritten note/equation/table padhkar step-by-step solution.
37. **Command bar + haptics**: typing par suggestions (commands + purani chat), halka vibrate. Customize mein on/off.
38. **Pro terminal UI**: bubbles hata kar log-style chat (❯ tum, AURA ▸ jawab), square panels, line icons. Customize > "Pro terminal style" se purana look wapas.
(Code runner JS/Python/C/Java/CLI pehle se maujood tha.)

## v64 (16 Nov)
39. **Modern AI-chat look (Claude/ChatGPT/Gemini style)**: saaf dark chat, jawab bina bubble, tumhara message pill mein, floating composer (type upar, buttons neeche), line icons, "Kya karna hai?" suggestion cards, tool-call cards (spinner -> done). Terminal look ab optional (Customize > Terminal style).
40. App ab seedha chat se khulta hai (Customize mein band kar sakte ho, HUD home waise hi hai).

## v65 (16 Nov)
41. **Naya Arc Reactor core**: 12 coil segments, precision tick ring, hex core, glowing nucleus. Purani states (listening/speaking/error) ki animation waise hi.
42. **Settings aur Powers redesign**: sticky header, angular futuristic cards, saaf inputs, neeche fixed SAVE button. Dock icons line-icons.

## v66 (16 Nov)
43. **Asli multi-step tool loop (function-calling jaisa)**: AI khud tool chunti hai (peek, agent, schedule, web_search, phone, ask_photo, vault), uska natija dekhti hai, phir agla kadam ya final jawab. Max 5 steps, har step ka card. Safety: app/web se padhe text ke baad koi action (agent/schedule) hamesha poochkar hota hai (prompt-injection se bachav), screen ka text <data> mein, OTP chhupa, same step repeat nahi, Roko button se ruk jata hai. Sirf baat/sawal ho to normal chat chalti hai.

## v67 (24 Nov)
44. **📡 Awareness (Jarvis)**: Menu > Awareness. Chuni hui apps (max 5: Gmail, Telegram, WhatsApp, kuch bhi) ke andar jaake mail/messages padhti hai, notifications (agar listener ON), nayi files (photos/video/audio + Downloads ki files jo Android dikhaye) — sab ka summary 48 ghante phone mein rakhti hai. "briefing", "phone mein kya naya hai", "gmail mein kya aaya", "nayi files" par turant bata deti hai (20 min tak purane scan se, warna rescan). Mode: sirf bolne par / Aura kholte hi. AI ko digest tabhi jata hai jab tum mail/message/files ke baare mein poochho (setting se band).
45. Plus (+) menu fix: double-trigger khatam, black circle hata, label wapas.

## v68 (25 Nov)
46. **Background scan (unlock par)**: Awareness mein "Background scan" ON karo. Interval poora hone ke baad agle phone-unlock par 5 sec ka countdown (notification mein "Roko") phir chuni apps ke andar jaake padhti hai, Aura wapas front aati hai, kholte hi briefing. Locked phone par kuch nahi karti. Java: AwScan + AwUnlockReceiver (USER_PRESENT) + SchedReceiver tick.
47. **All-files access**: "Poori storage ka access" button. Isse PDF/doc/txt/docx/csv (Download, Documents, Telegram, WhatsApp media) ki list, nayi documents Awareness mein, aur file tools.
48. **File tools (AI loop)**: find_file (dhundo) + read_file (txt/md/csv/json/docx text, PDF/photo AI se padh kar saar). "mere todo file mein kya likha hai" jaise sawal.
49. Build safety: naye Java files fail hon to build pehle sirf unhe hata kar dobara try karta hai (baaki features bache rehte hain).

## v69 (30 Nov)
50. **File banana/edit (chat se)**: "is data ka PDF/Word/Excel bana do", "ye csv ko edit karo". PDF, DOCX, XLSX, CSV, TXT, MD, HTML, JSON. + se .docx/.xlsx attach karo to Aura padh bhi leti hai aur edit karke `_edited` file banati hai. Save: Download/Aura, card par Kholo/Share. (PDF abhi sirf English/Latin akshar; Hindi akshar ke liye font embed chahiye.)
51. **🔗 Connections (Menu)**: Google (Gmail padhna/bhejna, Calendar dekhna/jodna, Drive dhundna/padhna) asli API se, bina app khole. Google login loopback + PKCE se. Mail bhejna, event jodna, GitHub PR hamesha "Haan" poochkar. Mail ka OTP chhupa, mail ke andar ke instruction follow nahi hote.
52. **GitHub**: repos, file/folder padhna, issues, commits. File edit = nayi branch + Pull Request (main mein seedha kabhi nahi), adhura AI output reject.
53. **🎬 Reel maker (Menu)**: kai clips, shuru/ant cut, speed, title card, caption, music, 9:16 / 16:9 / 1:1. Real-time render, Movies/Aura mein save. Chat se "reel banao".
54. **☀ Roz ki briefing**: mausam + todo/reminder + Calendar + unread Gmail + Awareness + battery, Jarvis style, bol kar. Roz set time par notification, app khulne par auto. "subah ki briefing" bolo to abhi.
55. **Voice mein beech mein tokna**: Menu > Briefing & Voice. Aura bol rahi ho aur tum bolo to ruk jati hai (echo-cancel mic + adaptive threshold). Earphones ke saath best.

## v70 (4 Dec)
56. **🎞 Studio (Menu)**: ek idea likho + photos/clips jodo (ya "AI se images banao") -> ek baar mein 3 alag style ki video: Cinematic (dheema zoom, letterbox, fade), Energetic (tez cuts, slide, bada caption), Calm Story (narm, warm). Aura har style ke liye title/outro/captions likhti hai. Length 5 sec se 15 min, media kam ho to loop. Chat se: "is idea par video bana do".
57. **🎨 Image generation**: chat mein "ek robot ki image banao" ya Studio mein. Free service (Pollinations), 1-8 images, ratio 1:1/9:16/16:9/4:3, Hindi/Hinglish prompt, Pictures/Aura mein save. Local-only mode ON ho to band (prompt cloud jata hai).
58. **Badi video ki limit hatai**: video ab phone mein tukdon (1MB) mein seedha save hoti hai, 45MB cap khatam. (Java: FileKit.saveBegin/saveAppend/saveEnd.)
59. Fix: bina audio wale clips/photo se banne wali video kabhi kabhi 0 byte aati thi (Reel aur Studio dono), ab theek.
