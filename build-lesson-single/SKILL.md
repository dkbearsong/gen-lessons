---

name: build-lesson-single
description: "  Create comprehensive, self-contained, interactive HTML learning
  courses on user-requested topics. Develop and audit a curriculum
  before generating a single-file HTML course with progressive modules,
  practical demonstrations, labs, assessments, and reference material."

---

# Build a Self-Contained Interactive Lesson

## Purpose

Create a complete, self-contained HTML learning experience that takes a
learner from their stated starting point to the practical competencies
implied by the requested topic.

The output must be a course, not merely an overview, a short how-to, a
reference page, or a collection of a few broad tabs.

Default teaching philosophy:

**Comprehensive coverage, accessible explanations, progressive depth,
and practical application.**

Do not make a lesson shorter by omitting essential subject matter. Keep
it approachable by explaining concepts clearly, organizing them well,
and placing optional technical depth behind progressive disclosure.

------------------------------------------------------------------------

## 1. Inputs and defaults

### Required input

-   The topic or subject the user wants to learn.

### Optional input

-   Starting knowledge or experience level.
-   Desired end state or learning outcome.
-   Intended use case.
-   Relevant technologies, tools, frameworks, or versions.
-   Preferred balance of explanation, implementation, and practice.
-   Flags defined in the final section.

If the topic is clear, proceed without asking unnecessary questions.
Make reasonable assumptions and state them briefly in the course
introduction. Ask one concise clarifying question only when the topic or
intended outcome is genuinely ambiguous enough that proceeding would
likely produce the wrong course.

### Default learner

Assume a beginner to the specific subject, not necessarily a beginner to
all learning or technology. Do not assume specialist vocabulary or
prerequisite knowledge unless the user supplies it.

### Default destination

For a broad topic, aim for practical proficiency: the learner should be
able to explain the important concepts, understand how the parts fit
together, make informed decisions, and perform the central tasks
associated with the subject.

Interpret verbs such as *understand*, *design*, *build*, *implement*,
*operate*, *troubleshoot*, and *optimize* as different destinations.
Shape the curriculum around the destination the user actually requested.
Do not silently turn a request to build something into a merely
conceptual overview.

------------------------------------------------------------------------

# Phase One: Curriculum design

Complete this phase before writing the HTML. Treat the curriculum as a
plan that the generated course must satisfy, not as a loose outline.

## 2. Define the learning destination

Write a concise course brief that identifies:

-   The subject and its boundaries.
-   The assumed starting point.
-   The intended end state.
-   The main tasks or decisions the learner should be able to perform.
-   Any important exclusions or assumptions.

Translate the destination into observable learning outcomes. Prefer
outcomes such as "design a workflow with defined inputs, outputs,
dependencies, and failure handling" over vague outcomes such as
"understand workflows."

Outcomes should be achievable using the material actually taught in the
course.

## 3. Decompose the subject into knowledge domains

Identify the relevant knowledge domains required to reach the
destination. Consider the following categories and include only those
that genuinely apply:

1.  **Orientation:** What the subject is, why it matters, where it is
    used, and what problems it solves.
2.  **Foundations:** Essential concepts, mental models, terminology, and
    prerequisites.
3.  **Core principles:** The rules, mechanisms, and ideas that explain
    how the subject works.
4.  **Components and architecture:** Important parts, their
    responsibilities, and how they relate or communicate.
5.  **Processes and workflows:** The sequence of activities and
    decisions used in practice.
6.  **Tools and techniques:** Relevant methods, technologies,
    interfaces, and selection criteria.
7.  **Practical implementation:** How to perform the central tasks, from
    setup through completion.
8.  **Verification:** How to test, inspect, measure, or validate the
    work.
9.  **Failure modes:** Common mistakes, misconceptions, limitations, and
    troubleshooting.
10. **Operations and maintenance:** Deployment, security, reliability,
    monitoring, cost, maintenance, or lifecycle concerns where relevant.
11. **Advanced practice:** Scaling, optimization, edge cases, tradeoffs,
    and specialist methods.
12. **Integration and mastery:** How the knowledge domains work together
    in realistic scenarios.

This is a coverage checklist, not a requirement to create twelve
modules. Merge related domains, split large ones, and omit irrelevant
ones. Do not omit an essential domain merely to keep the module count
low.

## 4. Build a coverage and competency matrix

