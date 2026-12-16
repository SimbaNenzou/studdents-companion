Why I built an offline AI tutor for Zimbabwean O-Level students
I grew up learning in the Zimbabwean system. I know what it's like to sit an O-Level without a tutor, to study from a single textbook shared by the whole class, and to watch classmates fall behind in Form 2 and never catch up.

The internet has changed a lot for students elsewhere. Global AI tutors can answer any question, explain any concept, mark any answer. But every single one of them needs the internet — and in Zimbabwe, mobile data is expensive and rural connectivity is unreliable. So the students who most need help are the ones least able to reach it.

Students Companion is my attempt to fix that.

It runs a small language model — Qwen2.5-0.5B, about 350 MB — entirely on the student's phone. No internet, no cloud, no data bundle. It ships with a curated, ZIMSEC-aligned question bank for six O-Level subjects, and it grades answers, explains them, gives hints, and answers open questions.

But the part I'm proudest of is not the model. It's the routing.

A 0.5-billion-parameter model is not smart enough to grade multiple-choice questions reliably, and if you trust it to, students get wrong marks. So Students Companion doesn't trust it with the things that can be done exactly:

Multiple-choice answers are graded in code, locally, against the shuffled option order.

Arithmetic is solved by a local evaluator.

Countries, capitals, dates and definitions are answered from a bundled encyclopedia.

Syllabus-grounded questions are answered instantly from the topic's own keywords and objectives.

Hints come from the question bank, with any answer-revealing step stripped out.

Only genuinely open-ended questions ever reach the model — and those answers are grounded in the current topic's syllabus notes, so they stay on-curriculum.

The effect is that most interactions in a session complete in under 50 milliseconds without invoking the model at all. The model is reserved for the cases only a model can handle.

I also built the teacher side. Teachers can sync student marks over the local Wi-Fi, see at-risk flags, get a class-wide topic heatmap, and export CSV and printable report cards — with no data leaving the school.

This is not a cloud product with an offline mode. It's a local-first, privacy-respecting educational tool built from the ground up for the realities of a Zimbabwean classroom.

It's free. It's on GitHub. And I'm looking for pilot schools to try it.

— Simbarashe Nenzou
Drew76 Productions
nenzousimba@gmail.com