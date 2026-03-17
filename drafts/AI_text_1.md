i want you to help me put together the core messaging. you'll find in the doc the guidance and logic and multiple attempted iterations, and the proposed messaging. in addition see below some of the conversations we've been having. 

i want you to help me organize my thinking. 


[24/02/2026, 14:54:31] Ohad Kotler: Hi guys, using this group for messaging refinement.
[24/02/2026, 15:12:21] Ohad Kotler: Here’s what I talk should happen to our core banners given today’s events:
1.⁠ ⁠The core message (still to land) around “deterministic + AI mainframe etc.” Shouldn’t be impacted 
2.⁠ ⁠⁠the key bullets of what we deliver should be :
•⁠  ⁠“Semantic layer” - a robust, maintainable translation layer between business and tech (solves clarity)
•⁠  ⁠⁠”blast radius” - ability to understand  what breaks if you make a change (solves stability)
•⁠  ⁠⁠”Process/system Specification” - ability to define what needs to change at higher level of abstraction. 

and I want to mentioned how it works with Claude code built in. 

Much of the other messages will be drowned in the noise of anthropic
[24/02/2026, 15:24:05] Andrew Ruffell: Can you talk now on this?
[24/02/2026, 15:27:49] Jochen Schafer: @⁨Ohad Kotler⁩ suggest you share the slides which compare the value and the work out the complementary approach together with anthropic.
[24/02/2026, 15:31:43] Andrew Ruffell: I have those from this morning
[24/02/2026, 15:33:03] Andrew Ruffell: Question:  IS your "deterministic layer" the same as your "semantic layer" ????
[24/02/2026, 15:36:21] Ohad Kotler: Close, but no. The deterministic layer is how we extract things, the “semantic layer” is how we store and manage meaning on top of those extractions
[24/02/2026, 15:43:42] Andrew Ruffell: Good this is clear
[24/02/2026, 15:44:09] Andrew Ruffell: I want you to invest 2 mins to really digest this and then comment
[24/02/2026, 15:46:47] Barak Argaman: What about posing us as Claude’s assistant (/tutor/guide/buddy) for delicate legacy work?
[24/02/2026, 15:47:38] Barak Argaman: Acknowledging its capabilities but subtly suggesting a unique expertise of ours to make its results better, more accurate, less destructive
[24/02/2026, 15:48:57] Andrew Ruffell: Honestly...I get your thinking...but I think it is dangerous
[24/02/2026, 15:49:32] Andrew Ruffell: How does Tweezr differ in terms of how it analyzes a codebase?
[24/02/2026, 15:51:29] Andrew Ruffell: (sorry guys - I will be driving for 30 mins - kids school run - but will be on my mobile with WA)
[24/02/2026, 15:52:42] Andrew Ruffell: variant for consideration
[24/02/2026, 15:54:22] Jochen Schafer: Systemically important banks are Deutsche Bank and UBS in the DACH region only. I suggest not using the term systemically in the context of banks.  

Non carefully executed work on core legacy systems  can cause systemic impact and taking the reputation of the bank on risk
[24/02/2026, 16:05:07] Barak Argaman: It sees all dependencies systematically and doing it faster due to the preprocessing. I.e. faster, no misses
[24/02/2026, 16:12:16] Andrew Ruffell: So is this something that Tweezr offers that is a material advantage/benefit over Claude… is it something that Claude can easily/rapidly eliminate as a USP?
[24/02/2026, 16:37:58] Andrew Ruffell: QUESTION:  on this point from Ohad:  “Semantic layer” - a robust, maintainable translation layer between business and tech (solves clarity)  - is the word "maintainable" sufficiently appealing or is there a better word....e.g. would "persistent" be incorrect in the true sense of how it is often used?
[24/02/2026, 16:39:28] Barak Argaman: To our understanding, due to the way Claude code works in all technologies, it is not expected to pre process anything, thus won’t have a holistic, hermetic mapping of the code
[24/02/2026, 16:42:29] Barak Argaman: I’m not sure. I think that persistent can fit here, but also “practical” in terms of creating a single team-wide language to talk about the product
[24/02/2026, 16:47:42] Andrew Ruffell: Thanks that is v helpful...so forgive me asking this next question (or 3)...is Claude a probabilistic solution rather than a deterministic one?  If yes then how do they deliver the code modernization with out fear of it completely missing the point?  Does this meant that deterministic is not necessary for successful code evolution or modernization?
[24/02/2026, 16:53:55] Andrew Ruffell: I suppose I prefer how "persistent" reads but dont want to confuse with tech interpretations of how the word is normally used.  What the web tells us: 
Key Aspects of Persistence
Longevity: Persistent data continues to exist even after the application stops running.
Storage Type: It is stored on non-volatile media (HDD, SSD, databases, cloud).
Use Cases: Essential for saving user settings, database records, file creation (e.g., saving a Word document), and user-generated content in apps.
[24/02/2026, 16:54:51] Barak Argaman: Correct. The method of working with Claude code today relies on iterations, so every time it’s very fast and the recovery is fast as well, you can just paste the error or whatever issue you see and it catches it and suggests another fix. We believe that today The developer lifecycle in legacy does not allow using that approach, some of the clients we’ve seen don’t even have a staging environment, so their experience is just providing a much more accurate result and pushing to production. That might change, of course, but today it’s hard to see how they adapt to working in specific situations.
[24/02/2026, 16:55:06] Andrew Ruffell: If the ability to "maintain" the semantic layer (data) is important then I will be guided by you guys
[24/02/2026, 16:56:33] Barak Argaman: I suggest waiting for ohad on this. My intuition is that he meant “adjustable” or “adaptable”
[24/02/2026, 16:58:13] Andrew Ruffell: My DevOps experience is 10 years out of date but when we did it in a banking context, the process involved extensive phases of testing across multiple environments with a constant battle to maintain a stable baseline environment, manage/simulate processes running and decypher painfully long regression test results where the smallest environmental difference would produce anomolies
[24/02/2026, 16:58:51] Andrew Ruffell: UT, FT, SIT, UAT, OAT
[24/02/2026, 16:59:20] Andrew Ruffell: no change would be deployed to a live environment without this
[24/02/2026, 17:16:20] Barak Argaman: I’m trying to be careful with my statements here. It’s very possible that the lifecycle will change with the AI (it might be us who drive it 🙂). It is possible that the “accuracy/safety” message won’t last much.
[24/02/2026, 20:08:14] Jochen Schafer: I greatly appreciate their marketing power + professional responses and discussions

