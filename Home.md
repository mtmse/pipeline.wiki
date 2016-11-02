Welcome to the pipeline wiki!

## Find places where an artifact is referenced ##
`grep -r -l --include="pom.xml" "<artifactId>artifact-id</artifactId>" .`

## Setup virtual box shared folder ##
- Select a folder on the host machine
- Add it under Settings/Shared Folders
- Select auto-mount/full access
- Add current user to the shared folder on guest (under /media/sf_[folder name]): `usermod -aG vboxsf <youruser>`
- Reboot

## Import Maven project in Eclipse ##
Import the project from the java view, select import/Maven project and specify the root folder (can be a sub folder of this project, if you don't want to import everything)