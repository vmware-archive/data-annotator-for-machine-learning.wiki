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
        <li>question answer</li>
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
<h4>Project and User Administration</h4>
<h5>Setup Admin Role</h5>
Admin level users within DAML can manage all projects just like a Project Owner (this is covered in the Manage Project section) and in addition has control over role-based access control (RBAC). <strong>Note</strong> this tab is only available if you've been assigned an Admin role. 

To setup the admin users, you need to add admin user's emails in the "adminDefault" field in the [app-os.js](https://github.com/vmware/data-annotator-for-machine-learning/blob/master/annotation-service/config/app-os.js) file.

<h5>Setup User Role</h5>
To change a user's role, click the Admin tab
<ul>
 	<li>Select the user from the table and click "Edit"</li>
 	<li>Reassign the roles based on the following definitions:
<ul>
 	<li>Annotator: default role for all logged in users</li>
 	<li>Project Owner: in addition to being Annotator, provides functionality to create, manage, and delete projects that are self-originated</li>
 	<li>Admin: Access to all Project Owner functionality and User management functionality</li>
</ul>
</li>
</ul>
To delete a user permanently from DAML click the "Delete" icon next to their username under the actions column.
<h4>Manage Datasets</h4>
In addition to uploads during project creation, DAML provides a dedicated My Datasets tab. This is useful for large uploads above 500MB and to delete legacy data from the system.
<h5>To upload a dataset:</h5>
<ul>
 	<li>In the My Datasets tab, click <strong>Upload New Dataset</strong></li>
 	<li>Provide the following and click <strong>Okay</strong>:
<ul>
 	<li>Name</li>
 	<li>Browse to the file on your local system</li>
 	<li>File Format</li>
 	<li>Has Header: only displayed if CSV or Tabular is chosen as File Format</li>
</ul>
</li>
</ul>
To delete a dataset permanently from DAML click the "Delete" icon next to the dataset name under the actions column.
<h4>Using the DAML REST API</h4>
DAML provides a set of common APIs to manage your data annotation projects. A swagger UI is available for easy interactivity at your-service.com/api-docs/.

All common functionality is supported via the API for CRUD operations with the exception of annotation of logs and CV.