EFDC is taking place at the perfect time and in the right place.
[24/02/2026, 20:16:09] Andrew Ruffell: There is so much in it that helps Tweezr…. Not least of all the following….
[24/02/2026, 20:57:05] Ohad Kotler: Linkedin post (Feedback welcome) 

Anthropic’s Claude Code demo on modernizing a full COBOL codebase is genuinely impressive — and the market reaction shows how much appetite there is for a “rewrite is finally cheap” story.

Where my perspective differs is the problem definition.

Yes, migrating a core COBOL system is hard. And yes, AI can rewrite code far cheaper than consultants. But if “the best programing languages is becoming English,” why are we still spending millions rewriting *yellow spaghetti into blue spaghetti*?

Because the default assumption is: *legacy core → rewrite*. And that assumption is usually the actual blocker.

In the banks and insurers we work with, the hardest part isn’t COBOL-to-Java (or RPG to C#). It’s that teams don’t have a clear, deterministic view of what their system actually does: how journeys flow, where rules live, and what breaks when you change one.

That’s why at Tweezr we start with *evolution before code translation*:

1.⁠ ⁠Create clarity and stability — a business-aligned, traceable view of the current system.
2.⁠ ⁠Make safe changes inside the existing core and deliver outcomes now.
3.⁠ ⁠Only then modernize the small fraction that truly deserves a rewrite, and do it using the know how collected

Claude Code is a huge accelerator for implementation — just not step one. If you’re exploring how to move fast without committing to a multi-year rewrite, happy to compare notes.

[23/02/2026, 20:59:19] Ohad Kotler: https://docs.google.com/presentation/d/1DVmpCfN_ktnn21N--ePJ7eUHwfzXYSbo/edit?usp=sharing&ouid=114125646474475098846&rtpof=true&sd=true
[23/02/2026, 21:08:40] Barak Argaman: לא יושב לי ה deterministic AI
[23/02/2026, 21:11:36] Barak Argaman: האם deterministic זה מונח כל כך תופס את העין?
[23/02/2026, 21:11:44] Ohad Kotler: שאלה טובה
[23/02/2026, 21:12:04] Barak Argaman: זה גם לא נכון, נשמע כמו טריק שיווקי
[23/02/2026, 21:12:56] Barak Argaman: מנסה להשחיז משהו סביב
Safe AI for Mainframe
By mainframe experts
[23/02/2026, 21:13:30] Ohad Kotler: אני גם ככה לא מת על זה שאנחנו ״מיינפריים״, עכשיו אתה עושה לי double down
[23/02/2026, 21:13:41] Ohad Kotler: זה חצי קהל הולך לאיבוד בכניסה
[23/02/2026, 21:13:43] Barak Argaman: אוקיי רגע
[23/02/2026, 21:17:25] Barak Argaman: Eliminate legacy
Keep your code
[23/02/2026, 21:17:31] Barak Argaman: באזור הזה?
[23/02/2026, 21:17:36] Barak Argaman: אני זורק פה דברים
[23/02/2026, 21:18:11] Barak Argaman: Your codebase
Minus the legacy
[23/02/2026, 21:19:37] Barak Argaman: Reclaim your code with safe AI for legacy
[23/02/2026, 21:20:06] Ohad Kotler: מגניב


[23/02/2026, 22:09:47] Ohad Kotler: אמת, זה די תופס
[23/02/2026, 22:38:00] Barak Argaman: תכלס כן
[23/02/2026, 22:39:36] Barak Argaman: ‏אני עדיין חושב שהמסר שלנו הוא איפשהו סביב לסמוך על התוצאה. צריך לשחק על התדמית של וייב קודינג ולהסביר מה אנחנו מביאים שונה. בסוף נהיה חייבים לטעת ספק בקסם שזה ולהציע חלופה שמרגישה יותר בטוחה
[23/02/2026, 22:43:37] Barak Argaman: ועוד משהו, הדבר הכי ממקד כרגע הוא אולי אסטרטגיית האקזיט שלנו. לכל מטבע יש שני צדדים, ואולי אנחנו יכולים להיות הדרך של IBM להכות חזרה. בצנעה 🙂
[23/02/2026, 22:51:15] Ohad Kotler: אהבתי
[23/02/2026, 22:51:49] Ohad Kotler: יש לך שיוף על הטקסט? אני רוצה לשלוח את הלינק עם הפוסט לאנשים לפני שהם בלחץ
[23/02/2026, 23:05:03] Barak Argaman: Reclaim your legacy
Win with Safe AI for mainframe
[23/02/2026, 23:05:14] Ohad Kotler: מעולה!!
[23/02/2026, 23:05:47] Barak Argaman: לגאסי זו מילה חיובית במקור, צריך לשחק על זה
[23/02/2026, 23:08:00] Barak Argaman: הפוסט שלך כבר סבבה. אם תתן לי כיוון ספציפי מכל מה שנאמר אני יכול לנסות לנסח מסגור כפתיח/סגיר
[23/02/2026, 23:08:16] Ohad Kotler: אני רוצה את זה
[23/02/2026, 23:08:19] Ohad Kotler: בתוך הפוסט
[23/02/2026, 23:08:58] Barak Argaman: הממ
[23/02/2026, 23:16:28] Barak Argaman: In Tweezr we tackle the root cause that holds banks back. It’s not about the code, it’s about the leadership taken from the business people who own the risk, the regulation, the initiatives and the competition, to the engineering that dictates what’s possible and what’s not. Leveraging AI (and other tricks) we bring transparency into the code, to the real stakeholders, directly, allowing them to steer the ship and monetize before others do.
[23/02/2026, 23:16:38] Barak Argaman: מאוד גולמי, לא עבר כלום
[23/02/2026, 23:17:44] Barak Argaman: האמת זה בכלל לא מדבר על safety
[23/02/2026, 23:21:45] Barak Argaman: יש פה בעצם שני מסרים, אחד הוא ל״רן״ים - AI בטוח ומותאם אליך, ואחד ל״מתן״ים - הכוח של הקוד בידי האנשים העסקיים.
[23/02/2026, 23:46:01] Barak Argaman: Reclaim your legacy
Let the business run the code, not vice versa
[24/02/2026, 00:09:04] Barak Argaman: הממ לא טוב
[24/02/2026, 00:10:50] Barak Argaman: Reclaim your legacy
Build with confidence
Monetize first
[24/02/2026, 00:11:30] Barak Argaman: לא יודע אם monetize מקבל את ההקשר הנכון פה, הכוונה להביא ולראות תוצאות
[24/02/2026, 10:16:37] Barak Argaman: התקשרת
[24/02/2026, 10:22:23] Barak Argaman: לא יודע אם היום, אבל הייתי מכניס את cursor לתרשים יחד איתנו וקלוד כדי להסביר מה כל אחד נותן, ואיך יש לנו offering לבד (עם vscode based IDE ועם הצעות לשינוי קוד שלנו) ואיך יחד עם קלוד אתה מקבל best of breed change strategy ועם cursor אתה מקבל best of breed IDE
[24/02/2026, 10:22:54] Ohad Kotler: אין ״לא היום״ :)
[24/02/2026, 10:22:58] Ohad Kotler: Do or die
[24/02/2026, 10:23:04] Barak Argaman: אבל לא משנה מה אתה צריך את השכבה שלנו בשביל ה completeness, safety וכו
[24/02/2026, 10:23:10] Barak Argaman: זה מאוד עוזר לנו לדייק את הערך שלנו
[24/02/2026, 10:23:19] Barak Argaman: לא היום הכוונה מחר 🙂
[24/02/2026, 10:42:26] Barak Argaman: אני אחזור אליך
in the conference we'll have this team: https://tryelement.co/ 
check their website, how do we make sure we are not overlapping in messaging? 
excellent. help me re-compile the core banner first. i don't like the term 'pre-change'. Trust is a great word, repeatability, guesswork, and i want you to define all the messages of the banner. Deterministic + AI is not bad, but a bit unclear to people (also used by 'element') while Semantic Layer and the references to the goverened / trusted semantic layer is powerful. also blast radius - great concept, not sure if the term lands, maybe we need something next to it. we're also missing the point around system context /specs - tweezr provides very robust context that enables claude code to make much more precise changes / re-writes