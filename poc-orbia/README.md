# Orbia NKP POC - working files

- orbia-scuba-app/Jenkinsfile        -> replaces Jenkinsfile in the POC copy of demo-ci/scuba-app
- orbia-scuba-gitops/envs/demo/values.yaml, flux/*  -> replace in the POC copy of demo-ci/scuba-gitops
- jenkins/jenkins-values.yaml        -> helm values for Jenkins on cluster A
- ndk/source-ndk-a-to-b.yaml, refgrant.yaml -> NDK protection A -> B
- _to_delete/                        -> superseded file (single-repo HelmRelease), safe to delete

Replace <GH_OWNER>, <CLUSTER_B_NAME>, <CLUSTER_B_NDK_INTERCOM_IP> before use.
Runbooks: see the two docs (customer EN, conductor PT).