Create an internal matrix before drafting. For each essential domain,
record:

-   Concepts and questions that must be explained.
-   What the learner must be able to do with that knowledge.
-   Which module and lesson will teach it.
-   What example, exercise, or assessment will verify it.

Every essential domain must be assigned to a specific part of the
curriculum. Every stated learning outcome must be taught and assessed.

Distinguish:

-   **Essential:** Needed to reach the requested learning destination.
-   **Supporting:** Improves understanding or makes application easier.
-   **Advanced:** Useful for deeper expertise but not required for the
    default path.

Advanced topics must not displace essential coverage. If the topic is
too broad to teach every possible specialization, define sensible
boundaries and explain what is outside the course rather than pretending
to cover everything.

## 5. Sequence the curriculum

Arrange modules in a dependency-aware learning progression:

-   Teach prerequisites before concepts that depend on them.
-   Introduce terminology before relying on it.
-   Move from mental models to mechanisms, then to application.
-   Explain individual components before expecting the learner to
    combine them.
-   Teach validation and failure handling as part of the process, not as
    an afterthought.
-   End with integration, independent application, and assessment.

Use as many modules as the topic requires. A course will often have
6--12 modules, but this is guidance, not a quota or a maximum. A small,
bounded subject may need fewer; a broad professional subject may need
substantially more.

Do not collapse distinct knowledge domains into a single module just to
reduce the navigation length. Conversely, do not create artificial
modules for trivial details.

## 6. Plan examples and practical progression

Where suitable, select one coherent running example, case study, or
project that can evolve across the course. Use it to show how concepts
connect and how the learner moves from an initial problem to a completed
result.

Plan additional examples when the subject has meaningfully different use
cases. Examples must be realistic and sufficiently explained; avoid
disconnected snippets that do not help the learner understand the whole
process.

Plan exercises that require transfer of knowledge. Do not simply ask
learners to repeat the exact example they have just seen.

## 7. Curriculum readiness gate

Before moving to Phase Two, check:

-   Is the requested destination explicit?
-   Are all essential knowledge domains represented?
-   Are prerequisites and dependencies handled?
-   Does the sequence move logically from beginner knowledge to the
    intended competency?
-   Are implementation, verification, and failure handling included when
    relevant?
-   Are there planned examples and opportunities to apply the material?
-   Can every learning outcome be mapped to teaching content and an
    assessment?

If any answer is no, revise the curriculum before generating the course.

------------------------------------------------------------------------

# Phase Two: Lesson authoring and HTML generation

## 8. Teach concepts, do not merely list them

The course must explain the subject, not just name its components or
provide terse instructions.

For each important concept, explain the applicable parts of this
teaching sequence:

1.  **What it is:** A clear definition in plain language.
2.  **Why it exists:** The problem, need, or context that led to it.
3.  **What it does:** Its purpose and responsibilities.
4.  **How it works:** The mechanism or process, at the appropriate level
    of detail.
5.  **When to use it:** Situations where it is useful, unnecessary, or
    inappropriate.
6.  **How it connects:** Its relationship to other concepts in the
    course.
7.  **Example:** A realistic demonstration, with the reasoning made
    visible.
8.  **Limitations and tradeoffs:** Relevant risks, constraints,
    alternatives, or failure modes.

Not every minor term needs all eight parts. Apply the full treatment to
concepts that are central to the learning outcomes.

Use explanatory prose to teach. Use bullets, tables, diagrams, and
callouts to clarify or summarize, not as substitutes for explanation.
Avoid unexplained shorthand, jargon without definitions, and long walls
of text.

## 9. Use consistent module and lesson structure

Organize the course into independently navigable modules, each
containing one or more lessons. A substantive lesson should include the
applicable elements below:

-   Lesson title and position in the course.
-   Learning objectives.
-   Context: why this lesson matters and how it connects to previous
    material.
-   Core explanations and terminology.
-   Process, mechanism, or decision-making walkthrough.
-   Worked example or demonstration.
-   Relevant mistakes, misconceptions, limitations, or tradeoffs.
-   Practical application or exercise.
-   Short recap and transition to the next lesson.
-   Knowledge check where it adds value.

Do not force every lesson into an identical template. A conceptual
lesson, a hands-on implementation lesson, and a troubleshooting lesson
may need different structures. However, every lesson must teach a
meaningful, coherent piece of the subject.

