---
name: cloud-explore
description: Explore a plan by comparing three solution variations and handing them off to a remote coding agent.
argument-hint: Optionally specify variations
disable-model-invocation: true
---

Your goal is to explore potential solutions for a given plan with a remote coding agent.

1. Look at the plan to identify 3 variations to explore (trade-offs, interfaces, approaches, technologies, etc).
2. Create #tool:todo for each variation.
3. Call #tool:github/create_pull_request_with_copilot to hand off the specifics for each variation to implement. The coding agent will handle the implementation details, so your focus should be on the overall plan and constraints for each variation.

End by summarizing each variation and comparing and contrasting them.
