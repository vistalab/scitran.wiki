This wiki describes how to use the **scitran** client methods. It describes how to accomplish several tasks include

* search for data and metadata
* download and upload data and metadata
* download-analyze-upload loop
* launch jobs (Gears), check their status, and download their outputs

**scitran** is built on the FLywheel SDK, and thus the content of this wiki extends the [Flywheel documentation](https://flywheel-io.github.io/core/branches/master/matlab/getting_started.html). The Flywheel SDK commands are all available directly through the **scitran** object.  The **scitran** object extends the Flywheel SDK by including methods that are written at a more abstract level.  Examples are provided below.

### Getting information about an object

This example illustrates the 'look-and-feel' of the **scitran** code.  The first example identifies a group, the projects that are part of the group, and then prints them out
```
>> st = scitran('stanfordlabs');      % Connect to 'stanfordlabs'
>> group = st.lookup('wandell');      % Lookup a group based on its ID
>> projects = group.projects();       % Find the projects associated with this group
>> stPrint(projects,'label');         % Print out the project labels ...

Entry: label.
-----------------------------
	1 - BCBL_ILLITERATES 
	2 - Brain Beats 
	3 - CoRR 
	4 - EJ Apricot 
	5 - Graphics assets 
	6 - HCP 
	7 - HCP_preproc 
        ....
```

This second example uses lookup to get a specific group project
```
>> thisProject = st.lookup('wandell/HCP')    % This is the HCP project in the group 'wandell'

thisProject = 

  ResolverProjectNode with properties:

         public: []
          label: 'HCP'
           info: [1×1 flywheel.model.CommonInfo]
    description: ' ... .... '
          group: 'wandell'
             id: '57745645ce3b5900238d466c'
        parents: [1×1 flywheel.model.ContainerParents]
     infoExists: []
        created: 29-Jun-2016 23:14:13
       modified: 09-Nov-2018 05:30:55
      templates: []
    permissions: {16×1 cell}
          files: {3×1 cell}
          notes: []
           tags: []
       analyses: []

```
You can also find projects using the 'find' operator, which works on most objects.
```
>> group.projects.find('label=HCP')

ans =

  1×1 cell array

    {1×1 flywheel.model.Project}
```
The object _thisProject_ has information about the project. For example, it can return all the sessions that are part of the project
```
>> sessions = thisProject.sessions();
>> numel(sessions)

ans =

    31
```
Or list the subjects in a project
```
>> subjects = thisProject.subjects();
>> numel(subjects)

ans =

    30
```

### The find operators

To find a particular session, use this method
```
thisSession = thisProject.sessions.findOne('operator=David');
```
Or find a cell array of sessions within _thisProject_
```
thisSession = thisProject.sessions.find('group=wandell');
```
Or find the first session meeting the criteria, this way
```
thisSession = thisProject.sessions.findFirst('group=wandell');
```
