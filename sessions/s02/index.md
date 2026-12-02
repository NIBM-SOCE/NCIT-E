---
og_image: /assets/img/og/s02.png
session_code: S02
description: "Mental models and the notional machine, why demonstrations lose learners, worked examples with fading help, and how to write a diagnostic question for a misconception."
outcomes:
  - "Analyse a learner's written or spoken account of how an ICT process works, given a learner transcript, identifying the mental model it reveals and the part of the notional machine it is missing."
  - "Redesign a teacher demonstration of an ICT procedure as a worked example with faded guidance, given a demonstration script that overloads novices, so that each step introduces no more than one new element and the learner completes more of each successive example."
  - "Write a diagnostic question for a named learner misconception, given the misconception and a grade band, such that the answer a learner holding the misconception gives is predictable and distinguishable from a careless error."
before:
  - "The learner belief you wrote down in Session 1 (the task in section 2 of the [Session 1 notes](../s01/)): what your learners seemed to believe about one ICT concept"
  - "One demonstration you give in your own teaching, written as a list of steps. Paper is fine. You will redesign it"
sheets:
  - { file: s02-b-three-learners, title: "Sheet S02-B: Three learners explain", use: "Part 2, in pairs", word: true }
  - { file: s02-c-worked-examples, title: "Sheet S02-C: Worked examples with fading", use: "Part 4, and the start of Task 2", word: true }
  - { file: s02-d-diagnostic-swap, title: "Sheet S02-D: Diagnostic question swap sheet", use: "Part 5, and Task 3", word: true }
  - { file: task-1-four-learners, title: "Task 1: Four more learners explain", use: "Independent study, Task 1", word: true }
---

Session 1 asked you to write down what your learners **seemed to believe** about one ICT concept, not just what they got wrong. This session is about that difference. Your learners do not arrive empty. They carry a picture of how things work, and they use it to predict. When the picture is wrong, explaining the right answer again rarely helps. You have to find the picture first, and then teach against it.

This unit, Unit M2: How People Learn Computing, gives you ideas that every later unit uses. The later units apply them: Unit M3 to hardware, Unit M4 to software, Unit M5 to networks, Unit M6 to data and Unit M7 to programming. So read these notes carefully. You will use the same words in every unit from now on.

<div class="box tutor" markdown="1">
**Examples from every band.** Each example names its band and its syllabus version. Grades 6 to 9: the National Institute of Education ICT material from 2018. Ordinary Level: the National Institute of Education syllabus implemented from 2015 (Grade 10) and from 2016 (Grade 11), with the competency level by its number. Advanced Level: the 2017 syllabus. Bring examples from your own band too.
</div>

## 1. What a learner carries in their head

A {% include term.html t="mental-model" %} is a learner's picture of how something works. The learner uses it to predict what will happen. Everyone has mental models, of the bus timetable, of their phone, of a spreadsheet. Most of them work well enough most of the time. That is why they are hard to change.

Look at two models of the same everyday task: saving a document.

<figure class="diagram" markdown="0"><img src="img/two-models.svg" alt="Two models of a saved file. A beginner's model: the homework file sits inside Word, so uninstalling Word loses it. An expert's model: the file is data in storage; opening it puts a copy in memory, and saving writes it back, so uninstalling Word leaves the file in storage." loading="lazy"><figcaption>Both models explain opening and saving. Only one predicts what happens when Word is removed.</figcaption></figure>

Both models explain what the learner sees every day: you open the file, you work, you save. The difference only shows when the model meets **a new case**. Ask: "We uninstall Word. What happens to the homework?" The beginner predicts that the homework is gone. The expert predicts that the file stays, and that another program can open it.

Learners often say "Word" for any program they write in. The model is the same whichever program your school uses, LibreOffice Writer included.

**Beginners model what they see on the surface. Experts model what happens underneath.** That is why an expert can predict a case they have never met.

<div class="box key" markdown="1">
A model shows itself when it meets a new case. To find out which model a learner holds, do not ask them to repeat a procedure. Give them a case they have not practised, and ask them to **predict**.
</div>

This example sits in Ordinary Level Grade 10, competency level 5.2 (files and folders), in the syllabus implemented from 2015. The same beginner's model appears in Grade 6 to 9 classes and among adults.

<div class="qc" data-answer="a" markdown="0">
  <p class="qc-q">A Grade 9 learner (Grades 6 to 9 material, 2018) can save, rename and open files without a mistake. How do you find out which model of files they hold?</p>
  <ul class="qc-opts">
    <li data-key="a">Ask them to predict what happens to a file in a case they have not practised</li>
    <li data-key="b">Ask them to show you the steps for saving again</li>
    <li data-key="c">Ask them to define the word "file"</li>
  </ul>
  <div class="qc-why"><p>Answer: (a). Repeating practised steps (b) and giving a definition (c) can both be done from memory. A prediction in a new case needs a model, so it shows you which model the learner holds.</p></div>
