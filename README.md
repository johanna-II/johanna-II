<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-blue-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-blue-light.png">
    <img src="assets/banner-blue-light.png" alt="Jane Kim - QA Engineer, SDET, and Test Automation; FE Developer (React/TypeScript)" width="1280">
  </picture>
</p>

<p align="left">
  <img src="https://readme-typing-svg.demolab.com/?lines=Writing+tests+in+Python+and+TypeScript;Testing+billing+APIs+and+web+apps;Checking+cloud+servers+before+QA;Making+tools+to+generate+test+data&amp;font=JetBrains+Mono&amp;size=20&amp;width=620&amp;height=45&amp;center=false&amp;vCenter=true&amp;duration=3000&amp;pause=1200" alt="Writing tests in Python and TypeScript. Testing billing APIs and web apps. Checking cloud servers before QA. Making tools to generate test data">
</p>

## Stack

<img align="right" src="https://github-stats-extended.vercel.app/api/top-langs/?username=johanna-II&amp;layout=normal&amp;langs_count=6&amp;card_width=300" alt="Jane Kim's most used programming languages">

<div align="left">

**Languages**

<p>
  <img src="https://img.shields.io/badge/Python-%233776AB.svg?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-%233178C6.svg?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1E.svg?style=for-the-badge&amp;logo=javascript&amp;logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Solidity-%23363636.svg?style=for-the-badge&amp;logo=solidity&amp;logoColor=white" alt="Solidity">
</p>

**Testing**

<p>
  <img src="https://img.shields.io/badge/pytest-%230A9EDC.svg?style=for-the-badge&amp;logo=pytest&amp;logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Hypothesis-%23A564FA.svg?style=for-the-badge" alt="Hypothesis">
  <img src="https://img.shields.io/badge/Cypress-%2317202C.svg?style=for-the-badge&amp;logo=cypress&amp;logoColor=white" alt="Cypress">
  <img src="https://img.shields.io/badge/Selenium-%2343B02A.svg?style=for-the-badge&amp;logo=selenium&amp;logoColor=white" alt="Selenium">
  <img src="https://img.shields.io/badge/goss-%23555555.svg?style=for-the-badge" alt="goss">
  <img src="https://img.shields.io/badge/Tempest-%23ED1944.svg?style=for-the-badge" alt="Tempest">
  <img src="https://img.shields.io/badge/k6-%237D64FF.svg?style=for-the-badge&amp;logo=k6&amp;logoColor=white" alt="k6">
  <img src="https://img.shields.io/badge/Pact-%233755BE.svg?style=for-the-badge" alt="Pact">
</p>

**Web and infrastructure**

<p>
  <img src="https://img.shields.io/badge/Next.js-%23000000.svg?style=for-the-badge&amp;logo=next.js&amp;logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Cloudflare%20Workers-%23F38020.svg?style=for-the-badge&amp;logo=cloudflare&amp;logoColor=white" alt="Cloudflare Workers">
  <img src="https://img.shields.io/badge/Hono-%23E36002.svg?style=for-the-badge&amp;logo=hono&amp;logoColor=white" alt="Hono">
  <img src="https://img.shields.io/badge/Docker-%232496ED.svg?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Google%20Cloud-%234285F4.svg?style=for-the-badge&amp;logo=google%20cloud&amp;logoColor=white" alt="Google Cloud">
  <img src="https://img.shields.io/badge/GitHub%20Actions-%232088FF.svg?style=for-the-badge&amp;logo=github%20actions&amp;logoColor=white" alt="GitHub Actions">
</p>

</div>

<br clear="both">

## Projects

<details>
<summary><strong>BillingTest</strong> — Tests usage-based billing through the API and in the browser.</summary>

This project has a Python test suite, a Next.js test bench, and a Cloudflare Worker API for testing usage-based billing. You can run the same tests against a local mock or the live Worker.

