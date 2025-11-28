# Appendix D: Frequently Asked Questions

## Getting Started as a Tech Lead

### Q: I\'ve never been a Tech Lead before. How do I know if I\'m ready for this role?

The Tech Lead role is designed as a learning experience. You don\'t need
to have all the answers on day one. What matters most is your
willingness to learn, your technical foundation, and your commitment to
supporting your team. The program provides training through BOLT,
ongoing support from staff, and peer learning opportunities. Many
successful Tech Leads started with limited leadership experience.

### Q: What\'s the difference between a Tech Lead and a Developer in this program?

Tech Leads have broader responsibilities including team leadership,
client relationships, architectural decisions, and product strategy.
Developers focus primarily on implementing features and contributing to
code quality. Both are professional roles with important
responsibilities. Tech Leads serve as senior technical voices and
primary team leaders, while developers contribute essential
implementation expertise.

### Q: How much time should I expect to spend on Tech Lead responsibilities?

Plan for 15-20 hours per week including coding, code reviews, team
meetings, client communication, and documentation. The workload varies
throughout the iteration, with more intensive periods around releases
and deliverable deadlines. Effective delegation and time management help
balance responsibilities.

### Q: What if I don\'t feel like a \"leader\"?

Leadership comes in many forms. You don\'t need to be extroverted or
authoritative to be effective. Focus on servant leadership -- supporting
your team\'s success, removing obstacles, and creating opportunities for
growth. Technical expertise combined with willingness to help others
succeed forms a strong leadership foundation.

## Working with Your Team

### Q: How do I handle a team member who isn\'t completing their work?

Start with a direct, empathetic conversation to understand what\'s
happening. There may be legitimate obstacles, misunderstandings about
expectations, or personal challenges. Work together to identify
solutions -- breaking down tasks, pairing for support, or adjusting
commitments. Document the situation and keep program staff informed. If
issues persist after you\'ve tried to help, escalate to program
leadership.

### Q: What if team members disagree about technical approaches?

Technical disagreements are normal and often productive. Facilitate
discussion of trade-offs, encourage team members to explain their
reasoning, and help the team evaluate options objectively. If consensus
doesn\'t emerge naturally, make a decision as Tech Lead, explain your
reasoning, and document the decision in an Architecture Decision Record.
Sometimes the best decision is trying an approach and learning from the
results.

### Q: How much should I code versus lead?

Balance both. You should make regular code contributions to maintain
technical credibility and understand the codebase deeply, but avoid
becoming the team\'s primary implementer. Aim for roughly 40-50% of your
time on coding and technical work, with the remainder on leadership,
coordination, and strategic activities. Delegate implementation work
that helps team members grow.

### Q: How do I give constructive feedback without discouraging team members?

Start with what\'s working well. Be specific about issues and explain
why they matter. Focus on the code or behavior, not the person. Ask
questions to understand their thinking. Offer specific suggestions
rather than just pointing out problems. Consider pairing to work through
complex issues together. Remember that feedback is about helping people
improve, not demonstrating your expertise.

### Q: What if I don\'t know the answer to a technical question?

Say so honestly. \"I don\'t know, but let\'s figure it out together\" is
a perfectly acceptable response. Model learning by researching
solutions, consulting documentation, and asking for help when needed.
Admitting what you don\'t know builds trust and creates a culture where
learning is valued over pretending to have all the answers.

## Client Relationships

### Q: My client wants features that aren\'t realistic within our timeline. How do I handle this?

Be honest about constraints while remaining solution-focused. Explain
technical realities clearly, present options with trade-offs, and work
together to prioritize what delivers the most value. Break large
requests into phases. Sometimes clients need education about software
development realities. Keep program staff informed of scope challenges.

### Q: The client rarely responds to my messages. What should I do?

Try different communication channels and times. Some clients prefer
scheduled meetings over asynchronous messages. Involve program staff --
they may have insights about the client\'s situation or can help
facilitate better communication. Document your communication attempts.
If engagement remains minimal, escalate to program leadership who can
intervene if necessary.

### Q: How technical should I be in client communications?