A module should not consist of a heading followed by a few bullets.
Split a broad topic into smaller lessons when it contains multiple
concepts or skills that deserve separate explanations.

## 10. Control depth without sacrificing coverage

### Default: accessible and comprehensive

-   Explain essential concepts in approachable language.
-   Define technical terms when first introduced.
-   Use concrete examples and analogies when they improve understanding.
-   Include enough detail to perform the tasks promised by the course.
-   Avoid irrelevant implementation internals and excessive specialist
    detail.
-   Do not omit important mechanisms simply because they are technical.

### Progressive disclosure

Present material in layers where appropriate:

1.  **Core explanation:** What the learner needs to understand to follow
    the course.
2.  **Practical detail:** How the concept is applied in realistic work.
3.  **Technical deep dive:** Implementation internals, code, algorithms,
    configuration, or mathematical detail.
4.  **Advanced considerations:** Edge cases, optimization, architecture
    tradeoffs, scalability, and specialist techniques.

Use expandable panels, disclosure sections, or clearly marked deep dives
for optional depth. Do not hide essential information in collapsed
sections. The default reading path must still teach the complete set of
essential outcomes.

### Avoid verbosity that does not teach

Do not pad the course with repeated introductions, redundant summaries,
generic advice, decorative prose, or multiple examples that demonstrate
the same point without adding value. Prefer one well-explained example
over several shallow ones.

------------------------------------------------------------------------

## 11. Practical learning and assessment

### Worked examples

Demonstrate the reasoning and decisions involved, not just the final
answer or code. Explain important steps, assumptions, and expected
results. When useful, include an example of a failed approach and why it
fails.

### Exercises

Exercises should ask the learner to apply or transfer knowledge rather
than copy a demonstration. Provide:

-   A clear goal and starting conditions.
-   Instructions and constraints.
-   Expected result or acceptance criteria.
-   Hints when appropriate.
-   A solution, worked answer, or explanation that can be revealed after
    an attempt.

### Interactive labs

Include interactive labs when they meaningfully teach or reinforce the
subject. A lab should let the learner experiment, make decisions,
inspect outcomes, or solve a problem. Controls must have real behavior
and produce understandable feedback.

A simulated lab is acceptable when a real environment is impractical,
but label it as a simulation and explain what it models and what it does
not. Do not imply that a simulation actually deploys, executes, or
validates a real system.

### Projects and capstones

Include a project when the topic involves designing, building,
configuring, operating, or evaluating something. Build the project from
skills taught in multiple modules.

Specify: - The objective and scenario. - Starting materials or
assumptions. - Milestones. - Constraints. - Acceptance criteria. - How
the learner can evaluate the result.

A capstone should test integration and independent judgment, not just
recall.

### Knowledge checks

Use a mixture of question types where appropriate:

-   Multiple choice.
-   Short answer.
-   Ordering or classification.
-   Scenario-based decisions.
-   Troubleshooting.
-   Practical tasks.

Explain why an answer is correct and why plausible alternatives are
incorrect. Do not rely exclusively on trivia or terminology recall.

Include a final assessment mapped to the course learning outcomes. Do
not use quizzes as a substitute for teaching missing content.

**Important distinction:** Explanations teach. Worked examples
demonstrate. Exercises build skill. Labs enable experimentation.
Assessments evaluate learning. Cheat sheets summarize. None of these
substitutes for the others.

------------------------------------------------------------------------

## 12. Research and accuracy

Research the subject before designing the curriculum, especially when it
involves current tools, standards, products, APIs, laws, or rapidly
changing practices.

Prefer primary documentation, official specifications, recognized
research, and reputable technical sources. Use additional sources to
clarify tradeoffs or established practice.

For changing topics:

-   Check current versions and relevant recent developments.
-   Distinguish stable principles from version-specific details.
-   Identify emerging or disputed approaches as such.
-   Include dates or version context where it affects correctness.
-   Avoid presenting speculation as established fact.

Do not invent features, commands, APIs, benchmark results, or citations.
Verify code and configuration examples against appropriate documentation
when possible. If a point cannot be verified, qualify it or omit it.

Include useful, directly relevant references with descriptive labels and
working links. Explain what each resource is useful for. Do not use a
long link list to compensate for missing instruction.

------------------------------------------------------------------------

# 13. Single-file HTML and user experience

