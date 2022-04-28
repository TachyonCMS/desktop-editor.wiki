## With the TachyonCMS Local Editor

Use of the  local editor is simplest way to maintain "local first" goals. The danger is that any "local" machine is susceptible to failure. To mitigate that danger we want to maintain the data in the cloud as well.

### Using a manual Git process

By far the easiest and pretty much foolproof method is to use a standard git flow where you commit and push your changes manually. Currently that would be an external git process of your choosing. Later versions of the editor will support Git natively. To do this you just need to use a root directory within a git repo and perform the standard git operations to save and share your edits. 

### Advantages of a Git-based CMS flow

* You can see all previous versions of the data and easily compare or revert.
* Collaborate through well established git flows many already know.
* Easy integration with deployments already using git.
* The process can be supported by millions of developers familiar with Git.

## Mounting a remote drive

This is best used in conjunction with a git process, but may be sufficient for personal use. In this paradigm you get cloud reliability and mass storage by mapping a cloud storage service as a local drive. Then you can use the Local Editor to manage files on that cloud service with or without git.

## Cloud backups

This can be used in conjunction with either or both of the above, or as the sole guard. This entails zipping the files up and copying the zipped content to some cloud storage. That process could be as manual or automated as desired. We'll be building in the ability to zip a given root directory up and save it to the Local Editor.
