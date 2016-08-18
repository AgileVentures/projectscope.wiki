# What is ProjectScope?

ProjectScope is a concrete instantiation of one of the research threads of the [TEAMSCOPE](http://acelab.berkeley.edu/research/teamscope/) Project at the UC Berkeley [ACE Lab](http://acelab.berkeley.edu) (Algorithms and Computing for Education).

TEAMSCOPE's broad goal is to identify and eliminate friction in how small agile software project teams function.

One aspect of friction arises when not all team members consistently follow the various practices prescribed by the agile methodology they've presumably adopted.  To address this, we build on [Zazworka et al.'s model of "process nonconformance"](http://dl.acm.org/citation.cfm?id=1852805) to define a process-conformance template consisting of the name of a process or desired behavior, process goal/focus, process description, collected data used to determine conformance, and how to determine "violation" of the process.  There may be "syntactic" violation such as temporal patterns in data that clearly indicate violation of process, and "semantic" violation in which thresholds on the collected data indicate low quality if not an outright violation.  Zazworka et al.'s methodology is to define a conformance workflow  in terms of a set of such metrics: gather data and detect process violations; understand violation's context; if the violation is a true violation, fix it; if not, determine why you got a false positive, and either improve the detection metric or change the definition of process conformance.

Our adaptation of the methodology allows each conformance template to report both a scalar normalized to (0, 100) indicating the team's "score" on that process, and a small visualization that reports more information.

ProjectScope is a dashboard for monitoring Agile projects that use Web-based developer tools (GitHub, CodeClimate, Pivotal Tracker, Slack, etc.) from which quantitative data reflecting team behavior can be mined via an API.  Each conformance template is a gem with a standard interface.  The evolving list of conformance-template gems is below.

 | Name | Description | Status and link to GitHub gem repo if implemented, or design notes if in-progress |
 |==|==|==|
 | Pulls should be code reviews | What percentage of PRs are reviewed (commented on) by at least 1 other team member? | [Prototype](https://github.com/AgileVentures/project_metric_github) |


