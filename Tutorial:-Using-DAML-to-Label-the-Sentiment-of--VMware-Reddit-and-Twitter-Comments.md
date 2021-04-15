# Goal

In this tutorial, we create a data annotation project to label the movie reviews from the sample IMDB dataset into two sentiment categories (positive, negative). Specifically:
<ul>
 	<li>Download sample dataset</li>
 	<li>Create an DAML project</li>
 	<li>Assign the labeling task to annotators</li>
 	<li>Label 50 data points</li>
 	<li>Track and monitor labeling progress</li>
 	<li>Export and share the labeled dataset</li>
 	<li>[Optional] Train a text classification model to predict sentiment for new comments</li>
</ul>
Terminology: data annotation describes the process of labeling data to train machine learning models. Data annotation as a phrase is used interchangeably with data labeling.

# Dataset

Our dataset consists of 500 text strings which have the following baseline:
<ul>
 	<li>positive 250</li>
 	<li>negative 250</li>
</ul>

Each piece of text is greater than 50 characters in length and includes basic preprocessing to remove ".com" urls.

Whether we agree with the average sentiment will depend on how annotators interpret the samples, but this is a good baseline to evaluate.

You can download the [imdb-500.csv](https://github.com/vmware/data-annotator-for-machine-learning/blob/master/docs/tutorial/imdb-500.csv) dataset in the docs folder.

# Using DAML:

Now that we have the dataset, let's create a new project in DAML. Login at <strong>yourservice.com</strong> and navigate to the <strong>Projects</strong> page. Click <strong>Create New Annotation Project</strong>.

## Create New Annotation Project
Complete the following:

<ul>
 	<li><em>Project Name</em>: My Sentiment Data</li>
 	<li><em>Task Instructions</em>:
<ul>
 	<li>"Review each comment carefully and determine the overall sentiment in the two categories:
<ul>
 	<li>Positive: the comment indicates a positive outcome for the movie</li>
 	<li>Negative: the comment indicates a negative outcome for the movie</li>
</ul>
</li>
 	<li>Skip tickets if you're unsure"</li>
</ul>
</li>
 	<li><em>CSV Upload</em>:
<ul>
 	<li>Click Upload CSV and choose the imdb-500.csv 
</ul>
</li>
 	<li>Enter a name, select Has Header and click OK</li>
 	<li>Upload may take up to 30 seconds</li>
 	<li>Step 1: Preview CSV tab appears, you can see some text examples</li>
 	<li>Step 2: Set Data:
<ul>
 	<li>Select "No Labels" from the Labels drop-down</li>
 	<li>Select "Review" from the checkbox</li>
 	<li>Click "SET DATA"</li>
</ul>
</li>
</ul>
</li>
 	<li><em>Total Rows</em>: DAML calculates this after removing non-ASCII characters</li>
 	<li><em>Max Annotations</em>: Limits the # of labels per example. Use 3 for this tutorial.</li>
 	<li><em>Labels</em>: Add the following labels
<ul>
 	<li>Positive</li>
 	<li>Negative</li>
</ul>
</li>
 	<li><em>Annotation Question</em>: You can rephrase any annotation question. Enter:
<ul>
 	<li>"Choose the sentiment of the text string"</li>
</ul>
</li>
 	<li><em>Case Assignment Logic</em>:
<ul>
 	<li>Choose Sequential</li>
</ul>
</li>
 	<li><em>Assignee</em>: Press enter to add assignees by email
<ul>
 	<li>Add your own email *@vmware.com</li>
 	<li>Add anyone on your team</li>
 	<li>Add someperson@vmware.com</li>
</ul>
</li>
 	<li>Click <strong>Create</strong> to finish setup for your project</li>
</ul>
If you have enabled email in your app config, your will receive a notification of project creation. Additionally, email notifications will be sent to the assignees (your own email included) with a link to annotate on the project.

## Annotate Data:

Now you're ready (and anyone you assigned the project to) to start annotating! Navigate to the <strong>Annotate</strong> tab and click <strong>Start</strong> for your project.

The annotation interface presents the following:
<ul>
 	<li>Annotation details for each project</li>
 	<li>A project toggle between projects</li>
 	<li>Progress bar for annotators to track their own progress</li>
 	<li>Full history of labelled examples (you can click on them to return to a previous ticket)</li>
</ul>
DAML presents the text string along with buttons for each label. If there are more than 6 choices, DAML will present a drop-down selector.

&nbsp;

<br />
<img src="https://github.com/vmware/data-annotator-for-machine-learning/blob/master/docs/tutorial/annotator-screen.png" alt="" />
<br />

&nbsp;

A single click will record the label. You have the option to skip and return to a previous ticket (you can also do this by clicking on a ticket under Progress). Label 50 tickets before going to the next step.

## Managing Your DAML Project:

On the Projects tab, you can perform these actions:
<ul>
 	<li><em>Edit the project details</em>:
<ul>
 	<li>Rename the project</li>
 	<li>Add more annotators</li>
 	<li>Change the assignment logic</li>
</ul>
</li>
 	<li><em>Download the project data</em>:
<ul>
 	<li>This will generate a CSV with the current labelled data</li>
</ul>
</li>
 	<li><em>Share the project data</em>:
<ul>
 	<li>A key objective for DAML is to promote sharing of high quality datasets. Using this option, you allow other teams to download your annotation project from the Community Datasets tab</li>
</ul>
</li>
 	<li><em>Delete the project:</em>
<ul>
 	<li>This is not reversible and requires confirmation</li>
</ul>
</li>
</ul>

## Tracking Project Progress:

DAML aggregates all labels in real time. If you have multiple assigned annotators, you can view project progress by clicking on the project name under the Projects tab.
&nbsp;

<br />
<img src="https://github.com/vmware/data-annotator-for-machine-learning/blob/master/docs/tutorial/project-screen.png" alt="" />
<br />

&nbsp;

You'll see project details, # annotations per user, # annotations per category as well as a table view of all labels.

## Exporting Data:

When your annotation project is complete or when you're ready to export labelled data for experimentation, you can generate a file for download in the Projects tab. A notification will be sent to your email for large datasets.
<ul>
 	<li>The format of the CSV includes project columns and adds a new column for each category along with their tabulated counts
<ul>
 	<li>these tabulated counts may be used to measure annotator disagreements or as probabilistic labels</li>
</ul>
</li>
</ul>
</li>
</ul>