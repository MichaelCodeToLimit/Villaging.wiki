# Teams

Group helpers into a team with one leader:

> "make a team called builders with Bob as leader, add Alice and Rex"

Then **talk to the leader**. Its AI hands out the work, and the members do it at the same time.

- The leader can pass any job to a member: gathering, guarding, anything.
- For a build, the leader splits it into slices and everyone builds together.
- Ask the leader "what is everyone doing?" for a status report.

## Rules

- A helper is in one team at a time.
- A team needs at least two helpers to take jobs.
- The most helpers in one team is 5 by default (change `teams.maxSize`, 2 to 20). See [[Configuration]].
- If the leader dies, the team ends. If a member dies, the leader tells you and the team shrinks.

You can also manage teams without the AI using `/villaging team ...`. See [[Commands]].
