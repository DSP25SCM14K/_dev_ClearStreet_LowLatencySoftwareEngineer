# _dev_ClearStreet_LowLatencySoftwareEngineer

Portfolio for Dev Kumar. Responsive static site with an animated order-flow background, execution signal chart, rotating engineering focus, order-lifecycle diagram, all resume experience bullets, and searchable project cards. No LinkedIn link or footer.

## Company and role research

Clear Street says it is replacing legacy capital-markets infrastructure with a cloud-native platform spanning execution, clearing, custody, financing, and securities lending. The Low Latency role is on its Active team, whose stated mission is best execution across asset classes and markets. The team describes a cloud-based platform with liquidity-venue access, sophisticated order handling, and workflows for active and institutional users.

**Role scope.** The Senior / Staff Software Engineer, Low Latency posting focuses on building and scaling Rust order and execution-management infrastructure, including distributed trading services; balancing execution speed with fault tolerance and strict correctness; developing venue abstractions and audit-ready controls; and translating CAT, Reg NMS, and MiFID requirements into testable platform capabilities. The posting values production low-latency experience in Rust or C++, order-lifecycle knowledge, and protocols such as FIX, ITCH, and OUCH. It lists Rust, Aeron, Kafka, PostgreSQL, Kubernetes, gRPC, and Snowflake in the Active team stack.

**Resume evidence.** The resume maps directly to the system concerns: 38% lower tick-to-trade latency; 12+ venues at 99.99% availability; zero order-state divergence during three-zone failover; pre-trade limits under 3 microseconds; CAT and MiFID II reporting with zero rejects; Reg NMS smart routing; distributed services at 2M+ orders/day; plus Rust, C++, Kafka, Kubernetes, FIX/OUCH, deterministic replay, and immutable audit records.

## Sources

- [Clear Street — Senior / Staff Software Engineer, Low Latency (official posting)](https://job-boards.greenhouse.io/clearstreet/jobs/8359328)
- [Clear Street — company and platform](https://www.clearstreet.com/)
- [Clear Street — execution and trading](https://www.clearstreet.io/services/execution-trading)
- [Clear Street — careers](https://www.clearstreet.io/careers)

## Projects

All user-supplied project source links are included. Technical Demo links appear only for projects with supplied demo URLs. The resume projects OxideHV and the CME MDP 3.0 feed handler are highlighted.

## Publish

GitHub Actions deploys this static site to GitHub Pages on pushes to `main`.
