<!--

********************************************************************************

WARNING:

    DO NOT EDIT "sapmachine/README.md"

    IT IS AUTO-GENERATED

    (from the other files in "sapmachine/" combined with a set of templates)

********************************************************************************

-->

**Note:** this is the "per-architecture" repository for the `amd64` builds of [the `sapmachine` official image](https://hub.docker.com/_/sapmachine) -- for more information, see ["Architectures other than amd64?" in the official images documentation](https://github.com/docker-library/official-images#architectures-other-than-amd64) and ["An image's source changed in Git, now what?" in the official images FAQ](https://github.com/docker-library/faq#an-images-source-changed-in-git-now-what).

# Quick reference

-	**Maintained by**:  
	[The SapMachine Team](https://github.com/SAP/SapMachine)

-	**Where to get help**:  
	send an email to sapmachine@sap.com

# Supported tags and respective `Dockerfile` links

-	[`jre-headless-ubuntu-resolute`, `jre-headless-ubuntu-26.04`, `27-jre-headless-ubuntu-resolute`, `27-jre-headless-ubuntu-26.04`, `27.0.1.1-jre-headless-ubuntu-resolute`, `27.0.1.1-jre-headless-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/1848ba2835ccd486366932f070dd4d0ac4782b23/dockerfiles/27/ubuntu/26_04/jre-headless/Dockerfile)

-	[`jre-ubuntu-resolute`, `jre-ubuntu-26.04`, `27-jre-ubuntu-resolute`, `27-jre-ubuntu-26.04`, `27.0.1.1-jre-ubuntu-resolute`, `27.0.1.1-jre-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/1848ba2835ccd486366932f070dd4d0ac4782b23/dockerfiles/27/ubuntu/26_04/jre/Dockerfile)

-	[`jdk-headless-ubuntu-resolute`, `jdk-headless-ubuntu-26.04`, `27-jdk-headless-ubuntu-resolute`, `27-jdk-headless-ubuntu-26.04`, `27.0.1.1-jdk-headless-ubuntu-resolute`, `27.0.1.1-jdk-headless-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/1848ba2835ccd486366932f070dd4d0ac4782b23/dockerfiles/27/ubuntu/26_04/jdk-headless/Dockerfile)

-	[`ubuntu-resolute`, `ubuntu-26.04`, `jdk-ubuntu-resolute`, `jdk-ubuntu-26.04`, `27-ubuntu-resolute`, `27-ubuntu-26.04`, `27-jdk-ubuntu-resolute`, `27-jdk-ubuntu-26.04`, `27.0.1.1-ubuntu-resolute`, `27.0.1.1-ubuntu-26.04`, `27.0.1.1-jdk-ubuntu-resolute`, `27.0.1.1-jdk-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/1848ba2835ccd486366932f070dd4d0ac4782b23/dockerfiles/27/ubuntu/26_04/jdk/Dockerfile)

-	[`jre-headless`, `jre-headless-ubuntu`, `27-jre-headless`, `27-jre-headless-ubuntu`, `27.0.1.1-jre-headless`, `27.0.1.1-jre-headless-ubuntu`, `jre-headless-ubuntu-noble`, `jre-headless-ubuntu-24.04`, `27-jre-headless-ubuntu-noble`, `27-jre-headless-ubuntu-24.04`, `27.0.1.1-jre-headless-ubuntu-noble`, `27.0.1.1-jre-headless-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/ubuntu/24_04/jre-headless/Dockerfile)

-	[`jre`, `jre-ubuntu`, `27-jre`, `27-jre-ubuntu`, `27.0.1.1-jre`, `27.0.1.1-jre-ubuntu`, `jre-ubuntu-noble`, `jre-ubuntu-24.04`, `27-jre-ubuntu-noble`, `27-jre-ubuntu-24.04`, `27.0.1.1-jre-ubuntu-noble`, `27.0.1.1-jre-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/ubuntu/24_04/jre/Dockerfile)

-	[`jdk-headless`, `jdk-headless-ubuntu`, `27-jdk-headless`, `27-jdk-headless-ubuntu`, `27.0.1.1-jdk-headless`, `27.0.1.1-jdk-headless-ubuntu`, `jdk-headless-ubuntu-noble`, `jdk-headless-ubuntu-24.04`, `27-jdk-headless-ubuntu-noble`, `27-jdk-headless-ubuntu-24.04`, `27.0.1.1-jdk-headless-ubuntu-noble`, `27.0.1.1-jdk-headless-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/ubuntu/24_04/jdk-headless/Dockerfile)

-	[`latest`, `ubuntu`, `jdk`, `jdk-ubuntu`, `27`, `27-ubuntu`, `27.0.1.1`, `27.0.1.1-ubuntu`, `27-jdk`, `27-jdk-ubuntu`, `27.0.1.1-jdk`, `27.0.1.1-jdk-ubuntu`, `ubuntu-noble`, `ubuntu-24.04`, `jdk-ubuntu-noble`, `jdk-ubuntu-24.04`, `27-ubuntu-noble`, `27-ubuntu-24.04`, `27-jdk-ubuntu-noble`, `27-jdk-ubuntu-24.04`, `27.0.1.1-ubuntu-noble`, `27.0.1.1-ubuntu-24.04`, `27.0.1.1-jdk-ubuntu-noble`, `27.0.1.1-jdk-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/ubuntu/24_04/jdk/Dockerfile)

-	[`jre-headless-ubuntu-jammy`, `jre-headless-ubuntu-22.04`, `27-jre-headless-ubuntu-jammy`, `27-jre-headless-ubuntu-22.04`, `27.0.1.1-jre-headless-ubuntu-jammy`, `27.0.1.1-jre-headless-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/ubuntu/22_04/jre-headless/Dockerfile)

-	[`jre-ubuntu-jammy`, `jre-ubuntu-22.04`, `27-jre-ubuntu-jammy`, `27-jre-ubuntu-22.04`, `27.0.1.1-jre-ubuntu-jammy`, `27.0.1.1-jre-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/ubuntu/22_04/jre/Dockerfile)

-	[`jdk-headless-ubuntu-jammy`, `jdk-headless-ubuntu-22.04`, `27-jdk-headless-ubuntu-jammy`, `27-jdk-headless-ubuntu-22.04`, `27.0.1.1-jdk-headless-ubuntu-jammy`, `27.0.1.1-jdk-headless-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/ubuntu/22_04/jdk-headless/Dockerfile)

-	[`ubuntu-jammy`, `ubuntu-22.04`, `jdk-ubuntu-jammy`, `jdk-ubuntu-22.04`, `27-ubuntu-jammy`, `27-ubuntu-22.04`, `27-jdk-ubuntu-jammy`, `27-jdk-ubuntu-22.04`, `27.0.1.1-ubuntu-jammy`, `27.0.1.1-ubuntu-22.04`, `27.0.1.1-jdk-ubuntu-jammy`, `27.0.1.1-jdk-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/ubuntu/22_04/jdk/Dockerfile)

-	[`jre-alpine-3.25`, `27-jre-alpine-3.25`, `27.0.1.1-jre-alpine-3.25`](https://github.com/SAP/SapMachine-infrastructure/blob/433c96ade6bf715805453462af284cd83af800df/dockerfiles/27/alpine/3_25/jre/Dockerfile)

-	[`alpine-3.25`, `jdk-alpine-3.25`, `27-alpine-3.25`, `27-jdk-alpine-3.25`, `27.0.1.1-alpine-3.25`, `27.0.1.1-jdk-alpine-3.25`](https://github.com/SAP/SapMachine-infrastructure/blob/433c96ade6bf715805453462af284cd83af800df/dockerfiles/27/alpine/3_25/jdk/Dockerfile)

-	[`jre-alpine`, `27-jre-alpine`, `27.0.1.1-jre-alpine`, `jre-alpine-3.24`, `27-jre-alpine-3.24`, `27.0.1.1-jre-alpine-3.24`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/alpine/3_24/jre/Dockerfile)

-	[`alpine`, `jdk-alpine`, `27-alpine`, `27.0.1.1-alpine`, `27-jdk-alpine`, `27.0.1.1-jdk-alpine`, `alpine-3.24`, `jdk-alpine-3.24`, `27-alpine-3.24`, `27-jdk-alpine-3.24`, `27.0.1.1-alpine-3.24`, `27.0.1.1-jdk-alpine-3.24`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/alpine/3_24/jdk/Dockerfile)

-	[`jre-alpine-3.23`, `27-jre-alpine-3.23`, `27.0.1.1-jre-alpine-3.23`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/alpine/3_23/jre/Dockerfile)

-	[`alpine-3.23`, `jdk-alpine-3.23`, `27-alpine-3.23`, `27-jdk-alpine-3.23`, `27.0.1.1-alpine-3.23`, `27.0.1.1-jdk-alpine-3.23`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/alpine/3_23/jdk/Dockerfile)

-	[`jre-alpine-3.22`, `27-jre-alpine-3.22`, `27.0.1.1-jre-alpine-3.22`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/alpine/3_22/jre/Dockerfile)

-	[`alpine-3.22`, `jdk-alpine-3.22`, `27-alpine-3.22`, `27-jdk-alpine-3.22`, `27.0.1.1-alpine-3.22`, `27.0.1.1-jdk-alpine-3.22`](https://github.com/SAP/SapMachine-infrastructure/blob/d035be18175ab37c5db86b23424fab81dcc1c8f9/dockerfiles/27/alpine/3_22/jdk/Dockerfile)

-	[`lts-jre-headless-ubuntu-resolute`, `lts-jre-headless-ubuntu-26.04`, `25-jre-headless-ubuntu-resolute`, `25-jre-headless-ubuntu-26.04`, `25.0.5.1-jre-headless-ubuntu-resolute`, `25.0.5.1-jre-headless-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d118999abbccbcb12293cf5304fe40eadd3ec6aa/dockerfiles/25/ubuntu/26_04/jre-headless/Dockerfile)

-	[`lts-jre-ubuntu-resolute`, `lts-jre-ubuntu-26.04`, `25-jre-ubuntu-resolute`, `25-jre-ubuntu-26.04`, `25.0.5.1-jre-ubuntu-resolute`, `25.0.5.1-jre-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d118999abbccbcb12293cf5304fe40eadd3ec6aa/dockerfiles/25/ubuntu/26_04/jre/Dockerfile)

-	[`lts-jdk-headless-ubuntu-resolute`, `lts-jdk-headless-ubuntu-26.04`, `25-jdk-headless-ubuntu-resolute`, `25-jdk-headless-ubuntu-26.04`, `25.0.5.1-jdk-headless-ubuntu-resolute`, `25.0.5.1-jdk-headless-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d118999abbccbcb12293cf5304fe40eadd3ec6aa/dockerfiles/25/ubuntu/26_04/jdk-headless/Dockerfile)

-	[`lts-ubuntu-resolute`, `lts-ubuntu-26.04`, `lts-jdk-ubuntu-resolute`, `lts-jdk-ubuntu-26.04`, `25-ubuntu-resolute`, `25-ubuntu-26.04`, `25-jdk-ubuntu-resolute`, `25-jdk-ubuntu-26.04`, `25.0.5.1-ubuntu-resolute`, `25.0.5.1-ubuntu-26.04`, `25.0.5.1-jdk-ubuntu-resolute`, `25.0.5.1-jdk-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/d118999abbccbcb12293cf5304fe40eadd3ec6aa/dockerfiles/25/ubuntu/26_04/jdk/Dockerfile)

-	[`25-jre-headless`, `25-jre-headless-ubuntu`, `25.0.5.1-jre-headless`, `25.0.5.1-jre-headless-ubuntu`, `lts-jre-headless-ubuntu`, `lts-jre-headless-ubuntu-noble`, `lts-jre-headless-ubuntu-24.04`, `25-jre-headless-ubuntu-noble`, `25-jre-headless-ubuntu-24.04`, `25.0.5.1-jre-headless-ubuntu-noble`, `25.0.5.1-jre-headless-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/ubuntu/24_04/jre-headless/Dockerfile)

-	[`25-jre`, `25-jre-ubuntu`, `25.0.5.1-jre`, `25.0.5.1-jre-ubuntu`, `lts-jre-ubuntu`, `lts-jre-ubuntu-noble`, `lts-jre-ubuntu-24.04`, `25-jre-ubuntu-noble`, `25-jre-ubuntu-24.04`, `25.0.5.1-jre-ubuntu-noble`, `25.0.5.1-jre-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/ubuntu/24_04/jre/Dockerfile)

-	[`25-jdk-headless`, `25-jdk-headless-ubuntu`, `25.0.5.1-jdk-headless`, `25.0.5.1-jdk-headless-ubuntu`, `lts-jdk-headless-ubuntu`, `lts-jdk-headless-ubuntu-noble`, `lts-jdk-headless-ubuntu-24.04`, `25-jdk-headless-ubuntu-noble`, `25-jdk-headless-ubuntu-24.04`, `25.0.5.1-jdk-headless-ubuntu-noble`, `25.0.5.1-jdk-headless-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/ubuntu/24_04/jdk-headless/Dockerfile)

-	[`lts`, `lts-ubuntu`, `25`, `25-ubuntu`, `25.0.5.1`, `25.0.5.1-ubuntu`, `25-jdk`, `25-jdk-ubuntu`, `25.0.5.1-jdk`, `25.0.5.1-jdk-ubuntu`, `lts-jdk-ubuntu`, `lts-ubuntu-noble`, `lts-ubuntu-24.04`, `lts-jdk-ubuntu-noble`, `lts-jdk-ubuntu-24.04`, `25-ubuntu-noble`, `25-ubuntu-24.04`, `25-jdk-ubuntu-noble`, `25-jdk-ubuntu-24.04`, `25.0.5.1-ubuntu-noble`, `25.0.5.1-ubuntu-24.04`, `25.0.5.1-jdk-ubuntu-noble`, `25.0.5.1-jdk-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/ubuntu/24_04/jdk/Dockerfile)

-	[`lts-jre-headless-ubuntu-jammy`, `lts-jre-headless-ubuntu-22.04`, `25-jre-headless-ubuntu-jammy`, `25-jre-headless-ubuntu-22.04`, `25.0.5.1-jre-headless-ubuntu-jammy`, `25.0.5.1-jre-headless-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/ubuntu/22_04/jre-headless/Dockerfile)

-	[`lts-jre-ubuntu-jammy`, `lts-jre-ubuntu-22.04`, `25-jre-ubuntu-jammy`, `25-jre-ubuntu-22.04`, `25.0.5.1-jre-ubuntu-jammy`, `25.0.5.1-jre-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/ubuntu/22_04/jre/Dockerfile)

-	[`lts-jdk-headless-ubuntu-jammy`, `lts-jdk-headless-ubuntu-22.04`, `25-jdk-headless-ubuntu-jammy`, `25-jdk-headless-ubuntu-22.04`, `25.0.5.1-jdk-headless-ubuntu-jammy`, `25.0.5.1-jdk-headless-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/ubuntu/22_04/jdk-headless/Dockerfile)

-	[`lts-ubuntu-jammy`, `lts-ubuntu-22.04`, `lts-jdk-ubuntu-jammy`, `lts-jdk-ubuntu-22.04`, `25-ubuntu-jammy`, `25-ubuntu-22.04`, `25-jdk-ubuntu-jammy`, `25-jdk-ubuntu-22.04`, `25.0.5.1-ubuntu-jammy`, `25.0.5.1-ubuntu-22.04`, `25.0.5.1-jdk-ubuntu-jammy`, `25.0.5.1-jdk-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/ubuntu/22_04/jdk/Dockerfile)

-	[`lts-jre-alpine-3.25`, `25-jre-alpine-3.25`, `25.0.5.1-jre-alpine-3.25`](https://github.com/SAP/SapMachine-infrastructure/blob/7707a8e25fb30ccfdca04a1dd7a0cef663e5f946/dockerfiles/25/alpine/3_25/jre/Dockerfile)

-	[`lts-alpine-3.25`, `lts-jdk-alpine-3.25`, `25-alpine-3.25`, `25-jdk-alpine-3.25`, `25.0.5.1-alpine-3.25`, `25.0.5.1-jdk-alpine-3.25`](https://github.com/SAP/SapMachine-infrastructure/blob/7707a8e25fb30ccfdca04a1dd7a0cef663e5f946/dockerfiles/25/alpine/3_25/jdk/Dockerfile)

-	[`lts-jre-alpine`, `25-jre-alpine`, `25.0.5.1-jre-alpine`, `lts-jre-alpine-3.24`, `25-jre-alpine-3.24`, `25.0.5.1-jre-alpine-3.24`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/alpine/3_24/jre/Dockerfile)

-	[`lts-alpine`, `25-alpine`, `25.0.5.1-alpine`, `lts-jdk-alpine`, `25-jdk-alpine`, `25.0.5.1-jdk-alpine`, `lts-alpine-3.24`, `lts-jdk-alpine-3.24`, `25-alpine-3.24`, `25-jdk-alpine-3.24`, `25.0.5.1-alpine-3.24`, `25.0.5.1-jdk-alpine-3.24`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/alpine/3_24/jdk/Dockerfile)

-	[`lts-jre-alpine-3.23`, `25-jre-alpine-3.23`, `25.0.5.1-jre-alpine-3.23`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/alpine/3_23/jre/Dockerfile)

-	[`lts-alpine-3.23`, `lts-jdk-alpine-3.23`, `25-alpine-3.23`, `25-jdk-alpine-3.23`, `25.0.5.1-alpine-3.23`, `25.0.5.1-jdk-alpine-3.23`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/alpine/3_23/jdk/Dockerfile)

-	[`lts-jre-alpine-3.22`, `25-jre-alpine-3.22`, `25.0.5.1-jre-alpine-3.22`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/alpine/3_22/jre/Dockerfile)

-	[`lts-alpine-3.22`, `lts-jdk-alpine-3.22`, `25-alpine-3.22`, `25-jdk-alpine-3.22`, `25.0.5.1-alpine-3.22`, `25.0.5.1-jdk-alpine-3.22`](https://github.com/SAP/SapMachine-infrastructure/blob/8ac135207b87fd6ce5a522daedbd57b9d7c77872/dockerfiles/25/alpine/3_22/jdk/Dockerfile)

-	[`21-jre-headless-ubuntu-resolute`, `21-jre-headless-ubuntu-26.04`, `21.0.13.1-jre-headless-ubuntu-resolute`, `21.0.13.1-jre-headless-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/89c9270eba3d60c9090b21ff740704d0f273258c/dockerfiles/21/ubuntu/26_04/jre-headless/Dockerfile)

-	[`21-jre-ubuntu-resolute`, `21-jre-ubuntu-26.04`, `21.0.13.1-jre-ubuntu-resolute`, `21.0.13.1-jre-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/89c9270eba3d60c9090b21ff740704d0f273258c/dockerfiles/21/ubuntu/26_04/jre/Dockerfile)

-	[`21-jdk-headless-ubuntu-resolute`, `21-jdk-headless-ubuntu-26.04`, `21.0.13.1-jdk-headless-ubuntu-resolute`, `21.0.13.1-jdk-headless-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/89c9270eba3d60c9090b21ff740704d0f273258c/dockerfiles/21/ubuntu/26_04/jdk-headless/Dockerfile)

-	[`21-ubuntu-resolute`, `21-ubuntu-26.04`, `21-jdk-ubuntu-resolute`, `21-jdk-ubuntu-26.04`, `21.0.13.1-ubuntu-resolute`, `21.0.13.1-ubuntu-26.04`, `21.0.13.1-jdk-ubuntu-resolute`, `21.0.13.1-jdk-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/89c9270eba3d60c9090b21ff740704d0f273258c/dockerfiles/21/ubuntu/26_04/jdk/Dockerfile)

-	[`21-jre-headless`, `21-jre-headless-ubuntu`, `21.0.13.1-jre-headless`, `21.0.13.1-jre-headless-ubuntu`, `21-jre-headless-ubuntu-noble`, `21-jre-headless-ubuntu-24.04`, `21.0.13.1-jre-headless-ubuntu-noble`, `21.0.13.1-jre-headless-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/ubuntu/24_04/jre-headless/Dockerfile)

-	[`21-jre`, `21-jre-ubuntu`, `21.0.13.1-jre`, `21.0.13.1-jre-ubuntu`, `21-jre-ubuntu-noble`, `21-jre-ubuntu-24.04`, `21.0.13.1-jre-ubuntu-noble`, `21.0.13.1-jre-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/ubuntu/24_04/jre/Dockerfile)

-	[`21-jdk-headless`, `21-jdk-headless-ubuntu`, `21.0.13.1-jdk-headless`, `21.0.13.1-jdk-headless-ubuntu`, `21-jdk-headless-ubuntu-noble`, `21-jdk-headless-ubuntu-24.04`, `21.0.13.1-jdk-headless-ubuntu-noble`, `21.0.13.1-jdk-headless-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/ubuntu/24_04/jdk-headless/Dockerfile)

-	[`21`, `21-ubuntu`, `21.0.13.1`, `21.0.13.1-ubuntu`, `21-jdk`, `21-jdk-ubuntu`, `21.0.13.1-jdk`, `21.0.13.1-jdk-ubuntu`, `21-ubuntu-noble`, `21-ubuntu-24.04`, `21-jdk-ubuntu-noble`, `21-jdk-ubuntu-24.04`, `21.0.13.1-ubuntu-noble`, `21.0.13.1-ubuntu-24.04`, `21.0.13.1-jdk-ubuntu-noble`, `21.0.13.1-jdk-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/ubuntu/24_04/jdk/Dockerfile)

-	[`21-jre-headless-ubuntu-jammy`, `21-jre-headless-ubuntu-22.04`, `21.0.13.1-jre-headless-ubuntu-jammy`, `21.0.13.1-jre-headless-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/ubuntu/22_04/jre-headless/Dockerfile)

-	[`21-jre-ubuntu-jammy`, `21-jre-ubuntu-22.04`, `21.0.13.1-jre-ubuntu-jammy`, `21.0.13.1-jre-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/ubuntu/22_04/jre/Dockerfile)

-	[`21-jdk-headless-ubuntu-jammy`, `21-jdk-headless-ubuntu-22.04`, `21.0.13.1-jdk-headless-ubuntu-jammy`, `21.0.13.1-jdk-headless-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/ubuntu/22_04/jdk-headless/Dockerfile)

-	[`21-ubuntu-jammy`, `21-ubuntu-22.04`, `21-jdk-ubuntu-jammy`, `21-jdk-ubuntu-22.04`, `21.0.13.1-ubuntu-jammy`, `21.0.13.1-ubuntu-22.04`, `21.0.13.1-jdk-ubuntu-jammy`, `21.0.13.1-jdk-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/ubuntu/22_04/jdk/Dockerfile)

-	[`21-jre-alpine-3.25`, `21.0.13.1-jre-alpine-3.25`](https://github.com/SAP/SapMachine-infrastructure/blob/42066ce9eac3891cc2c8fc2715ca52714339027f/dockerfiles/21/alpine/3_25/jre/Dockerfile)

-	[`21-alpine-3.25`, `21-jdk-alpine-3.25`, `21.0.13.1-alpine-3.25`, `21.0.13.1-jdk-alpine-3.25`](https://github.com/SAP/SapMachine-infrastructure/blob/42066ce9eac3891cc2c8fc2715ca52714339027f/dockerfiles/21/alpine/3_25/jdk/Dockerfile)

-	[`21-jre-alpine`, `21.0.13.1-jre-alpine`, `21-jre-alpine-3.24`, `21.0.13.1-jre-alpine-3.24`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/alpine/3_24/jre/Dockerfile)

-	[`21-alpine`, `21.0.13.1-alpine`, `21-jdk-alpine`, `21.0.13.1-jdk-alpine`, `21-alpine-3.24`, `21-jdk-alpine-3.24`, `21.0.13.1-alpine-3.24`, `21.0.13.1-jdk-alpine-3.24`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/alpine/3_24/jdk/Dockerfile)

-	[`21-jre-alpine-3.23`, `21.0.13.1-jre-alpine-3.23`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/alpine/3_23/jre/Dockerfile)

-	[`21-alpine-3.23`, `21-jdk-alpine-3.23`, `21.0.13.1-alpine-3.23`, `21.0.13.1-jdk-alpine-3.23`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/alpine/3_23/jdk/Dockerfile)

-	[`21-jre-alpine-3.22`, `21.0.13.1-jre-alpine-3.22`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/alpine/3_22/jre/Dockerfile)

-	[`21-alpine-3.22`, `21-jdk-alpine-3.22`, `21.0.13.1-alpine-3.22`, `21.0.13.1-jdk-alpine-3.22`](https://github.com/SAP/SapMachine-infrastructure/blob/8a42c854ac725d94b98c5b9042d331a3038a132f/dockerfiles/21/alpine/3_22/jdk/Dockerfile)

-	[`17-jre-headless-ubuntu-resolute`, `17-jre-headless-ubuntu-26.04`, `17.0.21.1-jre-headless-ubuntu-resolute`, `17.0.21.1-jre-headless-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/2b9cbf2b7cbe8ade83467dd55cdbc021209abb19/dockerfiles/17/ubuntu/26_04/jre-headless/Dockerfile)

-	[`17-jre-ubuntu-resolute`, `17-jre-ubuntu-26.04`, `17.0.21.1-jre-ubuntu-resolute`, `17.0.21.1-jre-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/2b9cbf2b7cbe8ade83467dd55cdbc021209abb19/dockerfiles/17/ubuntu/26_04/jre/Dockerfile)

-	[`17-jdk-headless-ubuntu-resolute`, `17-jdk-headless-ubuntu-26.04`, `17.0.21.1-jdk-headless-ubuntu-resolute`, `17.0.21.1-jdk-headless-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/2b9cbf2b7cbe8ade83467dd55cdbc021209abb19/dockerfiles/17/ubuntu/26_04/jdk-headless/Dockerfile)

-	[`17-ubuntu-resolute`, `17-ubuntu-26.04`, `17-jdk-ubuntu-resolute`, `17-jdk-ubuntu-26.04`, `17.0.21.1-ubuntu-resolute`, `17.0.21.1-ubuntu-26.04`, `17.0.21.1-jdk-ubuntu-resolute`, `17.0.21.1-jdk-ubuntu-26.04`](https://github.com/SAP/SapMachine-infrastructure/blob/2b9cbf2b7cbe8ade83467dd55cdbc021209abb19/dockerfiles/17/ubuntu/26_04/jdk/Dockerfile)

-	[`17-jre-headless`, `17-jre-headless-ubuntu`, `17.0.21.1-jre-headless`, `17.0.21.1-jre-headless-ubuntu`, `17-jre-headless-ubuntu-noble`, `17-jre-headless-ubuntu-24.04`, `17.0.21.1-jre-headless-ubuntu-noble`, `17.0.21.1-jre-headless-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/32bb7bbbe32dbb8d3d97588e523ba7962b957698/dockerfiles/17/ubuntu/24_04/jre-headless/Dockerfile)

-	[`17-jre`, `17-jre-ubuntu`, `17.0.21.1-jre`, `17.0.21.1-jre-ubuntu`, `17-jre-ubuntu-noble`, `17-jre-ubuntu-24.04`, `17.0.21.1-jre-ubuntu-noble`, `17.0.21.1-jre-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/32bb7bbbe32dbb8d3d97588e523ba7962b957698/dockerfiles/17/ubuntu/24_04/jre/Dockerfile)

-	[`17-jdk-headless`, `17-jdk-headless-ubuntu`, `17.0.21.1-jdk-headless`, `17.0.21.1-jdk-headless-ubuntu`, `17-jdk-headless-ubuntu-noble`, `17-jdk-headless-ubuntu-24.04`, `17.0.21.1-jdk-headless-ubuntu-noble`, `17.0.21.1-jdk-headless-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/32bb7bbbe32dbb8d3d97588e523ba7962b957698/dockerfiles/17/ubuntu/24_04/jdk-headless/Dockerfile)

-	[`17`, `17-ubuntu`, `17.0.21.1`, `17.0.21.1-ubuntu`, `17-jdk`, `17-jdk-ubuntu`, `17.0.21.1-jdk`, `17.0.21.1-jdk-ubuntu`, `17-ubuntu-noble`, `17-ubuntu-24.04`, `17-jdk-ubuntu-noble`, `17-jdk-ubuntu-24.04`, `17.0.21.1-ubuntu-noble`, `17.0.21.1-ubuntu-24.04`, `17.0.21.1-jdk-ubuntu-noble`, `17.0.21.1-jdk-ubuntu-24.04`](https://github.com/SAP/SapMachine-infrastructure/blob/32bb7bbbe32dbb8d3d97588e523ba7962b957698/dockerfiles/17/ubuntu/24_04/jdk/Dockerfile)

-	[`17-jre-headless-ubuntu-jammy`, `17-jre-headless-ubuntu-22.04`, `17.0.21.1-jre-headless-ubuntu-jammy`, `17.0.21.1-jre-headless-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/32bb7bbbe32dbb8d3d97588e523ba7962b957698/dockerfiles/17/ubuntu/22_04/jre-headless/Dockerfile)

-	[`17-jre-ubuntu-jammy`, `17-jre-ubuntu-22.04`, `17.0.21.1-jre-ubuntu-jammy`, `17.0.21.1-jre-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/32bb7bbbe32dbb8d3d97588e523ba7962b957698/dockerfiles/17/ubuntu/22_04/jre/Dockerfile)

-	[`17-jdk-headless-ubuntu-jammy`, `17-jdk-headless-ubuntu-22.04`, `17.0.21.1-jdk-headless-ubuntu-jammy`, `17.0.21.1-jdk-headless-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/32bb7bbbe32dbb8d3d97588e523ba7962b957698/dockerfiles/17/ubuntu/22_04/jdk-headless/Dockerfile)

-	[`17-ubuntu-jammy`, `17-ubuntu-22.04`, `17-jdk-ubuntu-jammy`, `17-jdk-ubuntu-22.04`, `17.0.21.1-ubuntu-jammy`, `17.0.21.1-ubuntu-22.04`, `17.0.21.1-jdk-ubuntu-jammy`, `17.0.21.1-jdk-ubuntu-22.04`](https://github.com/SAP/SapMachine-infrastructure/blob/32bb7bbbe32dbb8d3d97588e523ba7962b957698/dockerfiles/17/ubuntu/22_04/jdk/Dockerfile)

# Quick reference (cont.)

-	**Where to file issues**:  
	[GitHub](https://github.com/SAP/SapMachine/issues) For more information see the [SapMachine Wiki](https://github.com/SAP/SapMachine/wiki).

-	**Supported architectures**: ([more info](https://github.com/docker-library/official-images#architectures-other-than-amd64))  
	[`amd64`](https://hub.docker.com/r/amd64/sapmachine/), [`arm64v8`](https://hub.docker.com/r/arm64v8/sapmachine/), [`ppc64le`](https://hub.docker.com/r/ppc64le/sapmachine/)

-	**Published image artifact details**:  
	[repo-info repo's `repos/sapmachine/` directory](https://github.com/docker-library/repo-info/blob/master/repos/sapmachine) ([history](https://github.com/docker-library/repo-info/commits/master/repos/sapmachine))  
	(image metadata, transfer size, etc)

-	**Image updates**:  
	[official-images repo's `library/sapmachine` label](https://github.com/docker-library/official-images/issues?q=label%3Alibrary%2Fsapmachine)  
	[official-images repo's `library/sapmachine` file](https://github.com/docker-library/official-images/blob/master/library/sapmachine) ([history](https://github.com/docker-library/official-images/commits/master/library/sapmachine))

-	**Source of this description**:  
	[docs repo's `sapmachine/` directory](https://github.com/docker-library/docs/tree/master/sapmachine) ([history](https://github.com/docker-library/docs/commits/master/sapmachine))

### Overview

SapMachine is a binary distribution of the [Open Java Development Kit (OpenJDK)](https://openjdk.org/). It is built, quality tested and long-term supported by SAP.

SapMachine is the default Java runtime for [SAP's Business Technology Platform](https://www.sap.com/products/technology-platform.html) and it is also supported as a [Standard JRE](https://github.com/cloudfoundry/java-buildpack/blob/master/docs/jre-sap_machine_jre.md) in the [Cloud Foundry Java Build Pack](https://github.com/cloudfoundry/java-buildpack).

For more information see the [SapMachine website](https://sapmachine.io).

Java and all Java-based trademarks and logos are trademarks or registered trademarks of Oracle and/or its affiliates.

![logo](https://raw.githubusercontent.com/docker-library/docs/7ce76bc750f7a81f6a6eab30a93deb061c4be75e/sapmachine/logo.png)

### How to use this Image

You can pull and test the image with the following commands:

```console
docker pull amd64/sapmachine:latest
docker run -it amd64/sapmachine:latest java -version
```

You can also use the SapMachine image as a base image to run your own jar file:

```dockerfile
FROM amd64/sapmachine:latest
RUN mkdir /opt/myapp
COPY myapp.jar /opt/myapp
CMD ["java", "-jar", "/opt/myapp/myapp.jar"]
```

You can then build and run your own Docker image:

```console
docker build -t myapp .
docker run -it --rm myapp
```

# Image Variants

The `amd64/sapmachine` images come in many flavors, each designed for a specific use case.

## `amd64/sapmachine:<version>`

This is the defacto image. If you are unsure about what your needs are, you probably want to use this one. It is designed to be used both as a throw away container (mount your source code and start the container to start your app), as well as the base to build other images off of.

Some of these tags may have names like jammy, noble, or resolute in them. These are the suite code names for releases of [Ubuntu](https://wiki.ubuntu.com/Releases) and indicate which release the image is based on. If your image needs to install any additional packages beyond what comes with the image, you'll likely want to specify one of these explicitly to minimize breakage when there are new releases of Ubuntu.

## `amd64/sapmachine:<version>-alpine`

This image is based on the popular [Alpine Linux project](https://alpinelinux.org), available in [the `alpine` official image](https://hub.docker.com/_/alpine). Alpine Linux is much smaller than most distribution base images (~5MB), and thus leads to much slimmer images in general.

This variant is useful when final image size being as small as possible is your primary concern. The main caveat to note is that it does use [musl libc](https://musl.libc.org) instead of [glibc and friends](https://www.etalabs.net/compare_libcs.html), so software will often run into issues depending on the depth of their libc requirements/assumptions. See [this Hacker News comment thread](https://news.ycombinator.com/item?id=10782897) for more discussion of the issues that might arise and some pro/con comparisons of using Alpine-based images.

To minimize image size, it's uncommon for additional related tools (such as `git` or `bash`) to be included in Alpine-based images. Using this image as a base, add the things you need in your own Dockerfile (see the [`alpine` image description](https://hub.docker.com/_/alpine/) for examples of how to install packages if you are unfamiliar).

# License

The Dockerfiles and associated scripts are licensed under the [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0.html).

Licenses for the SapMachine product installed within the images:

SapMachine is licensed under the [GNU General Public License (GPL) version with the "CLASSPATH" exception](https://github.com/SAP/SapMachine/blob/sapmachine/LICENSE).

As with all Docker images, these likely also contain other software which may be under other licenses (such as Bash, etc from the base distribution, along with any direct or indirect dependencies of the primary software being contained).

Some additional license information which was able to be auto-detected might be found in [the `repo-info` repository's `sapmachine/` directory](https://github.com/docker-library/repo-info/tree/master/repos/sapmachine).

As for any pre-built image usage, it is the image user's responsibility to ensure that any use of this image complies with any relevant licenses for all software contained within.