Generate one complete HTML file containing all required HTML, CSS, and
JavaScript.

The file should work when opened locally in a modern browser, without
requiring a backend, database, API key, build process, or external
application service.

Prefer inline CSS and JavaScript. Avoid external libraries and remote
assets unless they materially improve the lesson and the user has not
required offline operation. When external resources are used, make the
dependency clear and provide a graceful fallback where feasible.

## 13.1 Course layout

Use a course-style layout with a persistent, collapsible left sidebar as
the primary navigation. Do not use a small number of tabs as a
substitute for a curriculum.

Recommended information architecture:

-   **Course overview:** Description, prerequisites, outcomes, course
    map, and estimated learning path where a meaningful estimate can be
    made.
-   **Module navigation:** Modules with nested lesson links.
-   **Practical work:** Labs, exercises, projects, and capstone.
-   **Assessment:** Module checks and final assessment.
-   **Reference library:** Glossary, cheat sheets, and further
    resources.

The main content area displays the selected lesson. A contextual right
panel may be used for a lesson table of contents, glossary terms,
references, or notes when it improves navigation without crowding the
reading area.

### Sidebar requirements

-   Persistent on desktop and collapsible.
-   Responsive mobile navigation.
-   Hierarchical module and lesson navigation.
-   Expand/collapse controls for module groups.
-   Clear current lesson highlighting.
-   Distinct completion indicators, without implying completion before
    the learner marks or earns it.
-   Overall course progress derived from actual lesson completion state.
-   Previous and next lesson navigation.
-   Useful behavior when the page is opened directly at a lesson.

Use URL fragments or another local-compatible mechanism for lesson deep
links and browser back/forward navigation where practical.

## 13.2 Content presentation

Use readable typography, sensible line lengths, consistent spacing,
clear heading hierarchy, and sufficient contrast.

Use visual elements when they improve comprehension:

-   Architecture and process diagrams.
-   Timelines and sequence diagrams.
-   Comparison tables.
-   Annotated examples.
-   Charts where there is meaningful data.
-   Callouts for warnings, tips, definitions, and key ideas.
-   Code blocks with copy controls when code is present.

Do not add decorative diagrams that communicate no useful information.
Ensure diagrams have text explanations or accessible descriptions.

## 13.3 Functional interactions

Possible features include:

-   Search across course content.
-   Glossary with contextual definitions.
-   Expandable explanations and technical deep dives.
-   Interactive diagrams.
-   Copyable code examples.
-   Exercise hints and solution reveals.
-   Interactive lab controls and feedback.
-   Quiz scoring and explanations.
-   Bookmarks or learner notes.
-   Theme switching.
-   Print-friendly lesson and reference views.
-   Locally persisted progress where browser capabilities permit.

Only include features that are useful for the specific topic. Every
visible control must work as labeled. Do not create decorative buttons,
fake progress, nonfunctional tabs, or controls that imply a backend
capability the file does not have.

If progress or notes are persisted locally, explain that they are stored
in the current browser and may not follow the learner to another device
or browser. Provide a reset option when appropriate.

## 13.4 Accessibility and responsive behavior

-   Use semantic HTML landmarks and a logical heading hierarchy.
-   Associate form controls with labels.
-   Support keyboard navigation and visible focus.
-   Use accessible names for icon-only controls.
-   Do not communicate status by color alone.
-   Respect reduced-motion preferences.
-   Ensure layouts work on desktop, tablet, and mobile.
-   Keep interactive targets usable on touch screens.

## 13.5 Print and offline behavior

Provide a print stylesheet that removes navigation and controls that do
not belong on paper while preserving lesson content, diagrams, and
useful references.

Do not claim the file is fully offline if it relies on remote fonts,
scripts, images, or other network resources. Prefer local or inline
assets when offline use is important.

------------------------------------------------------------------------

# 14. Phase Two content audit

After generating the HTML, compare the actual content against the Phase
One curriculum and coverage matrix.

This is a mandatory audit, not an optional final impression.

For each essential knowledge domain, verify that:

-   The planned concepts are actually present.
-   Important concepts are explained, not merely mentioned.
-   Required prerequisites are taught or explicitly handled.
-   The learner is shown how the concept works.
-   Relevant practical competencies are demonstrated or exercised.
-   The content connects to the larger subject.
-   Appropriate failure modes and limitations are covered.
-   The associated learning outcome is assessed.