</div>

## 2. The notional machine

To predict what a program or a tool will do, a learner needs a simple picture of the computer in their head. Computing education researchers call this picture the {% include term.html t="notional-machine" %} (the term comes from du Boulay, in the 1980s). It is not the real hardware. It is the part of the computer's behaviour the learner must picture correctly. For example:

- Files are stored separately from the programs that open them.
- A program runs one instruction at a time, in order, and an instruction does something only when the program reaches it.
- Assignment copies a value into a variable at that moment. It does not link two names.

When a learner's answer is wrong, ask two questions. **What model does this learner hold? Which part of the notional machine is missing?**

| Learner and band | What the learner says | The model | The missing part of the notional machine |
|---|---|---|---|
| Grade 7. Grades 6 to 9 material, 2018 | "I saved it, so it's in Word now. If we uninstall Word, my homework goes too." | The file is inside the program | Storage and programs are separate. A program opens a copy |
| Grade 8, Scratch. Grades 6 to 9 material, 2018 | "The 'if touching edge' check is always watching, even though it is outside the loop." | Instructions watch all the time, like a guard | An instruction runs only when the program reaches it, in order |
| Ordinary Level Grade 11, levels 10.4 and 10.5 (data types and operators), syllabus implemented from 2016. Advanced Level, 2017 syllabus | "After a = 5, b = a, a = 7, b is 7 too, because b is linked to a." | Two names joined by a string | Assignment copies the value at that moment. Later changes to a do not reach b |
| Ordinary Level Grade 11, level 12.1 (accessing information on the Internet), syllabus implemented from 2016 | "The Wi-Fi bars are full, so the Internet is working." | Wi-Fi and the Internet are the same thing | Wi-Fi joins the phone to a nearby router. The Internet is the network beyond it. One can work while the other does not |

<div class="box metaphor" markdown="1">
**A notional machine is like a map.** A map leaves out almost everything about a city and keeps only what you need to find your way. A notional machine leaves out almost everything about the computer and keeps only what a learner needs to predict correctly.
</div>

<div class="box breaks" markdown="1">
You can look at a map, but you cannot look inside a learner's head. You see a learner's notional machine only through what they predict, so you must ask for predictions. And a map is the same for everyone, while each learner builds their own notional machine, with their own gaps. **The classroom move:** before you teach a new idea, ask the class to predict one case, and read the wrong predictions as clues to the missing part.
</div>

<div class="box task" markdown="1">
Take the learner belief you wrote down in Session 1. Answer the two questions: what model does it show, and which part of the notional machine is missing? If you cannot name the missing part, the belief may be a slip, not a model (section 5).
</div>

<div class="qc" data-answer="c" markdown="0">
  <p class="qc-q">An Advanced Level learner (2017 syllabus) writes: "After a = 5, b = a, a = 7, b is 7." Which part of the notional machine is missing?</p>
  <ul class="qc-opts">
    <li data-key="a">That a variable can change its value</li>
    <li data-key="b">That the computer reads the program from right to left</li>
    <li data-key="c">That assignment copies the value at that moment, and does not link the two names</li>
  </ul>
  <div class="qc-why"><p>Answer: (c). The learner's model joins a and b, so a later change to a "flows" to b. The missing part is what assignment does: it copies the value 5 into b once. Changing a afterwards does not change b. Option (a): the learner already knows this, because they changed a to 7.</p></div>
</div>

## 3. Why a clear demonstration still loses learners

Most of us teach a new procedure by showing it: "Watch me. Click here, then here, then type this." To you, each step is obvious. To a beginner, one step can bring several new things at once: a new menu, a new word, a new keyboard shortcut, a new window.

Your learners hold all of that in {% include term.html t="working-memory" %}, the part of the mind that holds what they are thinking about right now. It has room for only a few new things at once.

<figure class="diagram" markdown="0"><img src="img/working-memory.svg" alt="Four slots of working memory are filled by one step of a fast demonstration: a new menu, a new word, a new shortcut and a new window. The teacher's next sentence and the next step have no room, so the learner can no longer follow." loading="lazy"><figcaption>When working memory is full, the next thing you say has nowhere to go.</figcaption></figure>

