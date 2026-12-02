---
og_image: /assets/img/og/s03.png
session_code: S03
description: "Teaching so the right model forms: the five PRIMM steps, semantic waves, unplugged activities, taking turns with few devices, and analogies with their breaking points."
outcomes:
  - "Sequence a short programming or procedural activity through the five PRIMM stages, given a code fragment or procedure for their band, naming each stage and marking at least one point where the explanation moves from concrete to abstract and back."
  - "Design an unplugged activity for a named ICT concept, using only chalk, paper and learners, in which every learner has a role and the concept element the activity cannot show is stated."
  - "Organise pair or rotation work for a class of 40 learners with no more than five working devices, so that every learner has stated hands-on time and an off-device task with the same learning purpose."
  - "Construct an analogy for a named ICT concept, given the concept and a grade band, stating at least one point where the analogy breaks and the classroom move that teaches the break."
before:
  - "Your three diagnostic questions from Task 3, and the replies you received in the Session 2 Moodle forum"
  - "The number of working devices in one class you teach, and the number of learners in that class"
sheets:
  - { file: s03-a-primm, title: "Sheet S03-A: The PRIMM steps, as learners", use: "Part 2, and the start of Task 4", word: true }
  - { file: s03-b-binary-cards, title: "Sheet S03-B: Binary cards", use: "Part 3. Print on card and cut, or draw your own", word: false }
  - { file: s03-c-sorting-network, title: "Sheet S03-C: Chalk sorting network", use: "Part 3. Page 1 is the home version", word: false }
  - { file: s03-d-taking-turns, title: "Sheet S03-D: Taking turns, plan and role cards", use: "Part 4, and the start of Task 6", word: true }
  - { file: s03-e-design-sheet, title: "Sheet S03-E: Design sheet for an unplugged activity and an analogy", use: "Parts 3 and 5, and the start of Tasks 5 and 7", word: true }
---

In Session 2 you learned to find the model a learner holds. This session is about the next step: **teaching so that the right model forms in the first place**. It gives you four tools. Each one works with chalk and paper, and each one needs the ideas from Session 2.

1. **The PRIMM steps**: learners read and predict code before they write it. With them comes the **semantic wave**, the shape of a good explanation.
2. **Unplugged activities**: computing ideas taught with chalk, paper and learners.
3. **Taking turns**: a plan for 40 learners and five devices.
4. **Analogies with their breaking points**: a comparison, and the place where it stops working.

<div class="box tutor" markdown="1">
**Session 4 is in the same week.** It is a practical session, the accessibility and inclusive design workshop. **Bring one lesson plan from your own teaching**: on paper in class, or as a file if you join online. A missed practical session needs a documented make-up.
</div>

## 1. The PRIMM steps: read code before you write it

Many programming lessons start with a blank screen: "Write a program that..." A beginner has no model yet, so they copy, guess, or stop. {% include term.html t="primm" text="PRIMM" %} starts the other way round. Learners **read** working code and **predict** what it does before they write anything. The method comes from computing education research by Sentance, Waite and Kallia. Its name is made from the first letters of its five steps. Some writers call the steps stages.

<figure class="diagram" markdown="0"><img src="img/primm.svg" alt="Five steps in order: Predict (read the code and say what it will do, without running it), Run (compare the result with the prediction), Investigate (trace it, change one value, explain each line), Modify (change it to do something a little different), Make (write a new program with the same idea)." loading="lazy"><figcaption>The five PRIMM steps, always in this order.</figcaption></figure>

<div class="box key" markdown="1">
**Prediction comes first.** A learner who predicts before running shows you their model. When the run does not match, the learner wants to know why. That is the moment the model can change. The computer only shows the result. The learner compares it with the prediction, and you ask why the two differ. A learner who runs first just sees the answer.
</div>

**A worked sequence for Ordinary Level.** Grade 11, competency level 10.7 (basic iteration), syllabus implemented from 2016. The code is written in the pseudocode your class uses.

```
total = 0
FOR i = 1 TO 4
    total = total + i
NEXT i
PRINT total
```

| Step | What learners do | What it shows you |
|---|---|---|
| **Predict** | Each learner writes down what is printed, on paper, alone | A learner who writes 4 thinks `total` holds only the last value of `i`. A learner who writes 10 has the right model |
| **Run** | Run it on one device, or trace it by hand on the board with a {% include term.html t="trace-table" %} (columns `i` and `total`, one row per pass) | The result is 10. Learners compare it with their prediction |
| **Investigate** | Change `4` to `5` and predict again. Then explain what `total = total + i` does on each pass | Whether the model has changed, or the learner only remembers "10" |
| **Modify** | Change the program to print `total` on every pass, not only at the end | Whether they can place a line inside or outside the loop on purpose |
| **Make** | Write a new program that adds the even numbers from 2 to 10 | Whether they can use the idea in a new case |

