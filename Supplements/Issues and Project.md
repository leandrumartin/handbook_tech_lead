# GitHub Issues & GitHub Project

We use GitHub Issues and GitHub Project to track work on Open Source
with SLU products and projects. We are quite flexible in many aspects of
these tools, leaving many decisions to the Tech Lead and their teams.
There are a few program requirements for our use of these tools, though.

## GitHub Issues

GitHub Issues have two hard requirements. First, each Issue should have
a clear name and a clear and concise---about one sentence---description
of the outcome that is sought. This description should be written so
that it describes the value you are trying to implement while minimizing
any assumptions about how that value will be implemented in software.
This is a bit of an art, and templates can be helpful guides as you
practice. You are encouraged, but not required, to use either the "as
a---i need---so that" or the "given---when---then" template formats for
your Issue descriptions. Second, each Issue should have a set of
Acceptance criteria.

- Acceptance criteria (AC) should be listed using a checklist.

- AC indicates if work is complete on an Issue.

- AC should only describe items that are unique to this Issue.

- Each item should have exactly one acceptance criterion.

- Group related criterion under a parent criterion.

- Criteria can describe what to achieve or what to avoid.

- Criterion should describe the end state of the product.

- Criterion should be written as a statement that evaluates to TRUE or
  FALSE.

- PRs addressing Issues with unresolved AC should not be merged.

If the product has a standard set of criteria for all work, that should
be listed in the README, Developer Guide, or Contribution Guide for the
project to avoid duplicating them on every Issue. Acceptance criteria
should not be lists of tasks. Quite the opposite, describe the end state
you want to accomplish, and rely on the creativity of the development
team to find the best solution. If you have a complex issue, links to
documentation, examples of similar capabilities, or an idea for a
potential solution you can add a few notes in a separate section titled
"Developer Notes". You can also include a Testing Notes section with
suggestions for how to test the outcomes in automated ways. Exceptions
to these requirements are possible if you are working with an external
project. Discuss these preferences with the external organization and
client to determine whether these defaults for OSS projects make sense
in their context.

## GitHub Project

GitHub Project can be configured in a variety of ways. You have quite a
bit of latitude in how you configure the Project for your product. We do
have a few Acceptance Criteria for Project boards, though:

- It is publicly accessible.

- It contains at least the following columns (renamed as you see fit)

  - Ready

  - Work in Progress

  - Done

- The Ready column has a limit on the number of Issues in it that is no
  more than about triple the number of members of your team (including
  yourself).

- The Ready column is kept sorted by priority with the highest priority
  items at the top.

- The priority in the Ready to be Worked is managed by the Tech Lead.

- The Work in Progress has a limit on the number of Issues in it that is
  no more than the number of members of your team (including yourself).

- Issues are only moved to Done if the linked Pull Request has been
  merged into main.

You can create additional columns before, during and after the required
three columns. This will be determined by discussion with your team and
client about any special steps in your team's workflow for this project.
For example, you might have a large backlog of Issues you want to manage
from the Project, so you might add a Backlog column before your Ready
column. You may have a project that requires special attention to the UX
design, and may opt to split your Ready into "Work Defined" and "Work
Designed" phases. You might want to let colleagues start on new work
once the bulk of work is complete while you review it and make
refinements to it, so you could split Work in Progress into "In
Development" and "Under Review". You might have an especially technical
client who wants to review code changes after you have reviewed them,
but before merging them into main, so you could split Under Review into
"Developer Review" and "Client Review". You might be running a
production service with continuous deployment to multiple environments,
and decide you want to split Done into "Deployed to Test" and "Deployed
to Production".

No matter how many columns you end up with, make sure you take advantage
of the power of a Project. Use it to pay attention to limits in each
column, and don't let work get stuck at any phase. Use a small amount of
your regular team meetings to "walk the board", and check for items that
are at risk of not getting moved to Done before the end of the sprint.
Review the work that is Ready with your team to make sure they
understand it. Build confidence and engagement in your colleagues by
letting them pick from among the highest priority Issues. Review the
board with your client occasionally to make sure you are prioritizing
the right work, and so you can communicate with them the amount of work
the team is accomplishing.