{% include term.html t="cognitive-load" text="Cognitive load" %} is how much a task asks working memory to hold at once. When the load is more than working memory can hold, the learner can no longer follow. They are not lazy and not slow. The demonstration asked too much at once.

**Count the new things in one step.** A teacher shows a Grade 7 class (Grades 6 to 9 material, 2018) how to save a document, and says all at once: "Press Control and S, choose Documents in the window, and type a name." For the teacher this is one step. For a beginner it holds four new things:

1. a keyboard shortcut: two keys pressed together;
2. a new window that opens over the work;
3. the idea of a folder, here called "Documents";
4. a file name, and the place to type it.

Four new things fill working memory. The teacher's next sentence has nowhere to go. Section 4 splits this step.

<div class="box mixups" markdown="1">
**"I explained it clearly, so they should understand."** Experts do not notice the steps they skip. A fluent teacher's "obvious" step can hide three new things. The learner sees only the result.

**"They did it with me, so they can do it alone."** Following a demonstration is not the same as being able to do it. The learner may have copied your clicks without building a model of what each click does.
</div>

In the session you watch a demonstration that is deliberately too fast, and you mark the moment you could no longer follow. Then you count the new things in that step. Most people stop following at a step that brought three or four new things together.

<div class="qc" data-answer="a" markdown="0">
  <p class="qc-q">You are showing a Grade 10 class how to make a new folder and save a file into it (competency level 5.2, syllabus implemented from 2015). Which change lowers the cognitive load most?</p>
  <ul class="qc-opts">
    <li data-key="a">Bring in one new thing per step, and let learners do each step before the next</li>
    <li data-key="b">Show the whole procedure faster, so that it ends before learners get tired</li>
    <li data-key="c">Explain the reason for each click while you are clicking</li>
  </ul>
  <div class="qc-why"><p>Answer: (a). Fewer new things at once means less for working memory to hold. Option (b) puts more into the same time. Option (c) adds talk on top of new actions, which raises the load at the moment it is already highest.</p></div>
</div>

## 4. Worked examples and fading help

A {% include term.html t="worked-example" %} is a problem solved step by step in front of the learner, with the reason for each step. It works better than a fast demonstration for two reasons. Each step is small, so working memory is not overloaded. And the learner sees the reasons, so they can build a model of the procedure, not only a memory of the clicks.

One worked example is not enough. With {% include term.html t="fading" %} (also called faded guidance), each new example gives less help, and learners do more of the steps themselves, until they do the whole task.

<figure class="diagram" markdown="0"><img src="img/fading.svg" alt="Three worked examples of the same four-step procedure. In example 1 the teacher does all four steps and explains why. In example 2 the teacher does the first two steps and learners do two. In example 3 the teacher does the first step and learners do three." loading="lazy"><figcaption>The help fades: each example hands more steps to the learners.</figcaption></figure>

**Two rules for a redesign:**

1. **Each step adds no more than one new thing.** If a step brings two new things, split it.
2. **Learners do more of each new example.** After the last example, they do a whole task alone.

**Rule 1, on the step from section 3.** The one overloaded step becomes four small ones. Learners do each step before the next.

| Step | What the teacher says | The one new thing |
|---|---|---|
| 1 | "Open the File menu and choose Save." | Where Save is |
| 2 | "A window opens. It asks two things: where to keep the file, and what to call it." | The save window |
| 3 | "Choose Documents. That is the folder where the file is kept." | A folder is a place for files |
| 4 | "Type a name that says what is in the file. Then choose Save." | A file has a name that you choose |

The keyboard shortcut is left out. It is one more new thing, so it waits for a later lesson.

**Both rules, in a redesign for Ordinary Level.** Grade 10, competency level 7.6 (relative and absolute references), syllabus implemented from 2015. Learners can already write a formula and copy it down. The one new idea is the dollar sign. The sheet has prices in A3 to A7 and a tax rate in B1. The tax goes in B3 to B7.

*Before, as a demonstration:* "Click B3, type `=A3*$B$1`, press Enter, and drag it down to B7." It is one sentence, and it works. But the new idea arrives with nothing to show why it is needed, and learners only watch.

*After, as three worked examples with fading help:*

| | What the teacher does | What the learners do |
|---|---|---|
| Example 1: tax, with the rate in B1 | Types `=A3*B1` in B3 and copies it down one row. B4 is wrong. Shows why: the copy changed B1 to B2. Adds the dollar signs, `=A3*$B$1`, and says what they do: they keep B1 fixed when the formula is copied. Copies it down again | Predict the result in B4 before each copy |
| Example 2: discount, with the rate in C1 | Types `=A3*C1` in C3 and copies it down one row | Find what went wrong, add the dollar signs, copy the formula down, and check one copied cell |
| Example 3: delivery charge, with the rate in D1 | Types the heading only | Do every other step |
| Then: a new sheet | Gives the task only | Do the whole task. Explain to a partner why the dollar signs are where they are |

