# MQTT Message Schemas

JSON Schema definitions for the MQTT messages of an AASPIRE line's stations (commands, states, positions, planning,
quality results, …).

They are published, by `.github/workflows/pages.yml` on every push to main, under

    https://aau-aaspire.github.io/mqtt_schemas/<file>

and the schemas refer to each other by those URLs. That URL is what an AAS names: aas-model (`SCHEMA_BASE`) puts it as
the supplemental semantic id of an AID DataSchema and builds the DataSchema from the schema. aas-model has this
repository as its `MQTTSchemas` submodule and reads a published URL from that copy (`MQTT_SCHEMAS_DIR` names another),
so building an AAS needs no network.

Moved from AP2030-UNS's GitHub Pages (`aausmartproductionlab.github.io/AP2030-UNS/MQTTSchemas`) on 26 Nov 2026. Part
of [AASPIRE](https://github.com/AAU-AASPIRE/aaspire).