[Demo](https://billingtest.vercel.app) · [Repository](https://github.com/johanna-II/BillingTest) · [Quality](https://billingtest.vercel.app/quality) · [Edge-case scenarios](https://billingtest.vercel.app/scenarios) · [![BillingTest CI](https://github.com/johanna-II/BillingTest/actions/workflows/ci.yml/badge.svg)](https://github.com/johanna-II/BillingTest/actions/workflows/ci.yml)

<p align="center">
  <a href="https://billingtest.vercel.app"><img src="assets/billingtest-home.png" alt="BillingTest playground showing the happy-path preset, a calculated statement with VAT, and assertion results marked PASS" width="896"></a>
</p>

- There are 2,610 tests: 2,592 pytest cases and 18 Cypress E2E cases.
- I used Pact for consumer contracts. Another check compares the OpenAPI spec with the Worker routes to catch any differences.
- k6 scripts check that response times stay within the latency thresholds. There are also tests for authentication, input validation, and rate limiting, and CI runs CodeQL and dependency scans.

<details>
<summary>More about BillingTest</summary>

The quality dashboard shows the latest result from each of the 7 GitHub Actions workflows on `main`. You can also check the current [API health](https://billing-api.janetheglory.workers.dev/health).

<p align="center">
  <img src="assets/billingtest-quality.png" alt="BillingTest quality dashboard with test-layer counts and live workflow status" width="896">
</p>

</details>

</details>

<details>
<summary><strong>IaaS DBaaS Guard</strong> — Checks cloud servers and their databases before QA starts.</summary>

These build verification tests (BVT) check whether a cloud server and its database are ready for QA. I wrote them at a previous company, where broken build images or out-of-sync clocks would sometimes delay our testing.

[Demo](https://iaas-dbaas-guard.vercel.app) · [Repository](https://github.com/johanna-II/iaas-dbaas-guard) · [Quality](https://iaas-dbaas-guard.vercel.app/quality) · [![IaaS DBaaS Guard CI](https://github.com/johanna-II/iaas-dbaas-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/johanna-II/iaas-dbaas-guard/actions/workflows/ci.yml)

<p align="center">
  <a href="https://iaas-dbaas-guard.vercel.app/scenarios"><img src="assets/iaas-dbaas-guard.png" alt="IaaS DBaaS Guard mock scenarios showing successful runs and failures at specific verification stages" width="896"></a>
</p>

- The mock cycle simulates Tempest checks on the OpenStack control plane and goss checks on the guest VM. The failure scenarios show where provisioning or verification stopped. On a live system, Tempest currently only runs a preflight check.
- The CLI also runs actual goss checks over SSH on Docker or GCP. When I ran it on a GCP VM, it passed 46 checks, including OS packages, time synchronization, and access to PostgreSQL. I used a local PostgreSQL database in place of a managed one. The website has a recording of that run with sensitive information masked.
- There are 167 pytest cases, including unit, integration, contract, performance, security, and live tests.

<p>
  <img src="https://img.shields.io/badge/Python-%233776AB.svg?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Tempest-%23ED1944.svg?style=for-the-badge" alt="Tempest">
  <img src="https://img.shields.io/badge/goss-%23555555.svg?style=for-the-badge" alt="goss">
  <img src="https://img.shields.io/badge/Docker-%232496ED.svg?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Google%20Cloud-%234285F4.svg?style=for-the-badge&amp;logo=google%20cloud&amp;logoColor=white" alt="Google Cloud">
  <img src="https://img.shields.io/badge/Next.js-%23000000.svg?style=for-the-badge&amp;logo=next.js&amp;logoColor=white" alt="Next.js">
</p>

</details>

<details>
<summary><strong>Kaia Edition Factory</strong> — Creates 42 sets of NFT test data with one command.</summary>

This CLI generates NFT test data for Kaia KIP-17 editions. Before I wrote it, QA, product managers, and other teams uploaded images and entered the details by hand on a shared back-office page. Sometimes an image would fail frontend validation. If the page itself had a problem, testing stopped completely.

[Demo](https://kaia-edition-factory.vercel.app) · [Repository](https://github.com/johanna-II/kaia-edition-factory) · [Quality](https://kaia-edition-factory.vercel.app/quality) · [Download test data](https://kaia-edition-factory.vercel.app/test-data/kaia-test-data.zip) · [![Kaia Edition Factory CI](https://github.com/johanna-II/kaia-edition-factory/actions/workflows/ci.yml/badge.svg)](https://github.com/johanna-II/kaia-edition-factory/actions/workflows/ci.yml)

<p align="center">
  <a href="https://kaia-edition-factory.vercel.app/#test-data"><img src="assets/kaia-edition-factory.png" alt="Kaia Edition Factory generated test data with coin, bank, and mobile payments and a one-time airdrop" width="896"></a>
</p>

- One command creates 42 data sets. There are 7 distribution types, including coin and bank payments, one-time airdrops, and auctions. Each comes with landscape, portrait, and square images in 2 resolutions.
- It works offline and generates the images, metadata, and expected results. For example, if the same account tries to claim an airdrop twice, the second claim should be rejected. My goal is to cut test preparation time by 98% or more.
- There are 727 pytest cases. The public demo uses a mock chain, and the CLI only runs live operations on the Kairos testnet.

<p>
  <img src="https://img.shields.io/badge/Python-%233776AB.svg?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-%233178C6.svg?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Solidity-%23363636.svg?style=for-the-badge&amp;logo=solidity&amp;logoColor=white" alt="Solidity">
  <img src="https://img.shields.io/badge/pytest-%230A9EDC.svg?style=for-the-badge&amp;logo=pytest&amp;logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Next.js-%23000000.svg?style=for-the-badge&amp;logo=next.js&amp;logoColor=white" alt="Next.js">
</p>

</details>

<details>
<summary><strong>Other projects</strong></summary>

| Project | Description |
|---------|----------------|
| [naver_e2e_test](https://github.com/johanna-II/naver_e2e_test) | E2E tests for Naver login and signup, written in Python with Selenium. Runs in Docker. |
| [portfolio](https://github.com/johanna-II/portfolio) | Source code for my personal portfolio, built with Next.js and TypeScript. |

</details>

## Contact

LinkedIn: [linkedin.com/in/doeun-jane-kim](https://linkedin.com/in/doeun-jane-kim)