**With no device at all,** the trace table on the board is the "run". It is slower than a computer, and that helps: every learner sees each step.

<div class="qc" data-answer="c" markdown="0">
  <p class="qc-q">Why does PRIMM ask learners to predict before they run the code?</p>
  <ul class="qc-opts">
    <li data-key="a">To save time on the computers</li>
    <li data-key="b">So that learners can copy the right answer from the screen</li>
    <li data-key="c">So that each learner's model shows before they see what the program does</li>
  </ul>
  <div class="qc-why"><p>Answer: (c). A prediction is a test of the learner's model, the same move as a diagnostic question in Session 2. If the learner runs first, the model never shows, and the wrong one can survive.</p></div>
</div>

## 2. Semantic waves: from the example to the idea and back

A good explanation moves. It goes down to a concrete example, back up to the general idea, and down again. Researchers in education (Maton, and others in computing education) call this shape a {% include term.html t="semantic-wave" %}.

<figure class="diagram" markdown="0"><img src="img/semantic-wave.svg" alt="A line rises and falls across six moments of one explanation: name the idea (general), an example (concrete), work it through (most concrete), the general rule (general), a new example (concrete), state the rule (general)." loading="lazy"><figcaption>One explanation, drawn as a wave.</figcaption></figure>

<div class="box mixups" markdown="1">
**High and flat.** All technical words: "Iteration is the repeated execution of a block of statements." Learners repeat the words but cannot use them.

**Low and flat.** All examples: one loop, then another loop, then another. Learners can copy each one but never see the general idea, so a new case defeats them.
</div>

**A wave, for the same idea.** "Iteration means doing the same steps again and again" (the idea). "Look at this loop. It adds 1, then 2, then 3, then 4" (an example, worked through). "So a loop repeats its block once for each value of the counter" (the general rule). "This new loop counts down from 10. What does it print?" (a new example). The explanation went down, up, and down again.

Look back at the PRIMM sequence above. "Predict" and "Run" are low: one program, one value. "Investigate" starts to rise: what does `total = total + i` do on **every** pass? "Modify" and "Make" go down again: a changed program, then a new one. Where your explanation gets stuck, it is usually because it stayed high or stayed low for too long.

<div class="box task" markdown="1">
Take one explanation you give in your own teaching. Draw it as a line: where does it go down to an example, and where does it go up to the idea? Mark the point where learners usually get lost. This is part of Task 4 (section 7).
</div>

## 3. Unplugged teaching

An {% include term.html t="unplugged-activity" %} teaches a computing idea with only chalk, paper and learners. It is not a second-best lesson for schools without a lab. Done well, it shows the idea more clearly than a computer does, because learners **are** the parts of the process and can see every step.

Every unplugged activity also leaves something out. So every one you design states **what it cannot show**. Otherwise the activity itself can become a new misconception.

| Activity | How it works | It teaches | It cannot show |
|---|---|---|---|
| Binary cards. Ordinary Level Grade 10, levels 3.1 to 3.3 (number systems), syllabus implemented from 2015 | Five cards with 1, 2, 4, 8 and 16 dots, face up or face down, make every number from 0 to 31 | Place value in base 2, and why each place doubles | How hardware really stores a bit |
| Chalk sorting network. Any band: it is not tied to one syllabus level | Six learners, each with a number card, stand in a row of six chalk boxes. In rounds 1, 3 and 5, boxes 1 and 2, 3 and 4, and 5 and 6 compare. In rounds 2, 4 and 6, boxes 2 and 3, and 4 and 5 compare. If the larger number is on the left, the two swap. After round 6 the row is in order | That a fixed set of comparisons can put any order of numbers into order | That most programs compare one pair at a time, one after another |
| Packet Post. Advanced Level, 2017 syllabus; Ordinary Level Grade 11, competency 12 (the Internet), syllabus implemented from 2016 | A message is cut into numbered slips. Classmates pass the slips across the room by different routes. The receiver puts them back in order | Messages travel in numbered pieces, by different routes, and are put back together | The speed and the size of a real network |

**Check the sorting network before you teach it.** Start with the numbers in reverse order, 6 5 4 3 2 1, the hardest start. After each round the row reads: 5 6 3 4 1 2, then 5 3 6 1 4 2, then 3 5 1 6 2 4, then 3 1 5 2 6 4, then 1 3 2 5 4 6, then 1 2 3 4 5 6. Six rounds sort any starting order of six numbers. Five rounds are not always enough.

<div class="box key" markdown="1">
Say what an activity cannot show. Then it does not become a new misconception. This is the same habit as teaching where an analogy breaks (section 5).
</div>

**Every learner has a role.** An unplugged activity where four learners act and thirty-six watch is a demonstration, not an activity. Give the watchers a job: predicting the next swap, checking the order, keeping the trace table.

