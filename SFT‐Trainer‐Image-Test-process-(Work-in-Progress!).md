### 0. Pre-reqs:
0.1 You need to be a member of Tuning Squad:  https://github.ibm.com/orgs/ai-foundation/teams/tuning-squad

0.2 Assumed you or someone else has tagged a release for fms-hf-tuning repo.  For example, I'm using `v0.1.0-rc.1` from here:
https://github.com/foundation-model-stack/fms-hf-tuning/tags

## 1. First build an Artifactory Image:
1.1 On your laptop, bring down the sft-trainer-image repo:
        git clone https://github.ibm.com/ai-foundation/sft-trainer-image.git
        cd sft-trainer-image 

1.2 Create your own branch, for example:
        git checkout -b jb-test-v0.1.0-rc.1

1.3 edit the .travis.yml and change the install portion to look like this:
```
install:
  # these need to exist at the level where docker build is running for
  # docker to copy them into the image correctly
  - mv Makefile Makefile.original
  - cp -r fms-hf-tuning/* ./
  - mv Makefile.original Makefile
  - make build
```
1.4 Pull the tagged version of fms-hf-tuning repo, replacing the tag name with the one mentioned in pre-req step 0.2 above.
```
git clone --branch v0.1.0-rc.1 https://github.com/foundation-model-stack/fms-hf-tuning.git
```
1.5 add, commit and push the changes:
```
git add .travis.yml fms-hf-tuning
git commit -sm "fix install for sft-trainer"
git push --set-upstream origin jb-test-v0.1.0-rc.1
```
1.6 Now look on travis and you should see it starting to build.  Will take about 30 minutes.

https://v3.travis.ibm.com/github/ai-foundation/sft-trainer-image/branches

I can see my jb-test-v0.1.0-rc.1 completed with the following image name/location:
```
docker-na-private.artifactory.swg-devops.com/wcp-ai-foundation-team-docker-virtual/sft-trainer:jb-test-v0.1.0-rc.1_ubi9_py311
```
This actually maps to: (switch private to public!)
```
docker-na-public.artifactory.swg-devops.com/wcp-ai-foundation-team-docker-virtual/sft-trainer:jb-test-v0.1.0-rc.1_ubi9_py311
```
## 2. Run a test