The same pattern works without a computer: write the three examples on the board, cover the learners' steps, and let pairs complete them on paper.

<div class="box task" markdown="1">
Take the demonstration you brought. Count the new things in each step. Mark any step with more than one new thing, and split it. Then plan three examples with fading help. This is the start of Task 2 (section 8).
</div>

## 5. Misconceptions are models, not slips

Not every wrong answer is a misconception. Tell the two apart, because they need different teaching.

| | A careless slip | A {% include term.html t="misconception" %} |
|---|---|---|
| What it looks like | Different each time | The same wrong answer every time |
| Why it happens | Attention, haste, a typing error | A model that makes sense to the learner and predicts wrongly |
| Point it out, and... | The learner corrects it at once | The learner fits your correction into the old model, and the error comes back |
| What to do | Point it out | Find the model with a diagnostic question, then teach against the model |

<div class="box key" markdown="1">
Find the model with a diagnostic question. Then teach against the model, not just the answer.
</div>

## 6. Writing a diagnostic question

A {% include term.html t="diagnostic-question" %} is built so that a learner who holds a particular misconception gives a wrong answer you can predict. It meets three conditions:

1. **It aims at one named misconception.**
2. **A learner with that misconception gives an answer you can predict.**
3. **That answer looks different from a careless slip.**

**A weak question and a strong one.** For the belief "a copied formula stays exactly the same" (Ordinary Level Grade 10, competency level 7.6, syllabus implemented from 2015):

- *Weak:* "Do formulas change when you copy them? Yes or no." A learner can guess, and the answer tells you nothing about their model.
- *Strong:* "Cell C2 holds `=A2*B2`. You copy C2 into C3. Write the formula that is now in C3." A learner with the misconception writes `=A2*B2`. The correct answer is `=A3*B3`. A slip looks different, such as `=A3*B2`, and the learner can fix it when you point it out.

More diagnostic questions from other bands:

| Band and syllabus version | Misconception | Diagnostic question | The answer that shows the misconception |
|---|---|---|---|
| Ordinary Level Grade 10, levels 3.1 to 3.3 (number systems), syllabus implemented from 2015 | A binary number is read like a decimal number | "Write the binary number 100 as a decimal number." | "100" or "one hundred". (It is 4.) |
| Ordinary Level Grade 11, level 12.1, syllabus implemented from 2016 | Wi-Fi and the Internet are the same thing | "The cable from the router to the wall is pulled out. The router stays on. What do the Wi-Fi bars on your phone show?" | "No bars." (The bars stay full: the phone still reaches the router. Only the Internet beyond it is gone.) |
| Grade 8. Grades 6 to 9 material, 2018 | An instruction outside a loop keeps watching | "This sprite has 'if touching edge, bounce' **before** a 'forever' loop that moves it. What does the sprite do at the edge?" | "It bounces." (The check ran once, at the start. The sprite moves to the edge and stays there.) |
| Advanced Level, 2017 syllabus | Assignment links two names | "a = 5, then b = a, then a = 7. What is b?" | "7" |

<div class="box task" markdown="1">
In the session: write one diagnostic question for a misconception from your own class, for your own band. Swap with a partner. Your partner predicts the answer a learner with that misconception gives. If your partner cannot predict it, change the question until they can.
</div>

<div class="box lens" markdown="1">
**You hold mental models too.** Experienced teachers often hold a model of learning: "If I explain clearly, they will understand." Sections 3 and 5 show where that model predicts wrongly. A clear explanation can still overload working memory, and it can be fitted into the wrong model. Testing your own model with a new case is the same move you make with your learners.
</div>

<div class="qc" data-answer="b" markdown="0">
  <p class="qc-q">Which question is diagnostic for the belief: "When I delete a photo I sent, it is removed everywhere"?</p>
  <ul class="qc-opts">
    <li data-key="a">"Is a deleted photo gone? Yes or no."</li>
    <li data-key="b">"You send a photo to a friend, and your friend saves it on their phone. Then you delete it from your own phone. Who still has it?"</li>
    <li data-key="c">"Define deletion."</li>
  </ul>
  <div class="qc-why"><p>Answer: (b). The friend still has their saved copy. A learner with this belief answers "nobody", and you can predict that. The question says what each person did, so the answer does not depend on which messaging app is used. Option (a) can be guessed. Option (c) tests a definition, not the model.</p></div>
