<!--
  Copyright (c) 2025 ADBC Drivers Contributors

  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

          http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License.
-->

# Validation Suite Setup

1. Set the following environment variables:

   ```shell
   export CLICKZETTA_SERVICE=""
   export CLICKZETTA_WORKSPACE=""
   export CLICKZETTA_INSTANCE=""
   export CLICKZETTA_VCLUSTER=""
   export CLICKZETTA_USERNAME=""
   export CLICKZETTA_PASSWORD=""
   export CLICKZETTA_SCHEMA=""
   ```

   To validate ingestion into a different schema or catalog, optionally set:

   ```shell
   export CLICKZETTA_SECONDARY_SCHEMA=""
   export CLICKZETTA_SECONDARY_CATALOG=""
   export CLICKZETTA_SECONDARY_CATALOG_SCHEMA=""
   ```

   Use a distinct existing schema in the primary workspace for schema tests.
   For catalog tests, set both the second workspace and an existing schema in
   it. If the workspace is new, create the schema explicitly; do not assume
   `public` exists. Use dedicated test schemas: the validation suite creates,
   replaces, and drops tables and needs write access in each configured namespace.

   In GitHub Actions, set the same optional values as secrets in the
   `ClickZetta CI` environment. Without them, the corresponding namespace tests
   are skipped and the generated support table does not mark them as supported.

2. Build the shared library and run the tests from the `go` directory:

   ```shell
   pixi run make
   pixi run validate
   ```

   `pixi run make` builds the platform-specific shared library under `build/`,
   which the validation suite loads.

3. Generate the driver documentation from the test results:

   ```shell
   pixi run gendocs --output generated/
   ```

   This fills in `docs/clickzetta.md` and writes the result to
   `generated/singdata.md`. Run it after a full validation run; partial
   results may produce incomplete docs.

The upstream native `TIME` cases are excluded because SingData does not expose a
native SQL `TIME` type. The Go driver maps Arrow `TIME32` and `TIME64` values to
normalized strings during binding and ingestion; this compatibility mapping is
covered by Go unit and integration tests instead.
