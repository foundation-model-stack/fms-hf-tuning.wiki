NOTE: Work in progress

# Table of Contents
* [Pre-reqs](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#0-pre-reqs)
* [Build an Artifactory Image](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#1-build-an-artifactory-image)
* [Login to your cluster:](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#2-login-to-your-cluster)
* [Run a quick PT Twitter test](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#3-run-a-quick-pt-twitter-test)
* [Try the twitter dataset](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#4-try-the-twitter-dataset)
* * [single GPU twitter fine-tuning](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#single-gpu-twitter-fine-tuning)
* * [multi GPU twitter fine-tuning](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#multi-gpu-twitter-fine-tuning)
* * [single GPU twitter LoRA tuning](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#single-gpu-twitter-lora-tuning)
* * [multi GPU twitter LoRA tuning](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#multi-gpu-twitter-lora-tuning)

* [Try testing with the llama model using llama-13b or 7b model](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#5-try-testing-with-the-llama-model-using-llama-13b-or-7b-model)

* * [single GPU llama fine-tuning](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#single-gpu-llama-fine-tuning)
* * [multi GPU llama fine-tuning](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#multi-gpu-llama-fine-tuning)
* * [single GPU twitter LoRA tuning](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#single-gpu-llama-lora-tuning)
* * [multi GPU twitter LoRA tuning](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#multi-gpu-llama-lora-tuning)
* [Cleanup](https://github.com/foundation-model-stack/fms-hf-tuning/wiki/SFT%E2%80%90Trainer%E2%80%90Image-Test-process#cleanup)

### 0. Pre-reqs:
0.1 You need to be a member of Tuning Squad:  https://github.ibm.com/orgs/ai-foundation/teams/tuning-squad

0.2 Assumed you or someone else has tagged a release for fms-hf-tuning repo.  For example, I'm using `v0.1.0-rc.1` from here:
https://github.com/foundation-model-stack/fms-hf-tuning/tags

## 1. Build an Artifactory Image:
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

1.7 When it finishes, I can see my jb-test-v0.1.0-rc.1 completed with the following image name/location:
```
docker-na-private.artifactory.swg-devops.com/wcp-ai-foundation-team-docker-virtual/sft-trainer:jb-test-v0.1.0-rc.1_ubi9_py311
```
This actually maps to: (switch private to public!)
```
docker-na-public.artifactory.swg-devops.com/wcp-ai-foundation-team-docker-virtual/sft-trainer:jb-test-v0.1.0-rc.1_ubi9_py311
```

## 2. Login to your cluster:
2.1 From your laptop, oc login to the server.  I hit the url: https://console-openshift-console.apps.fmaas-devstage-backend.fmaas.res.ibm.com/
- Login with your w3 IBM ID
- Enter your password
- Click the twisty next to your name on the top right, select `Copy login command`
- Login with w3id again if asked
- Click on `Display Token`
- Copy the contents of the oc login command into your laptop to login.  Should end up looking like this:
```
oc login --token=<token here> --server=https://api.fmaas-devstage-backend.fmaas.res.ibm.com:6443
WARNING: Using insecure TLS client config. Setting this option is not supported!

Logged into "https://api.fmaas-devstage-backend.fmaas.res.ibm.com:6443" as "jbusche@us.ibm.com" using the token provided.

You have one project on this server: "fmaas-kubeflow-trainer"

Using project "fmaas-kubeflow-trainer".
```
## 3. Run a quick PT Twitter test:
3.1 export your image name from step 1.7 above, like this:
```
export IMAGE=docker-na-public.artifactory.swg-devops.com/wcp-ai-foundation-team-docker-virtual/sft-trainer:jb-test-v0.1.0-rc.1_ubi9_py311
```
3.2 I'm going to utilize the already existing `artifactory-docker` but if you wanted or needed to create and use your own secret, do the following:  (replace the name jim with what you would like it to be)
```
export ARTIFACTORY_USERNAME=<Your w3id>
export ARTIFACTORY_API_KEY=<Your Artifactory token>

oc create secret docker-registry artifactory-docker-jim --docker-username=$ARTIFACTORY_USERNAME --docker-password=$ARTIFACTORY_API_KEY --docker-server=docker-na-public.artifactory.swg-devops.com
```

3.3 And then run the following command:  (Replace the names where I have jim to what you would like them to be.)
```
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: jim-config
  namespace: fmaas-kubeflow-trainer
data:
  config.json: |
    {
      "accelerate_launch_args": {
        "num_machines": 1,
        "num_processes": 2
      },
      "model_name_or_path": "bigscience/bloom-560m",
      "training_data_path": "/etc/config/twitter_complaints_small.json",
      "output_dir": "/tmp/out",
      "num_train_epochs": 1.0,
      "per_device_train_batch_size": 4,
      "per_device_eval_batch_size": 4,
      "gradient_accumulation_steps": 4,
      "evaluation_strategy": "no",
      "save_strategy": "epoch",
      "learning_rate": 1e-5,
      "weight_decay": 0.0,
      "lr_scheduler_type": "cosine",
      "logging_steps": 1.0,
      "packing": false,
      "include_tokens_per_second": true,
      "response_template": "\n### Label:",
      "dataset_text_field": "output",
      "use_flash_attn": false,
      "torch_dtype": "float32",
      "peft_method": "pt",
      "tokenizer_name_or_path": "bigscience/bloom"
    }
  twitter_complaints_small.json: |
    {"Tweet text":"@HMRCcustomers No this is my first job","ID":0,"Label":2,"text_label":"no complaint","output":"### Text: @HMRCcustomers No this is my first job\n\n### Label: no complaint"}
    {"Tweet text":"@KristaMariePark Thank you for your interest! If you decide to cancel, you can call Customer Care at 1-800-NYTIMES.","ID":1,"Label":2,"text_label":"no complaint","output":"### Text: @KristaMariePark Thank you for your interest! If you decide to cancel, you can call Customer Care at 1-800-NYTIMES.\n\n### Label: no complaint"}
    {"Tweet text":"If I can't get my 3rd pair of @beatsbydre powerbeats to work today I'm doneski man. This is a slap in my balls. Your next @Bose @BoseService","ID":2,"Label":1,"text_label":"complaint","output":"### Text: If I can't get my 3rd pair of @beatsbydre powerbeats to work today I'm doneski man. This is a slap in my balls. Your next @Bose @BoseService\n\n### Label: complaint"}
    {"Tweet text":"@EE On Rosneath Arial having good upload and download speeds but terrible latency 200ms. Why is this.","ID":3,"Label":1,"text_label":"complaint","output":"### Text: @EE On Rosneath Arial having good upload and download speeds but terrible latency 200ms. Why is this.\n\n### Label: complaint"}
    {"Tweet text":"Couples wallpaper, so cute. :) #BrothersAtHome","ID":4,"Label":2,"text_label":"no complaint","output":"### Text: Couples wallpaper, so cute. :) #BrothersAtHome\n\n### Label: no complaint"}
    {"Tweet text":"@mckelldogs This might just be me, but-- eyedrops? Artificial tears are so useful when you're sleep-deprived and sp\u2026 https:\/\/t.co\/WRtNsokblG","ID":5,"Label":2,"text_label":"no complaint","output":"### Text: @mckelldogs This might just be me, but-- eyedrops? Artificial tears are so useful when you're sleep-deprived and sp\u2026 https:\/\/t.co\/WRtNsokblG\n\n### Label: no complaint"}
    {"Tweet text":"@Yelp can we get the exact calculations for a business rating (for example if its 4 stars but actually 4.2) or do we use a 3rd party site?","ID":6,"Label":2,"text_label":"no complaint","output":"### Text: @Yelp can we get the exact calculations for a business rating (for example if its 4 stars but actually 4.2) or do we use a 3rd party site?\n\n### Label: no complaint"}
    {"Tweet text":"@nationalgridus I have no water and the bill is current and paid. Can you do something about this?","ID":7,"Label":1,"text_label":"complaint","output":"### Text: @nationalgridus I have no water and the bill is current and paid. Can you do something about this?\n\n### Label: complaint"}
    {"Tweet text":"Never shopping at @MACcosmetics again. Every time I go in there, their employees are super rude\/condescending. I'll take my $$ to @Sephora","ID":8,"Label":1,"text_label":"complaint","output":"### Text: Never shopping at @MACcosmetics again. Every time I go in there, their employees are super rude\/condescending. I'll take my $$ to @Sephora\n\n### Label: complaint"}
    {"Tweet text":"@JenniferTilly Merry Christmas to as well. You get more stunning every year \ufffd\ufffd","ID":9,"Label":2,"text_label":"no complaint","output":"### Text: @JenniferTilly Merry Christmas to as well. You get more stunning every year \ufffd\ufffd\n\n### Label: no complaint"}
---
apiVersion: "kubeflow.org/v1"
kind: PyTorchJob
metadata:
  name: jim-test-image-1
  namespace: fmaas-kubeflow-trainer
  labels:
    kueue.x-k8s.io/queue-name: lq-trainer
spec:
  pytorchReplicaSpecs:
    Master:
      replicas: 1
      restartPolicy: Never # Do not restart the pod on failure. If you do set it to OnFailure, be sure to also set backoffLimit
      template:
        spec:
          containers:
            - name: pytorch
              image: $IMAGE
              imagePullPolicy: IfNotPresent
              command:
                - "python"
                - "/app/accelerate_launch.py"
              env:
                - name: SFT_TRAINER_CONFIG_JSON_PATH
                  value: /etc/config/config.json
              volumeMounts:
              - name: config-volume
                mountPath: /etc/config
          imagePullSecrets:
          - name: artifactory-docker
          volumes:
          - name: config-volume
            configMap:
              name: jim-config
              items:
              - key: config.json
                path: config.json
              - key: twitter_complaints_small.json
                path: twitter_complaints_small.json
EOF
```
## 4. Try the twitter dataset:
4.1 Export your image name from step 1.7 above, like this:
```
export IMAGE=docker-na-public.artifactory.swg-devops.com/wcp-ai-foundation-team-docker-virtual/sft-trainer:jb-test-v0.1.0-rc.1_ubi9_py311
```
### single GPU twitter fine-tuning
```
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: jim-config
data:
  config.json: |
    {
      "model_name_or_path": "Maykeye/TinyLLama-v0",
      "training_data_path": "/data/input/twitter_complaints.json",
      "output_dir": "/data/output/jim",
      "num_train_epochs": 10.0,
      "per_device_train_batch_size": 4,
      "per_device_eval_batch_size": 4,
      "gradient_accumulation_steps": 4,
      "learning_rate": 0.03,
      "weight_decay": 0.000001,
      "lr_scheduler_type": "cosine",
      "logging_steps": 1.0,
      "packing": false,
      "include_tokens_per_second": true,
      "response_template": "### Label:",
      "dataset_text_field": "output",
      "use_flash_attn": false,
      "tokenizer_name_or_path": "Maykeye/TinyLLama-v0"
    }
---
apiVersion: kubeflow.org/v1
kind: PyTorchJob
metadata:
  name: jim-test-image-1
  namespace: fmaas-kubeflow-trainer
spec:
  pytorchReplicaSpecs:
    Master:
      replicas: 1
      restartPolicy: Never
      template:
        metadata: {}
        spec:
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: nvidia.com/gpu.product
                    operator: In
                    values:
                    - NVIDIA-A100-SXM4-80GB
          containers:
          - env:
            - name: SFT_TRAINER_CONFIG_JSON_PATH
              value: /etc/config/config.json
            image:  $IMAGE
            imagePullPolicy: IfNotPresent
            name: pytorch
            resources:
              limits:
                memory: 20Gi
                nvidia.com/gpu: "1"
            volumeMounts:
            - mountPath: /data/output
              name: output
            - mountPath: /etc/config
              name: config-volume
            - mountPath: /data/models
              name: models
            - mountPath: /data/input
              name: input-data
          imagePullSecrets:
          - name: artifactory-docker
          volumes:
          - name: output
            persistentVolumeClaim:
              claimName: cos-ray-output
          - name: models
            persistentVolumeClaim:
              claimName: llama-model-pvc
          - name: input-data
            persistentVolumeClaim:
              claimName: cos-ray-test
          - configMap:
              items:
              - key: config.json
                path: config.json
              name: jim-config
            name: config-volume
EOF
```

### multi GPU twitter fine-tuning
```
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: jim-config
data:
  config.json: |
    {
      "model_name_or_path": "Maykeye/TinyLLama-v0",
      "training_data_path": "/data/input/twitter_complaints.json",
      "output_dir": "/data/output/jim",
      "num_train_epochs": 10.0,
      "per_device_train_batch_size": 4,
      "per_device_eval_batch_size": 4,
      "gradient_accumulation_steps": 4,
      "learning_rate": 0.03,
      "weight_decay": 0.000001,
      "lr_scheduler_type": "cosine",
      "logging_steps": 1.0,
      "packing": false,
      "include_tokens_per_second": true,
      "response_template": "### Label:",
      "dataset_text_field": "output",
      "use_flash_attn": false,
      "tokenizer_name_or_path": "Maykeye/TinyLLama-v0"
    }
---
apiVersion: kubeflow.org/v1
kind: PyTorchJob
metadata:
  name: jim-test-image-1
  namespace: fmaas-kubeflow-trainer
spec:
  pytorchReplicaSpecs:
    Master:
      replicas: 1
      restartPolicy: Never
      template:
        metadata: {}
        spec:
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: nvidia.com/gpu.product
                    operator: In
                    values:
                    - NVIDIA-A100-SXM4-80GB
          containers:
          - env:
            - name: SFT_TRAINER_CONFIG_JSON_PATH
              value: /etc/config/config.json
            image:  $IMAGE
            imagePullPolicy: IfNotPresent
            name: pytorch
            resources:
              limits:
                memory: 20Gi
                nvidia.com/gpu: "2"
            volumeMounts:
            - mountPath: /data/output
              name: output
            - mountPath: /etc/config
              name: config-volume
            - mountPath: /data/models
              name: models
            - mountPath: /data/input
              name: input-data
          imagePullSecrets:
          - name: artifactory-docker
          volumes:
          - name: output
            persistentVolumeClaim:
              claimName: cos-ray-output
          - name: models
            persistentVolumeClaim:
              claimName: llama-model-pvc
          - name: input-data
            persistentVolumeClaim:
              claimName: cos-ray-test
          - configMap:
              items:
              - key: config.json
                path: config.json
              name: jim-config
            name: config-volume
EOF
```
### single GPU twitter LoRA tuning
```
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: jim-config
data:
  config.json: |
    {
      "accelerate_launch_args": {
          "num_processes": 1
      },
      "model_name_or_path": "Maykeye/TinyLLama-v0",
      "tokenizer_name_or_path": "Maykeye/TinyLLama-v0",
      "training_data_path": "/data/input/twitter_complaints.json",
      "output_dir": "/data/output/jim/",
      "num_train_epochs": 10.0,
      "per_device_train_batch_size": 4,
      "per_device_eval_batch_size": 4,
      "gradient_accumulation_steps": 1,
      "learning_rate": 1e-4,
      "weight_decay": 0.000001,
      "lr_scheduler_type": "cosine",
      "logging_steps": 1.0,
      "packing": false,
      "include_tokens_per_second": true,
      "response_template": "### Label:",
      "dataset_text_field": "output",
      "use_flash_attn": false,
      "peft_method": "lora",
      "r": 8,
      "lora_alpha": 16,
      "lora_dropout": 0.05
    }
---
apiVersion: kubeflow.org/v1
kind: PyTorchJob
metadata:
  name: jim-test-image-1
  namespace: fmaas-kubeflow-trainer
spec:
  pytorchReplicaSpecs:
    Master:
      replicas: 1
      restartPolicy: Never
      template:
        metadata: {}
        spec:
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: nvidia.com/gpu.product
                    operator: In
                    values:
                    - NVIDIA-A100-SXM4-80GB
          containers:
          - env:
            - name: SFT_TRAINER_CONFIG_JSON_PATH
              value: /etc/config/config.json
            image:  $IMAGE
            imagePullPolicy: IfNotPresent
            name: pytorch
            resources:
              limits:
                memory: 40Gi
                nvidia.com/gpu: "1"
            volumeMounts:
            - mountPath: /data/output
              name: output
            - mountPath: /etc/config
              name: config-volume
            - mountPath: /data/models
              name: models
            - mountPath: /data/input
              name: input-data
          imagePullSecrets:
          - name: artifactory-docker
          volumes:
          - name: output
            persistentVolumeClaim:
              claimName: cos-ray-output
          - name: models
            persistentVolumeClaim:
              claimName: llama-model-pvc
          - name: input-data
            persistentVolumeClaim:
              claimName: cos-ray-test
          - configMap:
              items:
              - key: config.json
                path: config.json
              name: jim-config
            name: config-volume
EOF
```
### multi GPU twitter LoRA tuning
```
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: jim-config
data:
  config.json: |
    {
      "accelerate_launch_args": {
          "num_processes": 2
      },
      "model_name_or_path": "Maykeye/TinyLLama-v0",
      "tokenizer_name_or_path": "Maykeye/TinyLLama-v0",
      "training_data_path": "/data/input/twitter_complaints.json",
      "output_dir": "/data/output/jim/",
      "num_train_epochs": 10.0,
      "per_device_train_batch_size": 4,
      "per_device_eval_batch_size": 4,
      "gradient_accumulation_steps": 1,
      "learning_rate": 1e-4,
      "weight_decay": 0.000001,
      "lr_scheduler_type": "cosine",
      "logging_steps": 1.0,
      "packing": false,
      "include_tokens_per_second": true,
      "response_template": "### Label:",
      "dataset_text_field": "output",
      "use_flash_attn": false,
      "peft_method": "lora",
      "r": 8,
      "lora_alpha": 16,
      "lora_dropout": 0.05
    }
---
apiVersion: kubeflow.org/v1
kind: PyTorchJob
metadata:
  name: jim-test-image-1
  namespace: fmaas-kubeflow-trainer
spec:
  pytorchReplicaSpecs:
    Master:
      replicas: 1
      restartPolicy: Never
      template:
        metadata: {}
        spec:
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: nvidia.com/gpu.product
                    operator: In
                    values:
                    - NVIDIA-A100-SXM4-80GB
          containers:
          - env:
            - name: SFT_TRAINER_CONFIG_JSON_PATH
              value: /etc/config/config.json
            image:  $IMAGE
            imagePullPolicy: IfNotPresent
            name: pytorch
            resources:
              limits:
                memory: 40Gi
                nvidia.com/gpu: "2"
            volumeMounts:
            - mountPath: /data/output
              name: output
            - mountPath: /etc/config
              name: config-volume
            - mountPath: /data/models
              name: models
            - mountPath: /data/input
              name: input-data
          imagePullSecrets:
          - name: artifactory-docker
          volumes:
          - name: output
            persistentVolumeClaim:
              claimName: cos-ray-output
          - name: models
            persistentVolumeClaim:
              claimName: llama-model-pvc
          - name: input-data
            persistentVolumeClaim:
              claimName: cos-ray-test
          - configMap:
              items:
              - key: config.json
                path: config.json
              name: jim-config
            name: config-volume
EOF
```
## 5. Try testing with the llama model using llama-13b or 7b model
5.1 Export your image name from step 1.7 above, like this:
```
export IMAGE=docker-na-public.artifactory.swg-devops.com/wcp-ai-foundation-team-docker-virtual/sft-trainer:jb-test-v0.1.0-rc.1_ubi9_py311
```
### single GPU llama fine-tuning
```
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: jim-config
data:
  config.json: |
    {
        "accelerate_launch_args": {
          "num_processes": "1"
        },
        "model_name_or_path": "/data/models/LLaMa/models/hf/7B",
        "tokenizer_name_or_path": "/data/models/LLaMa//models/hf/7B",
        "training_data_path": "/data/input/twitter_complaints.json",
        "output_dir": "/data/output/jim",
        "num_train_epochs": 5.0,
        "per_device_train_batch_size": 40,
        "gradient_accumulation_steps": 4,
        "learning_rate": 1e-5,
        "response_template": "\n### Label:",
        "dataset_text_field": "output",
        "validation_data_path": "/data/input/twitter_complaints.json",
        "evaluation_strategy": "epoch",
        "per_device_eval_batch_size": 4,
        "use_flash_attn": true
    }
---
apiVersion: kubeflow.org/v1
kind: PyTorchJob
metadata:
  name: jim-test-image-1
  namespace: fmaas-kubeflow-trainer
spec:
  pytorchReplicaSpecs:
    Master:
      replicas: 1
      restartPolicy: Never
      template:
        metadata: {}
        spec:
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: nvidia.com/gpu.product
                    operator: In
                    values:
                    - NVIDIA-A100-SXM4-80GB
          containers:
          - env:
            - name: SFT_TRAINER_CONFIG_JSON_PATH
              value: /etc/config/config.json
            image:  $IMAGE
            imagePullPolicy: IfNotPresent
            name: pytorch
            resources:
              limits:
                memory: 20Gi
                nvidia.com/gpu: "1"
            volumeMounts:
            - mountPath: /data/output
              name: output
            - mountPath: /etc/config
              name: config-volume
            - mountPath: /data/models
              name: models
            - mountPath: /data/input
              name: input-data
          imagePullSecrets:
          - name: artifactory-docker
          volumes:
          - name: output
            persistentVolumeClaim:
              claimName: cos-ray-output
          - name: models
            persistentVolumeClaim:
              claimName: llama-model-pvc
          - name: input-data
            persistentVolumeClaim:
              claimName: cos-ray-test
          - configMap:
              items:
              - key: config.json
                path: config.json
              name: jim-config
            name: config-volume
EOF
```
### multi GPU llama fine-tuning
```
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: jim-config
data:
  config.json: |
    {
        "accelerate_launch_args": {
          "num_processes": "1"
        },
        "model_name_or_path": "/data/models/LLaMa/models/hf/7B",
        "tokenizer_name_or_path": "/data/models/LLaMa//models/hf/7B",
        "training_data_path": "/data/input/twitter_complaints.json",
        "output_dir": "/data/output/jim",
        "num_train_epochs": 5.0,
        "per_device_train_batch_size": 40,
        "gradient_accumulation_steps": 4,
        "learning_rate": 1e-5,
        "response_template": "\n### Label:",
        "dataset_text_field": "output",
        "validation_data_path": "/data/input/twitter_complaints.json",
        "evaluation_strategy": "epoch",
        "per_device_eval_batch_size": 4,
        "use_flash_attn": true
    }
---
apiVersion: kubeflow.org/v1
kind: PyTorchJob
metadata:
  name: jim-test-image-1
  namespace: fmaas-kubeflow-trainer
spec:
  pytorchReplicaSpecs:
    Master:
      replicas: 1
      restartPolicy: Never
      template:
        metadata: {}
        spec:
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: nvidia.com/gpu.product
                    operator: In
                    values:
                    - NVIDIA-A100-SXM4-80GB
          containers:
          - env:
            - name: SFT_TRAINER_CONFIG_JSON_PATH
              value: /etc/config/config.json
            image:  $IMAGE
            imagePullPolicy: IfNotPresent
            name: pytorch
            resources:
              limits:
                memory: 20Gi
                nvidia.com/gpu: "2"
            volumeMounts:
            - mountPath: /data/output
              name: output
            - mountPath: /etc/config
              name: config-volume
            - mountPath: /data/models
              name: models
            - mountPath: /data/input
              name: input-data
          imagePullSecrets:
          - name: artifactory-docker
          volumes:
          - name: output
            persistentVolumeClaim:
              claimName: cos-ray-output
          - name: models
            persistentVolumeClaim:
              claimName: llama-model-pvc
          - name: input-data
            persistentVolumeClaim:
              claimName: cos-ray-test
          - configMap:
              items:
              - key: config.json
                path: config.json
              name: jim-config
            name: config-volume
EOF
```
### single GPU llama LoRA tuning
```
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: jim-config
data:
  config.json: |
    {
      "accelerate_launch_args": {
          "num_processes": 1
      },
      "model_name_or_path": "/data/models/LLaMa/models/hf/7B",
      "tokenizer_name_or_path": "/data/models/LLaMa/models/hf/7B",
      "training_data_path": "/data/input/twitter_complaints.json",
      "output_dir": "/data/output/jim/",
      "num_train_epochs": 10.0,
      "per_device_train_batch_size": 4,
      "per_device_eval_batch_size": 4,
      "gradient_accumulation_steps": 1,
      "learning_rate": 1e-4,
      "weight_decay": 0.000001,
      "lr_scheduler_type": "cosine",
      "logging_steps": 1.0,
      "packing": false,
      "include_tokens_per_second": true,
      "response_template": "### Label:",
      "dataset_text_field": "output",
      "use_flash_attn": false,
      "peft_method": "lora",
      "r": 8,
      "lora_alpha": 16,
      "lora_dropout": 0.05
    }
---
apiVersion: kubeflow.org/v1
kind: PyTorchJob
metadata:
  name: jim-test-image-1
  namespace: fmaas-kubeflow-trainer
spec:
  pytorchReplicaSpecs:
    Master:
      replicas: 1
      restartPolicy: Never
      template:
        metadata: {}
        spec:
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: nvidia.com/gpu.product
                    operator: In
                    values:
                    - NVIDIA-A100-SXM4-80GB
          containers:
          - env:
            - name: SFT_TRAINER_CONFIG_JSON_PATH
              value: /etc/config/config.json
            image:  $IMAGE
            imagePullPolicy: IfNotPresent
            name: pytorch
            resources:
              limits:
                memory: 40Gi
                nvidia.com/gpu: "1"
            volumeMounts:
            - mountPath: /data/output
              name: output
            - mountPath: /etc/config
              name: config-volume
            - mountPath: /data/models
              name: models
            - mountPath: /data/input
              name: input-data
          imagePullSecrets:
          - name: artifactory-docker
          volumes:
          - name: output
            persistentVolumeClaim:
              claimName: cos-ray-output
          - name: models
            persistentVolumeClaim:
              claimName: llama-model-pvc
          - name: input-data
            persistentVolumeClaim:
              claimName: cos-ray-test
          - configMap:
              items:
              - key: config.json
                path: config.json
              name: jim-config
            name: config-volume
EOF
```

### multi GPU llama LoRA tuning
```
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: jim-config
data:
  config.json: |
    {
      "accelerate_launch_args": {
          "num_processes": 2
      },
      "model_name_or_path": "/data/models/LLaMa/models/hf/7B",
      "tokenizer_name_or_path": "/data/models/LLaMa/models/hf/7B",
      "training_data_path": "/data/input/twitter_complaints.json",
      "output_dir": "/data/output/jim/",
      "num_train_epochs": 10.0,
      "per_device_train_batch_size": 4,
      "per_device_eval_batch_size": 4,
      "gradient_accumulation_steps": 1,
      "learning_rate": 1e-4,
      "weight_decay": 0.000001,
      "lr_scheduler_type": "cosine",
      "logging_steps": 1.0,
      "packing": false,
      "include_tokens_per_second": true,
      "response_template": "### Label:",
      "dataset_text_field": "output",
      "use_flash_attn": false,
      "peft_method": "lora",
      "r": 8,
      "lora_alpha": 16,
      "lora_dropout": 0.05
    }
---
apiVersion: kubeflow.org/v1
kind: PyTorchJob
metadata:
  name: jim-test-image-1
  namespace: fmaas-kubeflow-trainer
spec:
  pytorchReplicaSpecs:
    Master:
      replicas: 1
      restartPolicy: Never
      template:
        metadata: {}
        spec:
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: nvidia.com/gpu.product
                    operator: In
                    values:
                    - NVIDIA-A100-SXM4-80GB
          containers:
          - env:
            - name: SFT_TRAINER_CONFIG_JSON_PATH
              value: /etc/config/config.json
            image:  $IMAGE
            imagePullPolicy: IfNotPresent
            name: pytorch
            resources:
              limits:
                memory: 40Gi
                nvidia.com/gpu: "2"
            volumeMounts:
            - mountPath: /data/output
              name: output
            - mountPath: /etc/config
              name: config-volume
            - mountPath: /data/models
              name: models
            - mountPath: /data/input
              name: input-data
          imagePullSecrets:
          - name: artifactory-docker
          volumes:
          - name: output
            persistentVolumeClaim:
              claimName: cos-ray-output
          - name: models
            persistentVolumeClaim:
              claimName: llama-model-pvc
          - name: input-data
            persistentVolumeClaim:
              claimName: cos-ray-test
          - configMap:
              items:
              - key: config.json
                path: config.json
              name: jim-config
            name: config-volume
EOF
```

##  Cleanup
6.1 Cleanup your pytorchjobs you're running, for example:
```
oc delete pytorchjob jim-test-image-1
```
6.2 Cleanup your configmap:
```
oc delete cm jim-config
```
