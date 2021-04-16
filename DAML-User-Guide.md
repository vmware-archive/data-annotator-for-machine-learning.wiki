<strong>Data Annotator for Machine Learning (DAML)</strong> is designed to enable an end-to-end data annotation process for common data types. Here we provide a high level users guide of the key features in DAML:
<h4>Create a new data annotation project:</h4>
<ul>
 	<li>From the <strong>Projects</strong> tab, click <strong>Create New Annotation Project</strong> and choose the project type.
<ul>
 	<li>Supported projects types are:
<ul>
 	<li>text classification</li>
 	<li>tabular</li>
 	<li>named entity recognition (NER)</li>
 	<li>log classification</li>
 	<li>image classification</li>
</ul>
</li>
</ul>
</li>
 	<li>Depending on the annotation project type, you will be asked different project setup questions. In general, the requirements are a project name, uploading data, label values, configuring active learning, and assigning to annotators via email. Here, we show the project set up for a NER project:
<ul>
 	<li>INSERT_NER_SETUP_IMAGE</li>
</ul>
</li>
 	<li>Click <strong>Create</strong> to complete the project set up.</li>
 	<li>You will receive an email notification confirming the project creation and this project will show up in the <strong>Projects</strong> tab
<ul>
 	<li>Annotators will receive an email link to join the project and start annotating</li>
</ul>
</li>
</ul>
<h4>Annotate a Project:</h4>
The design objective for DAML is to provide an interface to focus on a single task to enable rapid annotations. To start annotating, you must be assigned to the project.
<ul>
 	<li>From the<strong> Annotate</strong> tab, click <strong>START</strong> on the project of your choice. This example will use an NER project:
<ul>
 	<li>INSERT_NER_PICTURE</li>
</ul>
</li>
 	<li>On the left hand side menu (which can be toggled to hide), you have the following:
<ul>
 	<li>Projects selector to switch between projects</li>
 	<li>Project info including annotation instructions from the Project Owner</li>
 	<li>Your Progress on the current annotation project</li>
 	<li>A history of your labels in this session</li>
</ul>
</li>
 	<li>On the right hand side, you are presented the <em>Original Ticket</em> which is one entry from the overall project
<ul>
 	<li>The flag icon next to this entry allows the annotator to send this entry to the Project Owner to review for fit (eg; the entry might not fit the current set of labels or is bad data)</li>
 	<li>In an NER project, the annotator can select the entity (one of the buttons) and then click the text from the entry to highlight
<ul>
 	<li>Note: a single click will annotate the clicked word or you can select a span of text to be annotated as this entity</li>
 	<li>INSERT_IMAGE_NER_ANNOTATION</li>
</ul>
</li>
 	<li>At any time, you may skip the current entry, return to a previous entry</li>
</ul>
</li>
 	<li>Click <strong>EXIT</strong> at any time to stop annotating. Your progress is automatically saved for resumption later</li>
</ul>
<h4>Tracking the Project Progress</h4>
DAML aggregates all annotation actions in real time so you can see the progress of all annotators.

In the <strong>Projects</strong> tab, choose click on the name of the project to view the overall progress:
<ul>
 	<li>On the top you will see overall project details in addition to two charts:
<ul>
 	<li># Annotations Per User</li>
 	<li># Annotations Per Category</li>
</ul>
</li>
 	<li>Underneath the charts, you will see two tabs:
<ul>
 	<li>Annotations tab which presents all currently annotated examples in a table format for your review</li>
 	<li>Flag tab which presents all examples flagged by users for review. For a flagged ticket, you have two options:
<ul>
 	<li><strong>Delete</strong> the example from the project. This will permanently remove this example from the dataset.</li>
 	<li><strong>Silence</strong> the flag will return the specific example back into the pool which will be shown to annotators again</li>
</ul>
</li>
 	<li>For projects with Active Learning support, you will see an additional Active Learning tab showing the computed accuracy over time of models which are used to query annotators</li>
