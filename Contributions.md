# You wish to contribute to nuxt-sections

1. Please fork the project
2. `npm install` to install node modules (⚠️ if you are using npm v7, run `npm i --legacy-peer-deps` to avoid loading peer deps)
3. `npm run build` to build the library using rollup
4. `npm pack` to generate a tarball similar to what gets uploaded to npmjs

# Setting up a new host project to include the library in dev

To test the library you should create a new nuxt project and set it up:

1. `package.json`
   ```
   dependencies:{
       "@geeks.solutions/nuxt-sections": "file://{local_path_of_your_nuxt_section_tarball_generated_on_step_4_above}"
   }
   ```
   Note: Make sure to run the following command after this adjustment `npm install`
2. `Library setup`   
Follow the setup instruction on Readme.   
Then make sure to have the library point to Sections' test URL.  
You do that by supplying the following option to the publicRuntimeConfig > sections object instruction:
`environment`: `testing` (note: the type of the string is important, some dev reported that providing it as `"testing"` didn't work)
3. `config`  
If you want to make adjustments on how project specific components are handled by the library, following the setup to configure the config folder and put components there

# Updating the library and testing your changes
Then as you are editing the codebase of the library, you have to repeat the following steps:

_On the library_

1. `npm run build`
2. `npm pack` on the library to generate a new tarball

_On the host project_

3. `rm -rf @geeks-solutions/nuxt-sections` at the root of the host project, to remove the unpacked library
4. Delete the entry for @geeks-solutions/nuxt-sections in the `package-lock.json`
5. `npm install` to download the new tarball and install it afresh

Then you can test your changes in the host project

# Publish a new version of the library

If you are working on the publication of the library on npm, keep in mind to always run `run build` before publishing
```bash
npm run build
npm publish
```
