<strong>Data Annotator for Machine Learning (DAML)</strong> is designed to enable a end-to-end data annotation process for common data types. Here we provide a high level users guide of the key features in DAML:
<h4>Create a new data annotation project:</h4>
<ul>
 	<li>From <strong>Projects</strong> tab, click Create New Annotation Project and choose the project type.
<ul>
 	<li>Support types include:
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
 	<li>Depending on the annotation project type, you will be asked different project setup questions. In general, the requirement is a project name, data upload, label names, configuring active learning, and assigning to annotators via email. Here, we show the project set up for a NER project:
<ul>
 	<li>INSERT_NER_SETUP</li>
</ul>
</li>
 	<li>Click <strong>Create</strong> to complete the project set up.</li>
 	<li>You will receive an email notification confirming the project creation and this project will show up in the Projects tab
<ul>
 	<li>Annotators will receive an email link to join the project and start annotating</li>
</ul>
</li>
</ul>
<h4>Annotate a Project:</h4>
The design objective for DAML is to provide an interface to focus on a single task to enable rapid annotations. To start annotating, you must be assigned to the project.
<ul>
 	<li>From the<strong> Annotate</strong> tab, click <strong>START</strong> on the project of your choice. This example will use an NER project</li>
 	<li>On the left hand side menu (which can be toggled to hide), you have the following:
<ul>
 	<li>Projects selector to switch between projects</li>
 	<li>Project info including annotation instructions from the Project Owner</li>
 	<li>Your Progress on the current annotation project</li>
 	<li>A history of your labels in this session</li>
</ul>
</li>
 	<li>On the right hand side, you are presented the Original Ticket which is one entry from the overall project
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
<h4>Manage a Project</h4>
Project owners can modify existing projects (add or remove data from a project, edit project owners and annotators, and more), export and share data to service users, and have a full view of annotation progress as well as resolve any data conflicts.

Data Management: input and export formats follow best practices to enable seamless integration with ML frameworks. Data is sharable to annotators, project owners as well as service users. Data is uploaded in its original format, extracted for a particular project and retained for N days. At anytime, you can append new datasets to your annotation projects.

Active Learning: Active learning works with annotators by continuously training and improving an ML model using the most recently annotated data to query annotators to label the data that matter the most, therefore reducing the amount of labeled data to achieve similar accuracies.

Using the DAML API : DAML provides a set of common APIs to manage your data annotation projects. A swagger UI is available for easy interactivity at /api-docs/. You can easily plug in your favorite ML models as annotators using the APIs.