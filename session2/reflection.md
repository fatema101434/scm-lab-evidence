Q1. How do Issues and pull requests together support change control?



An Issue records the reason for a change and explains what needs to be done. A pull request proposes the actual changes through a separate branch and allows team members to discuss and review them before merging. Linking a pull request to an Issue helps the team track the change from the initial request to its completion.



Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The conflict happened because two branches changed the same file differently, so Git could not automatically decide which content should be kept. A team can reduce such conflicts by communicating regularly, pulling the latest changes, and making smaller commits. Team members should also avoid editing the same files at the same time whenever possible.



Q3. What would be lost if people merged straight into main without a pull request?



If people merged changes directly into the main branch without a pull request, the team would lose the opportunity to discuss and review changes before merging. Mistakes could enter the main branch without being checked by another person. It would also be harder to keep a clear record of who made or checked the changes and trace each change back to its original request.

