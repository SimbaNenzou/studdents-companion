Why I built an offline AI tutor for Zimbabwean O-Level students
I grew up learning in the Zimbabwean system. I know what it’s like to sit an O-Level without a tutor, to study from a single textbook shared by the whole class, and to watch classmates fall behind in Form 2 and never catch up.

The internet has changed a lot for students elsewhere. Global AI tutors can answer any question, explain any concept, mark any answer. But every single one of them needs the internet — and in Zimbabwe, mobile data is expensive and rural connectivity is unreliable. So the students who most need help are the ones least able to reach it.

Studdents Companion is my attempt to fix that.

It runs a small language model — Qwen2.5-0.5B, about 350 MB — entirely on the device. No internet, no cloud, no data bundle. It ships with a curated, ZIMSEC-aligned question bank for six O-Level subjects, and it grades answers, explains them, gives hints, and answers open questions.

But then I hit the second wall. Even if the app works offline, most Zimbabwean schools do not allow students to bring personal mobile phones onto school premises. A phone-only app would help after school, but not during the school day. So I redesigned the deployment: Studdents Companion is built for school-owned equipment — existing Windows computer laboratories, school-owned Android tablets, shared learning stations, and teacher laptops. No student is required to own, buy, or bring a phone to school. The app fits within Section 7 of Zimbabwe’s Education (General) Regulations 2025, which requires schools to maintain a technology policy and appropriate supervision — it does not ask any school to relax its phone rules.

But the part I’m proudest of is not the model. It’s the routing.

A 0.5-billion-parameter model is not smart enough to grade multiple-choice questions reliably, and if you trust it to, students get wrong marks. So Studdents Companion doesn’t trust it with the things that can be done exactly:

Multiple-choice answers are graded in code, locally, against the shuffled option order.

Arithmetic is solved by a local evaluator.

Countries, capitals, dates and definitions are answered from a bundled encyclopedia.

Syllabus-grounded questions are answered instantly from the topic’s own keywords and objectives.

Hints come from the question bank, with any answer-revealing step stripped out.

Only genuinely open-ended questions ever reach the model — and those answers are grounded in the current topic’s syllabus notes, so they stay on-curriculum.

The effect is that most interactions in a session complete in under 50 milliseconds without invoking the model at all. The model is reserved for the cases only a model can handle.

I tested this honestly. I asked the small model an open factual question — “where is Timbuktu” — and it told me Timbuktu was in Senegal. It is in Mali. That single mistake is the best argument for the routing layer: facts that can be handled locally should never be left to a small model. I added it to the documentation and to the live demo, because the honesty is the point.

I also built the teacher side. Teachers collect progress records over the school’s local Wi-Fi — using discovery, an IP:port, or a six-digit pairing code — and get at-risk flags, a class-wide topic heatmap, and exportable CSV and printable report cards. No data leaves the school. No online account, no cloud, no analytics SDK, no ads.

And because the same offline engine answers supported facts, calculations, and definitions without the internet, it also works as an offline reference companion for teachers preparing lessons, parents helping with homework, and adult learners — not just O-Level students.

This is not a cloud product with an offline mode. It’s a local-first, privacy-respecting educational tool built from the ground up for the realities of a Zimbabwean classroom.

It’s free. It’s on GitHub. The demo is on the site. And I’m looking for 5–10 pilot schools across different infrastructure levels and device policies to try it.

Live site and 20-second demo: https://simbanenzou.github.io/studdents-companion/
GitHub: https://github.com/SimbaNenzou/studdents-companion
Download APK / releases: https://github.com/SimbaNenzou/studdents-companion/releases/latest

If you run a school, work in education, or know a school that would be willing to try a 30-minute offline demonstration — contact me.

— Simbarashe Nenzou
Drew76 Productions
nenzousimba@gmail.com · 0773625668
