## Creating a new wheel release:

### Pre-reqs:
0.1 Need to be an admin in https://github.com/foundation-model-stack/fms-hf-tuning

0.2 Need to know what the next release will be... can check https://pypi.org/project/fms-hf-tuning/#history

## Creating a new release
Step 1. go to https://github.com/foundation-model-stack/fms-hf-tuning and on the lower right under "Releases" Click on "Create a new release"

Step 2. Click on "Choose a tag" and type in the new tag name.  For example, `v0.0.1` or v0.0.1rc1`

Step 3. Click on "Generate release notes"

Step 4. If it's a release candidate, maybe select the "Set as pre-release" button

Step 5. Click on Publish release

## Using the release:
```
git clone --branch <tag or release name> https://github.com/foundation-model-stack/fms-hf-tuning.git
```
for example:
```
git clone --branch v0.0.2rc1 https://github.com/foundation-model-stack/fms-hf-tuning.git
```


Step 6. Check the github actions to make sure it works

It should show up as available as a release on pypi here: https://pypi.org/project/fms-hf-tuning/#history

