- We work on a 2-week sprint cycle

  - Teams must have a pool of available work to start immediately at the
    beginning of the sprint cycle, 6 p.m. Monday, so their team can
    start work

  - Developers need to raise a functional PR by the end of week 1 of the
    sprint, 4:10 p.m. Monday,

  - The work at the end of sprint 1 PR will likely need revisions for a
    variety of reasons

  - Developers need to get a fully functional PR merged by the end of
    the sprint (Monday 4:10 p.m. of week 2)

  - All student Developer PRs should be merged or closed before the
    start of a new sprint

- Tech Leads should never merge a PR just because sprint is ending, the
  work must be worth merging

  - The work must fully resolve the Issue the Developer addressing

  - Tech Leads should only merge fully functional PRs

  - The work should improve the codebase and basic software engineering
    standards must be met

- When Tech Leads should use the GitHub \"Review changes\" for each PR

  - A review should be started as soon as possible

    - Acknowledge the open PR with 24 hours of it being opened

    - later than 48 hours after the PR is opened or updates have been
      made

  - If a change is required then use the GitHub \"Review Changes \>
    Request Changes\"

  - A \"Comment\" does not count as a review, as the PR will show as
    \"waiting for review\"

  - Follow the good practices of a code review

- If a Tech Lead has a conversation with a Developer or their team about
  the project, then the conversation needs to be documented:

  - For conversations about specific Issues, edit or add add comments to
    the Issue

  - For conversations about a PR, add a review or a comment to the PR

  - For conversations about other topics, document it in Slack, or in a
    team notes document

- If work cannot be completed by the end of the sprint, do not merge it

  - If it is because significant effort has been made by the Developer,
    but a viable technical solution is outside the ability of the
    Developer, then the Tech Lead should continue development work and
    the Developer will get course credit for the work

  - If it is because the Developer did not put forth appropriate level
    of effort, then if the Developer can get the work in the PR merged
    (by making it functional) before the end of Wednesday following they
    get 70% credit

  - If it is because the work is almost done by Wednesday, but just
    needs a few tweaks, the Tech Lead can finish the small amount of
    work remaining to merge the PR on Thursday.

  - If it is because the work done by the Developer is completely
    valueless, close the PR without merging; the student Developer will
    not get credit (and hopefully learn to do better in the future)

- If during week 2 the Tech Lead and Developer determine that the Issue
  is too big to complete in the remaining time, the Tech Lead should
  rescope the work

  - The rescope work should be done by Wednesday of week 2

  - The work that is removed from the active Issue should be moved to a
    new Issue

  - The rescoped work should still be merged at the end of the sprint,
    but if the work is not complete, it should be put behind a feature
    flag (possibly created by the Tech Lead)

  - The new Issue should include a requirement to remove the feature
    flag, or otherwise make the original PR fully active

- Tech Leads are welcome to push changes to the Developer\'s branch

  - Don\'t do the work for them

  - Contributions can be supplements (like a feature flag)

  - Contributions can guidance that can be repeated in other areas of
    the PR

- When working with external clients

  - You can send a PR directly to the upstream repo

  - If the upstream repo/project has a different work cadence, we can
    use our downstream forked repo to manage our work cadence
    requirements

  - When working on larger pieces of work,

    - the team can open a feature branch on our downstream fork,

    - the Tech Lead can make smaller Issues in our downstream repo

    - each of the smaller issues can be merged into the feature branch
      on a regular sprint cadence.

    - the Tech Lead can merge the feature branch when it is complete

  - The downstream repo should be merged with the upstream repo as
    frequently as possible to ensure they don\'t drift too far apart

  - The Tech Lead is responsible for getting the downstream repo merged
    with the upstream repo

  - When merging the downstream with the upstream repo there may be
    conflicts that will need to be resolved that may require meeting
    with the upstream repo owners