Adapt to your client\'s technical background. Focus on capabilities,
impacts, and business value rather than implementation details unless
the client specifically wants technical depth. Use analogies and
examples to explain complex concepts. Check for understanding and invite
questions. The goal is shared understanding, not impressing them with
jargon.

### Q: What if the client and my team disagree about priorities?

Your role is to synthesize these perspectives. Help the client
understand technical constraints and risks. Help your team understand
user needs and business priorities. Look for solutions that address both
concerns. Sometimes you need to make difficult decisions -- document
your reasoning and ensure all parties understand the trade-offs.

## Technical Questions

### Q: How much architectural planning should I do upfront?

Enough to start confidently, but not so much that you delay progress.
Focus on early architectural decisions that are difficult to change
later. Plan to iterate and refine architecture as you learn more.
Document major decisions with Architecture Decision Records. Balance
ideal solutions with practical constraints and delivery timelines.

### Q: Should we write tests for everything?

Focus on test coverage that provides value. Prioritize testing critical
functionality, complex business logic, and areas prone to bugs. Balance
comprehensive testing with development velocity. Aim for sufficient
confidence in code quality without perfect coverage. Set team standards
for acceptable test coverage and enforce them consistently.

### Q: How do I manage technical debt?

Document technical debt as you identify it. Allocate time in each sprint
to address important debt. Prevent new debt through good code review
practices. Balance shipping features with maintaining code quality. Not
all technical debt needs immediate attention -- prioritize based on
impact to development velocity and system stability.

### Q: When should I refactor code versus leaving it alone?

Refactor when improving code clarity, maintainability, or performance in
areas you\'re actively working on. Follow the \"boy scout rule\" --
leave code better than you found it. Avoid large refactoring efforts
that delay feature delivery unless technical debt seriously threatens
progress. Incremental improvements often work better than big rewrites.

## Program Navigation

### Q: When should I escalate issues to program staff?

Keep program leadership informed of all significant project
communications so they have context if escalation becomes necessary.
Escalate immediately for serious client relationship problems, team
member behavior concerns, technical problems beyond your capability,
resource needs, timeline risks threatening deliverables, or conflicts
affecting team function. When in doubt, err on the side of
overcommunication.

### Q: Can I adjust program requirements to fit my project\'s specific needs?

Some flexibility exists, but discuss adjustments with program staff
rather than making unilateral changes. The requirements are designed
based on years of experience. If requirements and reality conflict,
communicate with program staff to find workable solutions. Sometimes
what seems like an inflexible requirement has important purposes you may
not initially recognize.

## Open Source Best Practices

### Q: How do I attract external contributors to my project?

Start with excellent documentation -- clear README, contribution
guidelines, and good first issues. Respond promptly to issues and pull
requests. Build visibility through blog posts, social media, or
presentations. Make contributing easy with clear setup instructions and
welcoming tone. Remember that building community takes time and
consistent effort.

### Q: What if an external contributor submits low-quality code?

Provide constructive feedback explaining what needs improvement and why.
Offer to help improve the contribution through code review discussion or
pairing. Sometimes declining a contribution is appropriate if it
doesn\'t align with project direction -- be respectful and explain your
reasoning. Balance maintaining quality with welcoming community
participation.

### Q: How do I choose the right open source license?

Consult with program staff and your client about license requirements.
For most projects, permissive licenses like MIT or Apache 2.0 work well.
Consider whether you want to require derivative works to remain open
source (copyleft licenses like GPL) or allow proprietary use (permissive
licenses). OSI-approved licenses are required. Document your license
choice clearly.

### Q: What if someone forks my project and takes it in a different direction?

This is a feature of open source, not a bug. Forks can indicate healthy
project interest. Focus on making your project the best version it can
be. Sometimes forks eventually merge improvements back. Other times they
serve different use cases. Community building and clear project vision
help maintain your project\'s identity.

### Q: How do I handle toxic community behavior?

Act quickly and decisively. Reference your Code of Conduct. Address
problematic behavior directly and professionally. Remove comments that
violate community standards. Ban repeat offenders if necessary. Document
incidents. Consult program staff for serious situations. Protecting
community health is essential for sustainable projects.

