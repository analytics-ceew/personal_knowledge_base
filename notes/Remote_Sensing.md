# Remote Sensing

**Summary**: Notes on satellite and aerial Earth observation — imagery sources, derived products, and the formats, standards and AI systems used to work with them.
**Last updated**: 2026-12-03

---

- [GeoFaham: Domain-Specialized Multi-Agent Geospatial Analytics for Disaster Response](https://arxiv.org/abs/2611.04977): Microsoft-led preprint (Danish, Hacheme, Zaytar et al., 3 Nov 2026) splitting geospatial workflows across four specialist agents — vector operations, map feature retrieval, imagery discovery and raster analysis — under an orchestrator, with a Response Store holding large outputs outside the LLM context window. On GeoFaham-Bench (40 tasks from 17 real disasters) it scores 0.940 against 0.879 for the next-best general coding agent, using 7.5x fewer tokens. Code at [microsoft/GeoFaham](https://github.com/microsoft/GeoFaham). Relates to [[Agentic_Coding]] and [[Climate_Change]]. _Keywords: GeoAI, multi-agent systems, disaster response, orchestration, benchmark, raster-vector analysis_
- [The Technical Debt of Earth Embedding Products](https://cloudnativegeo.org/blog/2026/02/the-technical-debt-of-earth-embedding-products/): Isaac Corley (Wherobots, 28 Feb 2026) compares nine Earth embedding products — Copernicus-Embed, Clay v1/v1.5, Major TOM, Earth Index, AlphaEarth, Tessera and Presto — and argues each ships as a "snowflake" with its own tile scheme, CRS and file format, creating integration debt. Calls for cloud-native standards (GeoParquet, COG, Zarr) and open benchmarks. Relates to [[Embeddings]] and [[Data]]. _Keywords: earth embeddings, interoperability, cloud-native geospatial, GeoParquet, foundation models, technical debt_

---

## Related topics

[[Embeddings]] · [[Agriculture]] · [[Data]] · [[Machine_Learning]] · [[Agentic_Coding]] · [[Climate_Change]]