</ul>
</li>
</ul>
<h4>Manage a Project</h4>
Project owners can modify existing projects (add or remove data from a project, edit project owners and annotators, and more), export and share data to service users, and have a full view of annotation progress as well as resolve any data conflicts.
<h5>Update project details</h5>
<ul>
 	<li>On the <strong>Projects</strong> tab, under the actions column, choose "<strong>Edit Project</strong>" to see the following options:</li>
 	<li><em>Project Name</em></li>
 	<li><em>Project Owners</em>
<ul>
 	<li>Add using comma separated emails</li>
 	<li>Delete by clicking "X" next to a user's email</li>
</ul>
</li>
 	<li><em>Annotators</em>
<ul>
 	<li>Add using comma separated emails</li>
 	<li>Delete by clicking "X" next to a user's email</li>
</ul>
</li>
 	<li><em>Labels</em>
<ul>
 	<li>Add new individual labels</li>
 	<li>Delete by clicking "X" next to a label
<ul>
 	<li>Note: if a label is already in-use for any entries in your project, it cannot be deleted</li>
</ul>
</li>
</ul>
</li>
 	<li><em>Assignment Logic</em>: choose from Random or Sequential</li>
</ul>
<h5>Add Data</h5>
<ul>
 	<li>On the <strong>Projects</strong> tab, under the actions column, click the <b>Append New Entries</b> icon to see the following options:</li>
 	<li><em>Quick Add:</em>
<ul>
 	<li>Add individual entries matching the headers of your data
<ul>
 	<li>Note: for Logs or computer vision, you may add individual files matching the required format</li>
</ul>
</li>
</ul>
</li>
 	<li>Bulk Add:
<ul>
 	<li>Upload a CSV or a zip file depending on your project setup
<ul>
 	<li>Note: for CSVs, you must match the same column headers or the file will be rejected</li>
</ul>
</li>
</ul>
</li>
</ul>
<h5>Export labeled data</h5>
<ul>
 	<li>On the <strong>Projects</strong> tab, under the actions column, click the "Download Project" icon to see the following options:</li>
 	<li><em>Choose an Export format and check if you want all un-labled entries removed:</em>
<ul>
 	<li>Standard: a DAML format suitable for ML tasks
<ul>
 	<li>Note: for NER, Log annotation, and image classification projects, Standard is the only available option</li>
</ul>
</li>
 	<li>Top: adds a "top" column to the Standard data export based on the number of labels for a specific entry</li>
 	<li>Probabilistic: adds the ratio of each label to the overall label count for a specific entry</li>
</ul>
</li>
</ul>
<h5>Share Dataset</h5>
You have the option to share any annotated dataset within the service.
<ul>
 	<li>On the <strong>Projects</strong> tab, under the actions column, click the "Share Dataset" icon</li>
 	<li>Provide a description of the dataset and click <strong>OK, </strong>the dataset will now be available in the <strong>
Community Dataset </strong>tab</li>
</ul>
<h5>Delete Project</h5>
You have the option to delete any unused projects.
<ul>
 	<li>On the <strong>Projects</strong> tab, under the actions column, click the <strong>Delete</strong> icon</li>
 	<li><strong>WARNING</strong>: Deletes are permanent and you must confirm before a deletion takes place.</li>
</ul>
Data Management: input and export formats follow best practices to enable seamless integration with ML frameworks. Data is sharable to annotators, project owners as well as service users. Data is uploaded in its original format, extracted for a particular project and retained for N days. At anytime, you can append new datasets to your annotation projects.

Active Learning: Active learning works with annotators by continuously training and improving an ML model using the most recently annotated data to query annotators to label the data that matter the most, therefore reducing the amount of labeled data to achieve similar accuracies.

Using the DAML API : DAML provides a set of common APIs to manage your data annotation projects. A swagger UI is available for easy interactivity at /api-docs/. You can easily plug in your favorite ML models as annotators using the APIs.