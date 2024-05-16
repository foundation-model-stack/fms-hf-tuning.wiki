## goals

Every 2 weeks we can create a fms-hf-tuning pypi release:

Ability to test changes before push to main and before release
- pre-release candidate is created off the main branch, which allows us to test
- When we're ready to consider the release done, We sync the release branch with the release candidate tag
Then we create a release without the `rc#` convention.

Release branch that is stable and tested that RH pulls from
- ensure that this is using the release wheel with semver tag --> all using same commit

## Creating a new wheel release:

### Pre-reqs:
0.1 Need to be an admin in https://github.com/foundation-model-stack/fms-hf-tuning

0.2 Need to know what the next release will be... can check https://pypi.org/project/fms-hf-tuning/#history

## Creating a new release

Step 1. From main, create a pre-release candidate


### Step 1.  Sync the `release` branch with main
1.1 Go to https://github.com/foundation-model-stack/fms-hf-tuning and on the lower right under "Releases" Click on "Create a new release"

1.2 Click on "Choose a tag" and type in the new tag name.  For example, `v0.1.0` or `v0.1.0rc1` and press "create tag on publish"

1.3 For the other items:
```
For release title, I'm using: v0.1.0rc1
For Target - Change it from main to release  
Click on "Generate Release notes"
Click on "Set as the latest release"
Click on "Publish release" or "Set as pre-release" button as appropriate.
```
1.4 Click on Publish release

2.  When it the IBM testing is complete and we're ready to go with the real release:

2.1 https://github.com/foundation-model-stack/fms-hf-tuning/fms-hf-tuning/tree/release

2.2 Click on "Sync fork"  (Make sure it's coming from main)

2.3 Go to https://github.com/foundation-model-stack/fms-hf-tuning and on the lower right under "Releases" Click on "Create a new release"

2.4 Click on "Choose a tag" and type in the new tag name.  For example, `v0.1.0` and press "create tag on publish"

2.5 For the other items:
```
For release title, I'm using: v0.1.0
For Target - Change it from main to release  
Click on "Generate Release notes"
Click on "Set as the latest release"
Click on "Publish release"
```
2.4 Click on Publish release

### Step 3. Check the github actions to make sure it runs to completion
https://github.com/foundation-model-stack/fms-hf-tuning/actions

It should show up as available as a release on pypi here: https://pypi.org/project/fms-hf-tuning/#history

# Step 4. Using the release:
4.1.  See that you can clone the new tag:
```
git clone --branch <tag or release name> https://github.com/foundation-model-stack/fms-hf-tuning.git
```
for example:
```
git clone --branch v0.1.0rc1 https://github.com/foundation-model-stack/fms-hf-tuning.git
```

4.2.  See if you can install the new pypi file:
```
python -m venv .env
source .env/bin/activate
pip install --upgrade pip
pip install fms-hf-tuning
```
and it should return the right version
```
pip list |grep fms
fms-hf-tuning            0.1.0rc1
```


