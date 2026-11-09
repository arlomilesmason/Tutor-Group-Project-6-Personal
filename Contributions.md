# Reflective Report: Fitbit Dashboard Team Project
In this report, I will reflect on my experience working as part of a team to develop an interactive Fitbit dashboard for the DATA2007 TAG project. The aim of our project was to create an R Shiny dashboard that allowed users to explore Fitbit data and compare their activity, sleep, heart rate, calorie expenditure and weight information with other users in a hypothetical friendship group.
My main responsibility was the Sleep section of the dashboard which involved carrying out exploratory data analysis (EDA), identifying useful sleep metrics, developing visualisations and building the sleep page in Shiny. While I owned this part of the dashboard, the project also relied heavily on our teams communication, shared functions and GitHub workflows. 
I will use Tuckman's (1965) stages of team development in my reflection, and discuss how we worked together as a team and how my own ideas were integrated into the project as well as what lessons I will take forward into future projects.

## Team Development and Collaboration
### Forming
At the beginning of the project, the team focused on understanding the assessment brief and exploring the Fitbit dataset. We discussed what kind of dashboard would be useful and how the different datasets could be used to answer interesting questions about user behaviour. We also discussed how this would be best made deciding that shiny would work the best for us as a team.
One of the first things we did was set up a GitHub repository so that everyone could work on the same project while developing their own sections independently. We also created dashboard wireframes and agreed on a modular structure that would allow different team members to work on different pages without constantly editing the same files. We also spent time creating a requirements document using the Easy Approach to Requirements Syntax (EARS). This contained both functional and non-functional requirements and helped us break down the assessment into specific features that the dashboard should provide. For example, we identified requirements around user filtering, data visualisation, usability, dashboard responsiveness and performance. The EARS document was extremely useful because it gave everyone a shared understanding of what we were trying to build. I took the lead on the sleep datasets and began carrying out exploratory data analysis on three sleep-related data files. This involved investigating sleep efficiency, total minutes asleep and sleep states to identify patterns that could later be incorporated into the dashboard.

### Storming
As development progressed, we started facing some challenges: Everyone was working in separate Git branches, which worked well initially because it allowed people to focus on their own tasks. I completed my sleep-related EDA work in my own branch before merging it into a shared EDA branch and later into the dashboard build branch. However, once development started moving faster, we began running into merge conflicts. One problem was that we were not always pushing changes as frequently as we could have or merging separate things which meant that multiple developers sometimes made changes to similar files without being aware of what others had already done. We also had situations where similar files were stored in different locations or functionality had effectively been copied between branches before being formally merged causing confusion later on when Git tried to combine all of our work.
One issue that affected several people involved the KPI box functionality. A shared KPI function was changed in another branch and, once merged, it broke parts of the dashboard that depended on it. Because the function was being used across multiple dashboard pages, a relatively small change had a much bigger impact than expected. It took communication between team members to work out what had changed and update our code accordingly. Although these issues were frustrating at the time, they helped me understand why source control processes are so important when multiple developers are working on the same project.

### Norming
As we became more familiar with both the project and each other's ways of working, collaboration became much smoother. The modular structure of the dashboard started to pay off because each dashboard page could largely be developed independently. The project used separate UI and server modules, which reduced the chances of people working on the same files at the same time. While working on the Sleep page, I was able to make use of functions created by other team members rather than writing everything from scratch. For example, I used the shared leaderboard and KPI box functions to maintain consistency across the dashboard. This meant that users would have a similar experience regardless of which section they were using. At the same time, I contributed improvements to shared functionality where required and made changes to ensure those components worked correctly with sleep-related metrics. One thing that I noticed during this stage was that our EARS requirements document had gradually become disconnected from the development process. Because it had been stored outside GitHub rather than within the repository, it became something we referred to less and less as development progressed. Whilst the document had been useful when planning the dashboard, it was not regularly reviewed. I ultimately think that the requirements exercise became more of a planning activity than a living document that actively guided development. If it had been included in GitHub alongside the rest of the project, it would have been much easier to revisit and update as the dashboard evolved.

### Performing
Towards the end of the project, the team worked much more efficiently and focused primarily on integration, testing and refinement.
My completed Sleep section included:
•	Sleep efficiency KPI cards.
•	Average minutes asleep KPI cards.
•	Sleep efficiency leaderboards.
•	Sleep distribution visualisations.
•	Sleep versus activity comparisons.
•	Sleep state breakdown charts.
•	User selection and date filtering.
The sleep dashboard combined information from 3 datasets and allowed users to compare their sleep behaviour with other participants. The page successfully integrated with the wider dashboard alongside the activity, calories, heart rate and weight sections developed by the rest of the team.

## My Individual Contribution
My main contribution was the Sleep section of the dashboard. I carried out EDA on the sleep datasets in my branch which involved investigating sleep efficiency, total sleep duration and sleep-state data. Through this analysis I identified sleep efficiency as a useful metric for comparing users, which later became one of the dashboard's key features. I then developed the Sleep tab in Shiny, including both the user interface and server-side functionality.
Features that I implemented included:
•	Sleep efficiency calculations.
•	Sleep efficiency leaderboards.
•	KPI cards showing average performance.
•	Interactive sleep distribution charts.
•	Sleep versus physical activity scatter plots.
•	Sleep-state breakdown pie charts.
•	User-specific filtering functionality.
A large part of my work involved integrating my own analysis with components developed by other team members. Rather than creating separate versions of leaderboards and KPI cards, I reused existing shared functions and adapted them for the Sleep page. This taught me about collaborative development because even though I was responsible for my section, the final implementation relied heavily on code written by others and at the same time, my work needed to fit into the wider dashboard and support a consistent experience across the application. The most valuable experience I gained was probably learning how to work with Git branches, merge separate pieces of work together and deal with conflicts when multiple people's code interacted unexpectedly.

## Retrospective Reflection
Looking back, I think the project was a success overall. The team produced a working dashboard with multiple interactive features and successfully combined a large amount of independent work into a single application. There were several things that worked particularly well:
•	Dividing responsibility across dashboard sections.
•	Using GitHub for version control.
•	Creating wireframes before development.
•	Reusing functions across different modules.
•	Producing documentation to support development.
However, there were also several lessons learned. The biggest challenge was managing changes across multiple branches. In future, I think we could have reduced many conflicts by committing and pushing changes more frequently. We would also have benefited from pulling updates from the main branch more regularly and using pull requests more consistently before merging significant changes. The EARS requirements document is another area where I think we could improve. Creating the document was valuable, but because it was stored outside of GitHub it gradually became disconnected from the actual development process. Future projects would benefit from keeping all project documentation within the repository so it remains visible and can evolve alongside the codebase. If I repeated this project, I would:
•	Push and pull changes more frequently.
•	Use pull requests more consistently.
•	Improve communication around changes to shared functions.
•	Store requirements within the Git repository.
•	Regularly review requirements throughout development.
•	Schedule more integration testing before final delivery.

## Conclusion
Overall, this project gave me a much better understanding of how collaborative software development works in practice. While I improved my technical skills in R Shiny and data visualisation, the biggest lessons came from working as part of a team. Developing the Sleep section allowed me to take ownership of a complete feature while still depending on shared code and collaboration with others. Working with GitHub, resolving merge conflicts and integrating multiple people's work provided valuable experience. This also highlighted the importance of maintaining documentation alongside development. Although the EARS requirements document was useful when planning the dashboard, it became less influential once development began because it was not maintained within the repository. This is a lesson I will take forward into future projects. Ultimately, the project was a useful introduction to the realities of team-based software development and provided experience that will be valuable for both future university projects and professional data-focused roles.
