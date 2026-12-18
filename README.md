# Bureau of Halls: a micro-nation RDBMS simulation

A PostgreSQL database design that turns a university residence hall into a small simulated nation, with rooms as states, departments as countries, elected government roles, treaties between residents and factions, and a social-credit score with automatic penalties. The point was to push the rules of the simulation into the database itself, using constraints, stored procedures and triggers. This was our 5th-semester database systems team project.

![Entity-relationship diagram](ERD.png)

## Design highlights

- **Geography as a hierarchy.** Each user belongs to a room, and each room belongs to a department.
- **Treaties.** `Treaties` hold terms and a status (pending, active or expired). `TreatyParticipants` (composite key) and `TreatyFactions` link them to people and factions, and `Tasks` track the obligations a treaty creates.
- **Audit trail.** `SocialCreditHistory` is an append-only log of every score change, with a reason and a timestamp.
- **`ConductElection(dept_id)`.** A stored procedure that counts votes weighted by social credit and assigns the winner to a government role in one transaction.
- **`AutoPenaltyCheck`.** A trigger on `SocialCreditHistory` that issues a `Punishments` row when a score drops below a threshold.
- **Example queries.** Department health analytics, a one-query "citizen dashboard", a `WeightedElectionResults` view, and a self-join that detects conflicting task assignments.

## Files

- [`ERD.png`](ERD.png): the entity-relationship diagram.
- [`Bureau-of-Halls-A-Micro-Nation-RDBMS-Simulation-1.pdf`](Bureau-of-Halls-A-Micro-Nation-RDBMS-Simulation-1.pdf): the project presentation, covering the schema, procedures, triggers, queries and why we chose PostgreSQL.

## Team

Md. Samiul Islam, Khandakar Abu Talib Sifat, Muhatadi Bin Maruf and Sheikh Mosheul Akbar.
