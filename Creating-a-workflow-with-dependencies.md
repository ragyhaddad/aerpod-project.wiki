## In this section we will construct a workflow with job dependencies
To create a custom workflow we inherit the GenericWorkflow Class from components,
each workflow has a `jobs` attribute, you can programmatically generate jobs with execution logic
by implementing `init_jobs` function.  

### Constructing a DiamondDAG workflow
we will save this class as diamond_workflow.py  
``` python 
# Author: Ragy Haddad
from aero.components import GenericJob,GenericWorkflow 
"""
    Construct a Diamond DAG workflow
    When constructing dags we inherit the Generic Workflow class 
    and set the jobs of the workflow accordingly 
"""
``` python 
from aero.components import GenericJob,GenericWorkflow 

class DiamondDAG(GenericWorkflow):
    def __init__(self): # Must specify name on init
        super().__init__()
        self.mount_path = "/var/"
    # Init Jobs and DAG
    def init_jobs(self):
        job_a = GenericJob(
            name = "job-a",
            image = "alpine",
            cmds = ["/bin/sh"],
            args = ["-c","echo hello from job-a; sleep 3"])
        job_b = GenericJob(
            name = "job-b",
            image = "alpine",
            cmds = ["/bin/sh"],
            args = ["-c","echo hello from job-b; sleep 4"])
        job_b.add_dep(job_a)
        job_c = GenericJob(
            name = "job-c",
            image = "alpine",
            cmds = ["/bin/sh"],
            args = ["-c","echo hello from job-c; sleep 5"])
        job_c.add_dep(job_b)
        job_d = GenericJob(
            name = "job-d",
            image = "alpine",
            cmds = ["/bin/sh"],
            args = ["-c","echo hello from job-d; sleep 5"]) 
        job_d.add_dep([job_b,job_c])
        # Add to GenericWorkflow Attributes
        self.jobs.extend([job_a,job_b,job_c,job_d])
        return self 
```

Now that we have your workflow ready it is time to execute the workflow.
In aero, a pipeline consists of workflows and workflows consist of jobs,
we also need an executor. An executor will execute the pipeline workflow continuously. 

``` python
from aero.components import GenericPipeline
from aero.executors import LocalPipelineExecutor 
from diamond_workflow import DiamondDAG # Import the workflow we just created 

# Init Workflow
myworkflow = DiamondDAG()
myworkflow.init_jobs()
# Init Pipeline
pipeline  = GenericPipeline('diamond-1')
pipeline.set_workflow(myworkflow) # Initialize the pipeline with the given workflow
# Init Executor
executor = LocalPipelineExecutor()
executor.execute_pipeline(pipeline)
```
#### Displaying the pipeline context 
To display the current progress of the submitted pipeline, in a new shell run the following command. 
```
aero-cli td diamond-1 
```
![dashboard-1](https://github.com/deepbiome/aeropod-project/blob/dev/aero/diagrams/dashboard-1.png)

the `td` option stands for TerminalDashboard, more on aero-cli in other sections of the docs. 
We now launched the above workflow on the current `kubectl` context. The jobs will run in the context whether it is a GKE, AWS or a MiniKube context. Its very important to note that the `LocalPipelineExecutor` uses your local machine as the orchestrator of starting, stopping and monitoring of jobs. A suggestion would be running the the execution code on a screen. A fully cloud native execution and orchestration is currently underdevelopment which will use the same logic but allows for higher portability. 

 


