<!-- oe-app-note:auto:2.0.0/24.03-lts-sp4 -->
## 自动沉淀：2.0.0 / 24.03-lts-sp4

Graphiti MCP 2.0.0 requires Python >=3.11 (openEuler 24.03-LTS-SP4 python3 is 3.11.6) and graphiti-core[falkordb]==1.0.1, which requires falkordb>=1.8.0,<2.0.0; the old falkordb==1.2.0 pin must be raised. Upstream 2.0.0 replaces orjson with meteorjson[orjson]==3.13.0 and constrains pillow>=13.0.0; pip resolves no separate orjson package and the meteorjson-orjson shim provides the orjson module. Runtime config no longer has graphiti.group_id, and server startup now requires OPENAI_API_KEY plus a reachable FalkorDB/Neo4j endpoint during initialization.
<!-- /oe-app-note:auto -->
