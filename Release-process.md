This page documents all of the steps to release a new version of autodataman on conda-forge.

### Release new version in GitHub
Merge all required changes to the main branch.

Go to the [Releases](https://github.com/cmecmetrics/autodataman/releases) page. 
1. Click "Draft a new release".
2. Click "Choose a tag" and type the version number of the new release. If the new tag does not yet exist, click on "Create new tag" in the drop-down menu. 
3. In the release title bar, type the version number with a leading "v". For example, the title for version 0.5 is "v0.5". 
4. Add information about the new release in the text box. 
5. Keep the "Set as latest release" button checked, unless otherwise needed.
6. Click "Publish release" to publish the release.

### Get the SHA256 sum  
Once the new release is available, download the tar.gz file for that release. In a terminal, use the following command after editing the autodataman version:
`openssl SHA256 autodataman-version.tar.gz`

Save this hash for updating the conda feedstock.

### Update the conda feedstock

The autodataman conda feedstock is here: https://github.com/conda-forge/autodataman-feedstock

If you do not already have a fork of the autodataman conda feedstock, create one now.

Make sure your fork is synced with the parent conda-forge feedstock.

In your fork, open the recipe/meta.yaml in a text editor. You will change two lines.

1. Update [the version](https://github.com/conda-forge/autodataman-feedstock/blob/main/recipe/meta.yaml#L2) with the new version number.
2. Update [the SHA256 hash](https://github.com/conda-forge/autodataman-feedstock/blob/main/recipe/meta.yaml#L10) with the SHA256 sum for the new version.

Commit your changes in a **new branch**.

Open a pull request to the main branch of the parent feedstock on conda-forge. Follow the directions in the pull request. When all of the requirements are met, you can merge the pull request.

### Verify
Check the [conda-forge page](https://anaconda.org/conda-forge/autodataman) for autodataman to verify that the new version is available. It may take several hours to appear after merging the pull request.