## Documentation for creating new built

### Steps to follow before running command "electron-pack-w"
Due to some existing issues related t o**electron-updater** dependency behavior, before creating the build please follow these steps:
1. Go to the following file in your werfen-touch-client project:
**username** = your username in your disc
C:\Users\username\Projects\werfen-touch-client\node_modules\electron-updater\out\NsisUpdater.js
2. Find this fragment of code and comment out lines (the condition and the closing parenthesis) as in the example included below (what should be commented out is in Italic):
***

` /* _  if (isWebInstaller || (await this.differentialDownloadInstaller(fileInfo, downloadUpdateOptions, destinationFile, provider))) {*/_
                    await this.httpExecutor.download(fileInfo.url, destinationFile, downloadOptions);
             _   /*}*/`_
***

3. Next, find this fragment:
***

` try {`
                  `return JSON.parse(zlib_1.gunzipSync(data).toString());         `
                 `}`
***

and replace it with:
***

` try {`
                  `return JSON.parse((0, zlib_1.gunzipSync)(data).toString());       `
                 `}`

***

These changes are necessary due to the 2 issues:
* ###  It seems like the differential download for NSIS updater is not working, 
Since electron-updater takes some time trying differential download before failing and falling back into the full download, the best course of action is to force it always to do the full download. 
The fix for this is included in **step number 2.**
For further information regarding this issue and the proposed solutions, please check out this [link](https://github.com/electron-userland/electron-builder/issues/6935)
* ### It seems like there is a problem with downloading the blockmap files from a private GitHub repo
 When we use a **private GitHub repo**, we need to download the blockmap files using the **Github API (api.github.com)** which the **PrivateGitHubProvider** tries to do, but incorrectly. 
The fix for that is precisely the one explained in **step number 3.**
For the full explanation of why this error occurs please check this [link](https://github.com/electron-userland/electron-builder/issues/6184#issuecomment-905908385)