**If you join online,** the activity is shown on camera. You take part at home with paper: cut five binary cards from a page, or draw the six boxes and move numbered slips through the six rounds.

## 4. Teaching with few devices: taking turns

Many classes have more learners than devices. Taking turns, or {% include term.html t="rotation" text="rotation" %}, is a plan that gives every learner stated hands-on time, and a task without devices that has the same learning purpose.

**An example: 40 learners, 5 devices, 10 groups of 4.**

| | Groups 1 to 5 | Groups 6 to 10 |
|---|---|---|
| Round 1, 15 minutes | At the devices, in roles: driver, navigator, checker, recorder | A task without devices, with the same purpose |
| Round 2, 15 minutes | A task without devices, with the same purpose | At the devices, in roles |

So each group has one 15-minute round at a device. Inside that round the four roles change about every 4 minutes, so each learner drives (uses the keyboard and mouse) once, for about 4 minutes. The **driver** types. The **navigator** says what to do next. The **checker** compares the result with the prediction. The **recorder** writes down what happened.

<div class="box mixups" markdown="1">
**"The others can copy notes while they wait."** That is busy work. The task without devices must have the **same learning purpose**. If the device task is to build a spreadsheet formula, the task without devices is to predict, on paper, what the formula gives for three rows, and then check those predictions in round 2.
</div>

<div class="qc" data-answer="a" markdown="0">
  <p class="qc-q">A class of 48 learners has 4 working computers and a 40-minute lesson. You use groups of 4 and spend 4 minutes on the opening. How many rounds does the class need, so that every group has one turn at a computer?</p>
  <ul class="qc-opts">
    <li data-key="a">Three rounds of 12 minutes: 12 groups, 4 at a time</li>
    <li data-key="b">One round, with all groups at the computers together</li>
    <li data-key="c">Twelve rounds, one group at a time</li>
  </ul>
  <div class="qc-why"><p>Answer: (a). 48 learners make 12 groups of 4. Four computers take 4 groups at a time, so the class needs 3 rounds. 36 minutes remain after the opening, so each round is 12 minutes. Inside its round, each learner drives for about 3 minutes. In the other two rounds, the group does tasks without devices. State these times in your plan.</p></div>
</div>

## 5. Analogies and where they break

An analogy explains a new idea by comparing it with something learners already know. Analogies are powerful, and they are also a common source of misconceptions. Every analogy stops matching the idea somewhere: its {% include term.html t="breaking-point" %}. If you never teach the breaking point, learners take the whole comparison as true.

| Analogy | It explains | Where it breaks | Classroom move |
|---|---|---|---|
| Main memory (random-access memory, RAM) is a desk. Ordinary Level Grade 10, competency 2 (computer hardware), syllabus implemented from 2015 | A working space for what is in use now | A desk keeps its papers overnight. Main memory loses everything when the power goes off. Work saved to storage stays | Ask: "What happens to the papers on the desk when the power goes off?" Then show it: type a document, switch off without saving |
| A variable is a box. Ordinary Level Grade 11, level 10.4 (data types), syllabus implemented from 2016; Advanced Level, 2017 syllabus | A named place that holds a value | A box can hold two things. A variable holds one. A new value replaces the old one | Store a second value in the variable. Ask: "What is in the box now?" |
| The Internet is the post. Ordinary Level Grade 11, competency 12 (the Internet), syllabus implemented from 2016 | Addresses and routes | The post does not cut a letter into numbered pieces that travel by different routes | Run the Packet Post activity (section 3) |

<div class="box metaphor" markdown="1">
**An analogy is like a bridge.** It takes learners from what they know to what they do not know yet.
</div>

<div class="box breaks" markdown="1">
A bridge has an end, and so does an analogy. Learners who keep walking after the end fall off. **The classroom move:** mark the end of every analogy you use. Say where it stops working, and give learners a case that shows it.
</div>

<div class="qc" data-answer="b" markdown="0">
  <p class="qc-q">You teach: "A variable is a box." What is the best next move?</p>
  <ul class="qc-opts">
    <li data-key="a">Stop using the analogy, because analogies cause misconceptions</li>
    <li data-key="b">Store a second value, and ask what is in the box now</li>
    <li data-key="c">Tell learners the analogy is exact</li>
  </ul>
  <div class="qc-why"><p>Answer: (b). Keep the analogy and teach where it breaks. A second value shows that a variable holds one value, and that a new value replaces the old one.</p></div>
</div>

## 6. Today's session

The session runs in class at NIBM and live on Microsoft Teams at the same time. Unplugged activities are shown on camera.

