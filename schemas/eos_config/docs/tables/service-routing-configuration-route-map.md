<!--
  ~ Copyright (c) 2026 Arista Networks, Inc.
  ~ Use of this source code is governed by the Apache License 2.0
  ~ that can be found in the LICENSE file.
  -->
=== "Table"

    | Variable | Type | Required | Default | Value Restrictions | Description |
    | -------- | ---- | -------- | ------- | ------------------ | ----------- |
    | [<samp>service_routing_configuration_route_map</samp>](## "service_routing_configuration_route_map") | Dictionary |  |  |  |  |
    | [<samp>&nbsp;&nbsp;set_operations_sequential</samp>](## "service_routing_configuration_route_map.set_operations_sequential") | Boolean |  |  |  | Process the set operations of route-map clauses in sequence order.<br>By default, EOS processes additions before deletions of cumulative path attributes (`merged`). |
    | [<samp>&nbsp;&nbsp;no_set_community_explicit_members</samp>](## "service_routing_configuration_route_map.no_set_community_explicit_members") | Boolean |  |  |  | Make the `no set community ...` route-map command only remove the specified communities. |

=== "YAML"

    ```yaml
    service_routing_configuration_route_map:

      # Process the set operations of route-map clauses in sequence order.
      # By default, EOS processes additions before deletions of cumulative path attributes (`merged`).
      set_operations_sequential: <bool>

      # Make the `no set community ...` route-map command only remove the specified communities.
      no_set_community_explicit_members: <bool>
    ```