</div>

## 7. Today's session

The session runs in class at NIBM and live on Microsoft Teams at the same time. Every activity has a way to take part online.

The three opening questions in part 1: "While a document is open, where is it?", "After x = x + 1, what happened to the old value?" and "The Wi-Fi bars are full, but nothing loads. Why?" Answer them as your learners would, not as you would.

| Part | What we do | Session outcome | If you join online |
|---|---|---|---|
| 1 | Opening questions: answer three questions as your learners would (sections 1 and 2) | 1 | Type your three answers in the Teams chat |
| 2 | Mental models and the notional machine: read three learners' explanations in pairs (sections 1 and 2) | 1 | Pairs work in breakout rooms |
| 3 | Why demonstrations lose learners: mark where you stopped following (section 3) | 2 | Watch the shared screen. Type STOP in the Teams chat when you can no longer follow |
| | Break | | |
| 4 | Worked examples and fading: start redesigning your own demonstration (section 4) | 2 | Work on paper or in a file, and share in your breakout room |
| 5 | Misconceptions as models: write a diagnostic question, swap and predict (sections 5 and 6) | 3 | Swap in a breakout room, or post in the Session 2 Moodle forum |
| 6 | Exit check and independent study | 3 | Answer the check in the chat |

## 8. After this session: independent study

Eight notional hours, to complete before Session 3. Unit M2 has 15 independent study hours in all; the other seven follow Session 3. The readings and sheets are listed below the table.

| Task | Session outcome | Notional hours | What to do |
|---|---|---|---|
| Task 1: Mental models | 1 | 2 | Read the reading on mental models and the notional machine (1 hour). Then analyse four more learner explanations, on the Task 1 sheet: for each, the model the learner holds and the missing part of the notional machine (1 hour). Post your analysis on Moodle |
| Task 2: Worked examples | 2 | 3 | Read the reading on cognitive load and worked examples (1 hour). Redesign the demonstration you brought as three worked examples with fading help, using the two rules in section 4 (2 hours). Post your redesign on Moodle |
| Task 3: Diagnostic questions | 3 | 3 | Write three diagnostic questions for misconceptions you have seen in your own class, each with its band and syllabus version (1.5 hours). Post them in the Session 2 Moodle forum, and predict the misconception answer for two colleagues' questions (1 hour). Revise your own questions after the replies (0.5 hours) |
| | | **8** | |

**The readings.** Short research summaries for computing teachers, from the Raspberry Pi Foundation, about 1,000 words each. Read them on the publisher's site; your tutor also posts the links on Moodle.

- Task 1: [Alternative conceptions](https://static.raspberrypi.org/files/curriculum/quickreads/19-Pedagogy_Summary_Alternative_Conceptions_V3_2023.pdf) and [Code tracing](https://static.raspberrypi.org/files/curriculum/quickreads/14-Pedagogy_Summary_Code_Tracing_V4_2023.pdf), which describes the notional machine
- Task 2: [Cognitive load theory](https://static.raspberrypi.org/files/curriculum/quickreads/1-Pedagogy_Summary_Cognitive_Load_Theory_V14b_2023.pdf) and [Worked examples](https://static.raspberrypi.org/files/curriculum/quickreads/2-Pedagogy_Summary_Worked_Examples_V6_2023.pdf), which describes fading

**The sheets** for the session and for Task 1 are at the end of this page, as a PDF to print and a Word file to type into.

Keep all three. At the end of teaching week 4 you put them together into a short lesson segment for one misconception, which you can develop into your lesson package for assessment.

## 9. Checklists for your tasks

Use these before you post. Each one restates what the task asks, as points you can tick. They are for your own check, not a marking scheme.

**Task 1: each learner's explanation**

- I named the model: what the learner believes, in words the learner could agree with
- I named the part of the notional machine that is missing, not only "the learner is confused"
- I wrote a new case, and what this learner would predict for it
- I described what the learner believes, not a label for the learner

**Task 2: the redesign**

- I counted the new things in each step of my demonstration
- Each step now adds no more than one new thing
- In example 1, the teacher does every step and says why
- Each later example gives less help, and learners do more of the steps
- After the last example, learners do a whole task alone
- The redesign names its band and syllabus version

**Task 3: each diagnostic question**

- It aims at one named misconception, from my own class
- A learner with that misconception gives an answer I can predict, and I wrote that answer down
- That answer looks different from a careless slip
- It cannot be answered by guessing: it is not a yes-or-no question, and it does not ask for a definition
- It names its band and syllabus version
- I predicted the misconception answer for two colleagues' questions, and revised my own after the replies