## Product and Project Management

### Q: How detailed should my Product Strategy be?

Detailed enough to guide future teams while remaining flexible enough to
adapt to changing needs. Include problem definition, user needs,
technical approach, and evolution principles. Focus on the \"why\"
behind decisions, not just the \"what.\" The golden rule: write for your
past self six months ago -- what would you have needed to know?

### Q: What if we\'re not going to finish everything we planned?

This is normal in software development. Focus on delivering the most
valuable working software possible. Communicate scope adjustments to
stakeholders early. Maintain quality even if scope decreases. Document
what was completed, what remains, and recommendations for future work.
Delivering polished, partial functionality beats rushing to complete
everything poorly.

### Q: How do I know if we\'re making good progress?

Track both quantitative metrics (velocity, completed issues, test
coverage) and qualitative indicators (team morale, code review quality,
client satisfaction). Regular demos of working software provide concrete
evidence of progress. Listen to team feedback during retrospectives. If
progress feels stuck, examine obstacles and adjust your approach.

### Q: Should I use Agile/Scrum/Kanban/other methodology?

The program uses a sprint-based agile approach as a foundation. Adapt
specific practices to fit your team\'s needs. What matters is regular
delivery of working software, continuous improvement, and team
collaboration -- not rigid adherence to specific methodology rules.
Experiment with practices and keep what works for your team.

## Career and Professional Development

### Q: How do I talk about this experience in job interviews?

Focus on professional responsibilities and outcomes. Discuss technical
decisions you made, teams you led, and software you delivered. Emphasize
your role in product strategy, architectural decisions, client
relationships, and team development. Treat this as professional
experience -- because it is. Use specific examples that demonstrate your
capabilities.

### Q: What if I want to pursue management versus technical tracks?

The Tech Lead role develops skills valuable for both paths. For
management tracks, emphasize team leadership, stakeholder communication,
and organizational skills. For technical tracks, emphasize architectural
decision-making, code quality leadership, and technical strategy. Both
benefit from the product management and project coordination experience
you\'re developing.

### Q: Should I continue contributing to my project after the iteration ends?

Consider it based on your interests, time availability, and career
goals. Continued contribution can strengthen your portfolio and maintain
relationships with clients and community. However, successful handoff
means the project can continue without you. Make this decision based on
what serves your professional development goals.

### Q: How do I build a strong portfolio from this experience?

Document your major projects with emphasis on your role and impact.
Maintain an active GitHub profile with quality contributions. Write
about your experience through blog posts or technical articles. Present
at conferences or meetups. Collect testimonials from team members and
clients. Focus on telling a coherent story about your technical
leadership capabilities.

## Common Challenges

### Q: I feel like I\'m doing everything wrong. Is this normal?

Absolutely normal. Leadership involves navigating ambiguity and making
decisions without perfect information. Everyone feels uncertain at
times. Focus on learning from each experience, seeking feedback, and
improving continuously. Use your support network -- program staff,
fellow Tech Leads, and your team. Growth often feels uncomfortable.

### Q: How do I avoid burnout?

Set boundaries. You don\'t need to be available 24/7. Delegate
effectively rather than trying to do everything yourself. Take breaks
and maintain perspective. Communicate when you\'re struggling. Use your
support network. Remember that sustainable pace matters more than heroic
efforts. Your wellbeing directly affects your team\'s success.

### Q: What if my team\'s velocity is much lower than other teams?

Every team and project is different. Focus on your team\'s progress and
improvement rather than comparing to others. Consider complexity of
work, team experience level, and project constraints. Use retrospectives
to identify obstacles and improvement opportunities. Sustainable,
consistent progress matters more than competitive velocity.

### Q: I made a bad decision. What now?

Acknowledge it, learn from it, and adjust course. Good leadership
includes recognizing and correcting mistakes. Discuss what happened with
your team and stakeholders. Document what you learned. Most decisions
aren\'t permanent -- you can iterate and improve. Your response to
mistakes matters more than avoiding them entirely.
