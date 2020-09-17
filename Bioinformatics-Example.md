### Example Bioinformatics Workflow 
In this example we will demonstrate using a shared persistent volume to run a simple Bioinformatics workflow.
In this workflow we have a preconfigured persistent volume and persistent volume claim. More on using the `aero-cli` 
to interact with volume claims in other sections of the wiki. 

``` python 

# Author: Ragy Haddad
from aero.components import GenericJob,GenericWorkflow 
from aero.components import Volume,VolumeMount

# Example Bioinformatics framework
class BioWorkflow(GenericWorkflow):
    def __init__(self,name):
        super().__init__(name)
        self.mount_path = "/var"
        # Persistent Volume
        self.volume = Volume(
            pv_name="aero-nfs-volume",
            pvc_name="aero-nfs-claim").to_k8s_volumes()
        # Persistent Volume Claim
        self.volume_mount = VolumeMount(
            name="aero-nfs-volume",
            mount_path=self.mount_path,
            read_only=False).to_k8s_volume_mount()
    """ 
    Specify workflow jobs and dependencies 
    ---------------------------------------
    IMPORTANT: we are using the /var directory as a volume mount 
    this supports any claims that you have already configured in your kubectl 
    ---------------------------------------
    """
    def init_jobs(self):
        # Pull some reads
        fastq_job = GenericJob(
            name = "fastq-job",
            image = "biocontainers/sra-toolkit:v2.8.1-2dfsg-2-deb_cv1",
            args = ["fastq-dump","--split-files","SRR11954092","-O","/var/reads"],
            volumes = [self.volume],
            volume_mounts = [self.volume_mount]
        )
        # Trim reads 
        trim_job = GenericJob(
            name = "trim-job",
            image = "quay.io/biocontainers/fastp:0.18.0--hd28b015_0",
            args = ["fastp","-i","/var/reads/SRR11954092_1.fastq","-I","/var/reads/SRR11954092_2.fastq","-o","/var/reads/SRR11954092_trim_1.fastq","-O","/var/reads/SRR11954092_trim_2.fastq"],
            volumes = [self.volume],
            volume_mounts = [self.volume_mount])
        trim_job.add_dep(fastq_job)

        
        # Assembly
        assembly_job = GenericJob(
            name = "assembly-job",
            image = "quay.io/biocontainers/megahit:1.2.9--h8b12597_0",
            args = ["megahit","-1","/var/reads/SRR11954092_trim_1.fastq","-2","/var/reads/SRR11954092_trim_2.fastq","-o","/var/megahit_out"],
            volumes = [self.volume],
            volume_mounts = [self.volume_mount]
        )
        assembly_job.add_dep(trim_job)

        self.jobs.extend([fastq_job,trim_job,assembly_job])
        return self  
```
we will save the above class in `bioexample.py` 

#### Running the Workflow 
**Note:** it is preferable to run long running jobs in screen or on a VM Instance. If the execution code stops, execution will stop. 
Rerunning the execution code will resume the pipeline and will not repeat jobs already completed.
``` python
from aero.components import GenericPipeline
from aero.executors import LocalPipelineExecutor 
from bioexample import BioWorkflow
# Init Workflow
myworkflow = BioWorkflow()
myworkflow.init_jobs()
pipeline  = GenericPipeline('bio-1')
# Init Pipeline
pipeline.set_workflow(myworkflow) # Initialize the pipeline with the given workflow
# Init Executor
executor = LocalPipelineExecutor()
executor.execute_pipeline(pipeline)
```

##### Check status 
``` aero-cli td bio-1 ``` 

That was it!