| Part | What we do | Session outcome | If you join online |
|---|---|---|---|
| 1 | Recall: predict the misconception answer for three diagnostic questions from the Session 2 forum | | Type your predictions in the Teams chat |
| 2 | The PRIMM steps as learners, then map the explanation as a semantic wave (sections 1 and 2) | 1 | Predict in the chat before the run. Trace on paper if you cannot run code |
| 3 | Unplugged teaching: try one, then design one for your band (section 3) | 2 | Design in a breakout room. Add one line: how a learner at home would take part |
| | Break | | |
| 4 | Few devices: plan the turns for a stated class (section 4) | 3 | Plan in a breakout room. Post the plan in the Session 3 Moodle forum |
| 5 | Analogies: build one for your band, with its breaking point (section 5) | 4 | Post your analogy in the chat |
| 6 | Exit check, and what to bring to Session 4 | 4 | Answer the check in the chat |

## 7. After this session: independent study

Seven notional hours. Weeks 3 and 4 each have two sessions, so these four tasks are due at the **end of teaching week 4**. Post each one in the Session 3 section of Moodle. The reading and sheets are listed below the table.

| Task | Session outcome | Notional hours | What to do |
|---|---|---|---|
| Task 4: The PRIMM steps | 1 | 2 | Read the reading on PRIMM and semantic waves (0.5 hours). Write a PRIMM sequence for a code fragment or procedure from your own band, with its syllabus version. Mark at least one point where the explanation goes down to an example and back up to the idea (1.5 hours). Post it on Moodle |
| Task 5: Unplugged | 2 | 2 | Design an unplugged activity for an idea from your own band. Give every learner a role, and state what the activity cannot show. Post it on Moodle |
| Task 6: Taking turns | 3 | 1.5 | Write a plan of groups and rounds for a real class you teach, with your real device count. State each learner's hands-on time and the task without devices. Post it on Moodle |
| Task 7: Analogy | 4 | 1.5 | Write an analogy for an idea your learners find hard. State where it breaks, and the classroom move that teaches the break. Post it on Moodle |
| | | **7** | |

**The reading** for Task 4: two short research summaries for computing teachers, from the Raspberry Pi Foundation, about 1,000 words each, on the publisher's site: [PRIMM](https://static.raspberrypi.org/files/curriculum/quickreads/11-Pedagogy_Summary_PRIMM_V4_2023.pdf) and [Semantic waves](https://static.raspberrypi.org/files/curriculum/quickreads/6-Pedagogy_Summary_Semantic_Waves_2025_en-gb.pdf). Your tutor also posts the links on Moodle.

**The sheets** for the session, and the starts of Tasks 4 to 7, are at the end of this page, as a PDF to print and, where you write on them, a Word file to type into.

**Your Unit M2 lesson segment, also due at the end of week 4.** Put your Session 2 and Session 3 work together into a 20-minute lesson segment for **one** misconception from your own band: the diagnostic question that finds it (Task 3); a worked example with fading or a PRIMM sequence (Task 2 or Task 4); one unplugged or few-device activity (Task 5 or Task 6); one analogy with its breaking point (Task 7); and the changes you make in Session 4. It gets feedback only, not a mark, and you can develop it into your lesson package for assessment. It needs no new hours: it puts together work already counted. Upload it to the Session 3 section of Moodle.

## 8. Checklists for your tasks

Use these before you post. Each one restates what the task asks, as points you can tick. They are for your own check, not a marking scheme.

**Task 4: the PRIMM sequence**

- It uses a code fragment or procedure from my own band, with its syllabus version
- It has all five steps, in order: Predict, Run, Investigate, Modify, Make
- Learners write their prediction, alone, before anything runs
- Investigate asks learners to trace the code, change one value, or explain a line
- Modify changes the program a little; Make asks for a new program with the same idea
- I marked at least one point where the explanation goes down to an example and back up to the idea

**Task 5: the unplugged activity**

- It teaches a named idea from my own band, with its syllabus version
- It needs only chalk, paper and learners
- Every learner has a role, including those who watch
- I stated what the activity cannot show

**Task 6: the taking-turns plan**

- It is for a real class I teach, with the real number of learners and working devices
- Every group has a turn at a device, and the opening time is counted
- The rounds add up to the length of the lesson
- Each learner's hands-on time is stated in minutes
- At a device, learners have roles, and the roles change
- The task without devices has the same learning purpose: no copying notes while waiting

**Task 7: the analogy**

- It is for an idea my learners find hard, from my own band, with its syllabus version
- It says what the analogy explains
- It states at least one point where the analogy breaks
- It gives the classroom move that teaches the break

**The lesson segment**

- It is about 20 minutes, for one misconception from my own band
- It has the diagnostic question that finds the misconception (Task 3)
- It has a worked example with fading, or a PRIMM sequence (Task 2 or Task 4)
- It has one unplugged or few-device activity (Task 5 or Task 6)
- It has one analogy with its breaking point (Task 7)
- It shows the changes I made in Session 4
