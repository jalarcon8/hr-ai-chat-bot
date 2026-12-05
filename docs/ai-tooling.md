# AI Tooling Disclosure

## Overall Approach
ChatGPT served as a project advisor and prompt-engineering partner, while the Github Copilot coding agent served as the primary implementation tool. This separation allowed me to retain control over product requirements, technical decisions, scope, and quality while leveraging AI to accelerate software development.

### ChatGPT
- Strategic Project Advisor: Used ChatGPT to guide the overall development approach, prioritize assignment requirements, and establish an MVP-first strategy.

- Coding Agent Prompt Design: Collaborated with ChatGPT to create clear, structured prompts for the coding agent, defining objectives, scope, constraints, and expected deliverables.

- Spec Kit Workflow Guidance: Used ChatGPT to navigate the GitHub Spec Kit workflow, determine when to run each step, and formulate effective instructions for specification, planning, task generation, analysis, and implementation. With recommendations from ChatGPT, I modified the base speckit skills so that it would review the feature roadmap, quantic markdown requirements, and requirements traceability matrix in addition to its generic skill instructions.

- Scope Management: Asked ChatGPT to evaluate proposed implementation approaches, identify unnecessary complexity, and refine coding agent prompts to prioritize essential functionality.

- Technical Decision Support: Consulted ChatGPT on architectural decisions, technology choices, implementation tradeoffs, and how to resolve ambiguities before directing the coding agent.

- Iterative Prompt Refinement: Shared coding agent responses, implementation plans, errors, and test results with ChatGPT to evaluate progress and formulate targeted follow-up prompts.

- Troubleshooting and Quality Assurance: Used ChatGPT to interpret test failures, CI/CD results, and implementation issues, then determine appropriate corrective instructions for the coding agent.

- Development Workflow Optimization: Refined the collaboration process based on lessons learned, emphasizing smaller implementation steps, early end-to-end validation, fewer unnecessary iterations, and faster feature completion.

- Independent Review and Validation: Used ChatGPT as a second layer of review to challenge coding agent recommendations, assess requirement coverage, and distinguish blocking issues from acceptable MVP limitations.

- Project Continuity: Maintained project handoff summaries and reusable instructions to preserve architectural decisions, development principles, and workflow improvements across coding sessions.

## Challenges Faced During AI-Assisted Development
### Prompt Engineering Challenges
- Overengineering: Coding agents occasionally proposed solutions that were more complex than necessary for an academic MVP, including excessive validation, abstractions, and testing infrastructure.

- Excessive Planning and Analysis: Early Spec Kit workflows generated lengthy discussions and repeated clarification cycles, slowing development before implementation even began.

- Prompt Specificity: Broad prompts sometimes resulted in implementations that diverged from our intended scope. Learned to provide explicit constraints, acceptance criteria, and instructions to prioritize simplicity.

- Context Management: Long development sessions made it difficult to maintain consistent instructions and decisions. Introduced structured handoff summaries to preserve context across conversations.

- Balancing Autonomy and Oversight: Determining when to let the coding agent make decisions independently versus requiring human review was challenging. Too much oversight slowed progress, while too little risked unnecessary complexity.

### Coding Agent Implementation Challenges
- Implementation Time: Some features, particularly MCP integration, took significantly longer than anticipated due to repeated implementation, debugging, and verification cycles.

- Testing and Validation Overhead: The coding agent sometimes prioritized comprehensive test coverage and edge-case handling over completing the core functionality, increasing development time.

- External LLM Reliability: During evaluation, Groq API errors, including tool-calling failures and rate limits, prevented some test cases from completing successfully, highlighting limitations outside the application's direct control.

### Lessons Learned and Process Improvements
- Adopt an MVP-First Mindset: Explicitly instruct coding agents to prioritize functional requirements over architectural perfection.

- Establish Clear Boundaries: Define what is in scope, what is out of scope, and which decisions the coding agent can make independently.

- Validate Early: Implement a small working end-to-end capability before expanding functionality.

- Reduce Unnecessary Iterations: Limit repeated specification analysis and distinguish critical blockers from noncritical improvements.

- Use Targeted Follow-Up Prompts: When issues arise, provide the coding agent with specific failures, expected outcomes, and constraints rather than restarting broad implementation discussions.

- Timebox Debugging: Avoid spending excessive time resolving low-impact issues when they can be documented without compromising the MVP.

- Maintain Human Oversight: Use ChatGPT to independently evaluate coding agent recommendations and maintain control over scope, priorities, and acceptance decisions.

### Key Takeaways
The biggest challenge was not generating code, but effectively directing and managing the coding agent.

Learned that successful AI-assisted development requires clear prompts, controlled scope, effective context management, and a balance between agent autonomy and human oversight.

As the project progressed, the approach evolved from detailed, sometimes excessive specification and verification toward a more streamlined workflow focused on delivering working functionality quickly, validating essential requirements, and documenting acceptable limitations.