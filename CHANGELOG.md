# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## 0.11.0 (2026-12-09)


### Dependencies

* **deps:** Upgrade Logback, AWS SDK, drop gcloud


### Bug Fixes

* enforce S3 conditional writes to prevent ledger overwrites

## 0.10.0 (2026-11-10)


### Features

* Add keyCertSign to root certificate keyUsage
* cap active certificate MultiGauge tag cardinality
* return MBS epoch ID as key_id in entries
* update MBS submodule to 0.14.0 and support new MBS metrics

## 0.9.0 (2026-10-14)


### Bug Fixes

* (server) set Armeria idle timeout to 65s to prevent ALB 502s

## 0.8.0 (2026-09-30)


### Features

* Update submodule MBS to 0.10.0

## 0.7.0 (2026-09-29)


### Features

* upgrade to MBS 0.9.0 and support dynamic certificate live-reload

## 0.6.0 (2026-09-16)


### Dependencies

* **deps:** Update api to release-0.6.0
* **deps:** Update container-tools to release-0.8.0
* **deps:** Update DevKit to release-3.11.0

## 0.5.0 (2026-07-24)


### Features

* Update root certificate validity to expire on 2027-02-02

## 0.4.0 (2026-07-15)


### Dependencies

* **deps:** Update DevKit to release-3.10.0
* **deps:** Update DevKit to release-3.9.0


### Features

* Add metrics-exporter configuration
* Change MBS metrics from counter to gauge
* Expose main certificate validity metric
* Fix cloudwatch-agent metrics namespace
* Integrate MBS metrics
* Introduce metrics module and endpoint
* Introduce Metrics module to support custom metrics
* Update cert validity to be 180 days
* Update container-tools and fix prometheus setup
* Update container-tools to fix enclave watcher resets
* Update MBS. Set SKI in root cert. Set cache-control on backup
* Update root certificate validity to expire on 2027-02-01

## 0.3.0 (2026-06-01)


### Dependencies

* **deps:** Update DevKit to release-3.8.0


### Features

* Update operator/ part of Tledger's root cert spiffe_id
* update root cert SPIFFE ID format


### Bug Fixes

* Bump submodule mbs to store root_cert as PEM format
* tledger name mismatch between ami build and terraform

## 0.2.0 (2026-05-27)


### Dependencies

* **deps:** Update DevKit to release-3.6.0
* **deps:** Update DevKit to release-3.7.0


### Features

* enable enclave logging and clean up build defs boilerplate

## 0.1.0 (2026-05-12)


### Features

* Initial release
