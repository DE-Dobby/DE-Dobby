<img src="https://capsule-render.vercel.app/api?type=soft&color=24292E&height=120&section=header&text=Daesung%20Kim%20%C2%B7%20Data%20Engineer&fontColor=ffffff&fontSize=32" width="100%" alt="Daesung Kim · Data Engineer" />

<p align="center">
  <strong>Hello! I'm Daesung Kim</strong><br>
  <strong>Data Engineer with 9 years of experience.</strong>
</p>

<br>

## 🧑‍💻 About Me

- Data Engineer with 9 years of experience, building and operating large-scale batch and streaming pipelines on **Spark**, **Iceberg** and **Kafka**.
- Worked mostly in on-premises financial environments handling 1B+ records, and led **Hive → Iceberg** lakehouse migrations.
- Currently building an Iceberg lakehouse with **Polaris**, **SeaweedFS** and **StarRocks**.
- Contribute to open source by reporting and fixing the issues and bugs I run into while using it, mainly around **Iceberg**.
- Exploring multi-agent services with **LangGraph**.

<br>

## 📦 Projects

| Project | Summary | Stack |
|---------|---------|-------|
| [spark-auto-remediation](https://github.com/DE-Dobby/spark-auto-remediation) | Classifies why a Spark job failed, adjusts the one setting that matches the cause, and re-runs it through Airflow. | Spark, Airflow, Kubernetes |
| [cdc-pipeline-flink](https://github.com/DE-Dobby/cdc-pipeline-flink) | CDC pipeline from MySQL binlog through Debezium and Kafka into Iceberg, comparing Avro and Protobuf. | Flink, Kafka, Debezium, Iceberg |
| [jev-rag-cost-benchmark](https://github.com/DE-Dobby/jev-rag-cost-benchmark) | Benchmark of a cheap-model-first cascade for RAG hallucination detection. | Python |

<br>

## 🛠️ Open Source Contributions

| Project | Summary | Type | Link | Date |
|---------|---------|------|------|------|
| ![](https://img.shields.io/badge/PyIceberg-00BFFF?style=for-the-badge&logo=python&logoColor=white) | Stopped `expire_snapshots()` from writing a new metadata version when no snapshot is expired. | Bug Fix (merged) | [PR](https://github.com/apache/iceberg-python/pull/4638) | 26.12 |
| ![](https://img.shields.io/badge/PyIceberg-00BFFF?style=for-the-badge&logo=python&logoColor=white) | Add `clean_expired_metadata()` to remove unused schemas and partition specs when expiring snapshots. | Feature (approved) | [PR](https://github.com/apache/iceberg-python/pull/4636) | 26.12 |
| ![](https://img.shields.io/badge/PyIceberg-00BFFF?style=for-the-badge&logo=python&logoColor=white) | Fix negated predicates matching rows from files that lack a newly added column. | Bug Fix (in review) | [PR](https://github.com/apache/iceberg-python/pull/4614) | 26.12 |
| ![](https://img.shields.io/badge/Iceberg--Rust-00BFFF?style=for-the-badge&logo=rust&logoColor=white) | Add a scan option to ignore recorded delete-file sizes. | Feature (in review) | [PR](https://github.com/apache/iceberg-rust/pull/3811) | 26.12 |
| ![](https://img.shields.io/badge/Polaris-5B4FE9?style=for-the-badge&logo=apache&logoColor=white) | Add a getting-started guide for SeaweedFS. | Docs (in review) | [PR](https://github.com/apache/polaris/pull/6363) | 26.12 |
| ![](https://img.shields.io/badge/StarRocks-F5B800?style=for-the-badge) | Load the latest Iceberg table for metadata table scans. | Bug Fix (in review) | [PR](https://github.com/StarRocks/starrocks/pull/85941) | 26.12 |
| ![](https://img.shields.io/badge/PyIceberg-00BFFF?style=for-the-badge&logo=python&logoColor=white) | Reported the "Failed to delete metadata file" warning on every commit with a REST catalog. | Bug Report | [Issue](https://github.com/apache/iceberg-python/issues/4612) | 26.12 |
| ![](https://img.shields.io/badge/integrity--plane-555555?style=for-the-badge&logo=rust&logoColor=white) | Refused encoded separators and malformed escapes in request paths. | Bug Fix | [PR](https://github.com/JeonDaehong/integrity-plane/pull/25) | 26.11 |
| ![](https://img.shields.io/badge/comio-3776AB?style=for-the-badge&logo=python&logoColor=white) | Fixed `TextFileReader.read()` returning a list instead of a `Page`. | Bug Fix | [PR](https://github.com/sdkim96/comio/pull/2) | 26.06 |

<br>

## 💡 Tech Stack

<p>
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Iceberg-00BFFF?style=for-the-badge&logo=apache&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Flink-E6526F?style=for-the-badge&logo=apacheflink&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Hive-FDEE21?style=for-the-badge&logo=apachehive&logoColor=black" />
  <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" />
  <br>
  <img src="https://img.shields.io/badge/Apache%20Polaris-5B4FE9?style=for-the-badge&logo=apache&logoColor=white" />
  <img src="https://img.shields.io/badge/SeaweedFS-2E8B57?style=for-the-badge" />
  <img src="https://img.shields.io/badge/StarRocks-F5B800?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PyIceberg-00BFFF?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <br>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Scala-DC322F?style=for-the-badge&logo=scala&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
</p>
