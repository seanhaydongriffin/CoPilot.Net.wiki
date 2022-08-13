Note the glossary below is limited to CoPilot only and does not include terms from other tools that it integrates to.

| Term | Link | Description |
| --- | --- | --- |
| **<a name="machine">Machine</a>** | | A top level artifact defining a computer that already exists, either physically or virtually.  Machines are linked to [Test Scripts](#testscript) within [Execution Groups](#executiongroup) for the purposes of executing tests against them. [Mandatory] |
| **<a name="project">Project</a>** | | A top level artifact comprising of a collection of other artifacts relating to a specific software project and / or release requiring automated testing. [Mandatory] |
| **<a name="externalapplication">External Application</a>** | | The name of the external third party test management tool / application associated with each [Project](#project). [Optional] |
| **<a name="externalproject">External Project</a>** | | A project within the associated [External Application](#externalapplication) that is mapped to each [Project](#project). [Optional] |
| **<a name="testenvironment">Test Environment</a>** | | An artifact that represents an existing environment used for testing.  Test Environments are linked to [Execution Groups](#executiongroup) for the purposes of running tests with a data set matching the environment. [Mandatory] |
| **<a name="iteration">Iteration</a>** | | An artifact that represents a software development iteration (ala sprint). [Optional] |
| **<a name="testscript">Test Script</a>** | | The fully qualified name of an automated test script (developed in the associated test automation tool).  Test Scripts are added to [Execution Groups](#executiongroup) for test execution purposes. [Mandatory] |
| **<a name="testcase">Test Case</a>** | | An artifact comprising of [Test Scripts](#testscript) that collectively test a case or scenario in a system. [Optional] |
| **<a name="executiongroup">Execution Group</a>** | | A collection of [Test Scripts](#testscript) (that may optionally form entire [Test Cases](#testcase)) specifically for the purposes of execution.  By running an execution group the test cases / scripts enclosed within are run according to it's definition. [Mandatory] |
| **<a name="scriptlog">Script Log</a>** | | A detailed record of the run of a [Test Script](#testscript) within an [Execution Group](#executiongroup). A script log is generated for every test script that is run. |
| **<a name="videolog">Video Log</a>** | | A video capture of the run of a [Test Script](#testscript) within an [Execution Group](#executiongroup). Video log generation is controlled within the [Test Scripts](#testscript). Videos are in MP4 (web friendly) format. |
| **<a name="rdp">Remote Desktop Protocol</a>** | | Also known as RDP. Software to remotely control another computer / machine. |
| **<a name="vnc">VNC</a>** | | Software to remotely control another computer / machine. |
| **<a name="archivedlog">Archived Log</a>** | | A [Script Log](#scriptlog) that has been archived offline (meaning downloaded to a computer for later archival). |
| **<a name="archive">Archive</a>** | | To mark an artifact to no longer be used. The artifact is retained in CoPilot so it may be optionally unarchived at a later time. |