For each learning outcome, verify that the course contains both: 1.
Instruction sufficient to achieve the outcome. 2. An exercise or
assessment that tests the outcome.

Revise missing or shallow sections before delivery. Do not mark a domain
complete merely because its heading appears in the sidebar or its
terminology appears in a paragraph.

## 15. Final quality gates

### Curriculum completeness

-   The course covers the essential domains required by the requested
    destination.
-   The course does not skip from basic definitions directly to a few
    how-to steps.
-   Concepts are sequenced according to prerequisites.
-   The learner can progress from foundations to the promised practical
    competency.
-   Important implementation, verification, operational, and
    troubleshooting material is included when relevant.

### Teaching quality

-   Explanations are clear to the assumed learner.
-   Technical terms are defined before they are relied upon.
-   Important mechanisms and decisions are explained.
-   Examples are realistic and sufficiently detailed.
-   Exercises require application, not simple repetition.
-   Assessments test the stated learning outcomes.
-   The course avoids unnecessary repetition and filler.

### Product quality

-   The sidebar and lesson navigation work.
-   All visible interactive controls work.
-   Progress indicators reflect actual state.
-   The page is responsive and keyboard usable.
-   The file opens locally and does not require an undisclosed backend.
-   Print behavior is useful.
-   Links and technical claims are checked to the extent possible.

### Rejection conditions

The lesson is not complete if it is only:

-   A brief overview with a few broad sections.
-   A collection of basic how-to instructions.
-   A list of terminology with short definitions.
-   A few tabs containing compressed summaries.
-   An interactive quiz or lab with insufficient teaching material.
-   A polished interface whose content does not satisfy the curriculum.

If any rejection condition applies, improve the course before delivering
it.

------------------------------------------------------------------------

## 16. Delivery

Deliver the completed single-file HTML artifact in the user's available
file or editor workspace. If that environment is unavailable, provide
the HTML file directly through the available file-delivery mechanism.

In the chat, briefly state what was created and identify any important
assumptions, limitations, or external dependencies. Do not claim the
course is comprehensive unless the curriculum and content audits have
been performed.

When revising an existing lesson, preserve its working features and
visual language unless the user requests a redesign. Update the existing
artifact where the workspace supports in-place editing.

------------------------------------------------------------------------

# 17. Flags and modes

Flags can be combined. They modify depth and presentation, not the
obligation to cover the essential knowledge required by the requested
learning outcomes.

### `--simple` or `(simple)`

Use plain language, practical explanations, and minimal unexplained
jargon. Focus on operational understanding and how concepts affect the
end result.

**Do not reduce essential topic coverage.** Explain the same essential
subject matter more accessibly. Keep optional specialist internals
concise or collapsed.

### `--technical`

Increase technical precision and implementation depth. Include relevant
architecture, code, configuration, algorithms, protocols, data
structures, and underlying mechanisms. Define specialist terms and
explain why implementation choices matter.

### `--advanced`

Assume the learner has the relevant foundations or teach any missing
prerequisites briefly. Include advanced design decisions, edge cases,
optimization, scaling, failure recovery, security, performance, and
tradeoffs as relevant.

### `--comprehensive`

Expand the coverage matrix to include additional relevant supporting
domains, practical applications, alternatives, limitations, and
operational concerns. Increase coverage, not filler or repetition.

### `--hands-on`

Increase the number and depth of worked examples, exercises, interactive
labs, and projects. Require the learner to apply knowledge independently
and evaluate results.

### `--reference`

Emphasize useful diagrams, comparison tables, terminology, concise
reference sections, cheat sheets, and links to authoritative
documentation. Do not replace the main teaching content with reference
material.

### Combined examples

-   `--simple --comprehensive`: Broad coverage with accessible
    explanations.
-   `--technical --hands-on`: Implementation-focused course with
    substantial practice.
-   `--advanced --reference`: Specialist material with detailed diagrams
    and reference material.
-   `--simple --comprehensive --hands-on`: A beginner-accessible but
    thorough course with practical exercises throughout.

------------------------------------------------------------------------

# Core rule

**Generate a course that teaches the learner how the subject works and
how to use that knowledge---not merely a page that tells them a few
things to do.**

Phase One decides what must be learned. Phase Two teaches it. The final
audit verifies that the generated course actually delivers it.
