### Step 1: Create a new console application

Choose: Console App

<img src="https://user-images.githubusercontent.com/56188592/227134002-4f9b76b1-3654-46ee-ac51-0df9f41abd83.png" width="66%" />

Name it: HelloWorldJob

<img src="https://user-images.githubusercontent.com/56188592/227134249-5b91b2b3-a970-485e-aa94-a507b741d68e.png" width="66%" />

Choose: .NET 6.0 (or lower dot net core version)

<img src="https://user-images.githubusercontent.com/56188592/227134489-68a16315-ed6f-4a27-bf03-5b5dc67e77de.png" width="40%" />

### Step 2: Add NuGet package

Open the NuGet package manager and search for Planar.Job package. Install it

<img src="https://user-images.githubusercontent.com/56188592/227136154-8bef1bac-268b-481c-8d91-ccd70ab17bad.png" width="66%" />

### Step 3: Write code

Add new class, Name it Job, Inherit from BaseJob, Implement the abstract methods like bellow

```cs
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using Planar.Job;

namespace HelloWorldJob
{
    public class Job : BaseJob
    {
        public override void RegisterServices(IConfiguration configuration, IServiceCollection services, IJobExecutionContext context)
        {
        }

        public override void Configure(IConfigurationBuilder configurationBuilder, IJobExecutionContext context)
        {
        }

        public override async Task ExecuteJob(IJobExecutionContext context)
        {
            for (int i = 1; i <= 10; i++)
            {
                Logger.LogInformation("Hello world - Round {Index}", i);
                await Task.Delay(TimeSpan.FromSeconds(3));
            }
        }
    }
}
```

### Step 4: Add JobFile.yml

Add a new yml file named: JobFile.yml with the following content

```yml
job type: PlanarJob
name: HelloWorld
group: Demos
author: Jon Doh
description: Demonstrate running planar job
concurrent: false

properties:
  path: HelloWorld
  filename: HelloWorldJob.dll
  class name: HelloWorldJob.Job

simple triggers:
  - name: every-5minutes
    interval: 00:05:00
```

Set the property: "Copy To Output Directory" to value "Copy if newer"

![image](https://user-images.githubusercontent.com/56188592/227142201-bf618894-8a8d-45c1-9bde-4634f4acceaa.png)


### Step 5: Publish the job

Click publish on the HelloWorldJob project at visual studio

![image](https://user-images.githubusercontent.com/56188592/227140092-3ca0319f-a1fb-4d55-aed5-ee0e79f805a2.png)

<img src="https://user-images.githubusercontent.com/56188592/227141358-e1fcc9ee-f465-49ed-82fb-9cd96b926225.png" width="66%" />

The target location should be under the planar `Data` folder.

You can find the `Data` folder in the root folder where Planar is installed (or in the volume root in case of docker installation).

All jobs should be located in `Jobs` folder which is under the `Data` folder

Click 
![image](https://user-images.githubusercontent.com/56188592/227142800-14ec536b-378e-4472-9934-0dd38cd3d560.png)
 button 

---

### Step 6: Add the job to Planar and run it

Open the Planar CLI

<img src="https://user-images.githubusercontent.com/56188592/227144909-d3aaecbf-e7f0-4ec7-b244-c358532e7ebb.png" width="66%" />


Type `job add HelloWorld` command and press Enter

If all ok you should get the job id (i.e l0f3eedrpvy) and the job is starting to run

- Type `job running` to see the job in currently running jobs
- Type `history ls` to see all the last history runs
- Type `history get 123` (where 123 is the id of the history instance, which you can find in the previous command)
- Type `job next l0f3eedrpvy` (where l0f3eedrpvy is the job id) to see the next scheduled running
- Type `job invoke l0f3eedrpvy` to immediately start run the job (if its not already running) 