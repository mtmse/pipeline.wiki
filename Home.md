Welcome to the pipeline wiki!

## Find places where an artifact is referenced ##
`grep -r -l --include="pom.xml" "<artifactId>artifact-id</artifactId>" .`

## Setup virtual box shared folder ##
- Select a folder on the host machine
- Add it under Settings/Shared Folders
- Select auto-mount/full access
- Add current user to the shared folder on guest (under /media/sf_[folder name]): `usermod -aG vboxsf <youruser>`
- Reboot