# Because I forget things

How to publish a new version and make a release

1. update the version number in package.json
2. run "npm run publish"
3. you will need a GITHUB_TOKEN set for this
4. wait 5 minutes or so and verify command out looks good. Will look like:

PS C:\Users\eizde\software_projects\wavsyn> npm run publish

> wavsyn@1.0.10 publish C:\Users\eizde\software_projects\wavsyn
> electron-forge publish

✔ Checking your system
✔ Resolving Forge Config
We need to package your application before we can make it
✔ Preparing to Package Application for arch: x64
✔ Preparing native dependencies: 1 / 1
✔ Packaging Application
Making for the following targets: squirrel, zip
✔ Making for target: squirrel - On platform: win32 - For arch: x64
✔ Making for target: zip - On platform: win32 - For arch: x64
✔ Resolving publish target: @electron-forge/publisher-github
✔ Searching for target release: 1.0.10
✔ Uploading Artifacts 4/2 to v1.0.10
PS C:\Users\eizde\software_projects\wavsyn> 



