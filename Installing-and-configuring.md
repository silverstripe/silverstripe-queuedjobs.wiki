* Extract the package to the 'queuedjobs' directory
* Install the cronjob needed to manage all the jobs within the system. It is best to have this execute as the
same user as your webserver - this prevents any problems with file permissions.

> */1 * * * * php /path/to/silverstripe/sapphire/cli-script.php dev/tasks/ProcessJobQueueTask

* If your code is to make use of the 'long' jobs, ie that could take minutes (days!? hah) to process, also install another task
that processes this queue. Its time of execution can be left a little longer.

> */15 * * * * php /path/to/silverstripe/sapphire/cli-script.php dev/tasks/ProcessJobQueueTask queue=3

* If you're on windows, you can use the system scheduler.
* To test things are working, from your browser run the http://path.to.silverstripe/dev/tasks/CreateQueuedJobTask action; this will create a dummy job on the 'Jobs' tab of the CMS
* To execute the job manually, navigate to http://path.to.silverstripe/dev/tasks/ProcessJobQueueTask (or dev/tasks/ProcessJobQueueTask?queue=3 if there was more than 50 items in the job). The cronjob effective executes this exact same action when it triggers.
* From your code, add a new job for execution.

	$publish = new PublishItemsJob(21);
	singleton('QueuedJobService')->queueJob($publish);

* To schedule a job to be executed at some point in the future, pass a date through with the call to queueJob
The following will run the publish job in 1 day's time from now. 

	$publish = new PublishItemsJob(21);
	singleton('QueuedJobService')->queueJob($publish, date('Y-m-d H:i:s', time() + 86400));