# Access Control Lists (ACL) Implementation and Documentation

This document explains the implementation and functionality of the ACL system in the MTD DDoS Proxy project. It provides an overview of the available features, configuration options, and examples to help developers and administrators effectively use and extend the ACL capabilities.

---

## Overview

The ACL system in this project allows you to define rules to control access to resources based on various conditions. Each rule specifies:

- **Condition**: The criteria to match a request (e.g., path, method, headers, IP).
- **Action**: The operation to perform if the condition is met (`allow`, `deny`, or `redirect`).
- **Options**: Additional parameters for actions (e.g., redirect URL, header name for custom IP detection).

Rules are defined in a YAML file and applied to incoming HTTP requests.

---

## ACL Structure

Each rule in the ACL configuration file has the following fields:

| Field       | Type     | Description                                                                                     |
|-------------|----------|-------------------------------------------------------------------------------------------------|
| `name`      | String   | A unique name for the rule.                                                                     |
| `condition` | String   | The matching condition (e.g., `path_beg`, `method`, `ip_src`).                                  |
| `value`     | Mixed    | The value to match against. The type depends on the condition (e.g., string, map).              |
| `action`    | String   | The action to perform (`deny`, `redirect`, or `allow`).                                         |
| `options`   | Array    | Additional options for the rule (e.g., redirect URLs, custom headers).                         |

---

## Available Conditions

Below are the supported conditions with examples:

### Path-Based Conditions

- **`path_beg`**: Matches if the URL path begins with the specified value.
  - Example: `/admin`
- **`path_end`**: Matches if the URL path ends with the specified value.
  - Example: `.jpg`
- **`path_sub`**: Matches if the URL path contains the specified value.
  - Example: `/user/`

### Method-Based Conditions

- **`method`**: Matches the HTTP method (case-insensitive).
  - Example: `GET`, `POST`

### Header-Based Conditions

- **`header`**: Matches the value of a specific header.
  - Options: Specify the header name in `options`.
  - Example: Block `User-Agent` equal to `EvilBot`.

### Query Parameter-Based Conditions

- **`query_param`**: Checks for the presence of a query parameter.
  - Example: `token`
- **`query_param_val`**: Checks for a specific value of a query parameter.
  - Example: `token=abc123`

### IP-Based Conditions

- **`ip_src`**: Matches the exact source IP address.
  - Example: `192.168.1.1`
- **`ip_src_range`**: Matches if the source IP is within a CIDR range.
  - Example: `192.168.1.0/24`

### SSL-Based Condition

- **`ssl`**: Matches if the request is over SSL/TLS.

### Cookie-Based Conditions

- **`cookie`**: Matches the presence of a specific cookie.
  - Example: `session_id`
- **`cookie_val`**: Matches a specific value of a cookie.
  - Example: `session_id=12345`

### Composite Conditions

- **`method_path_beg`**: Matches if both the HTTP method and path match.
  - Example: `{method: POST, path: /images}`

### Always Match

- **`always`**: Always matches regardless of the request.

---

## Available Actions

- **`allow`**: Allows the request to proceed normally.
- **`deny`**: Rejects the request with a `403 Forbidden` response.
- **`redirect`**: Redirects the request to a specified URL.

---

## Example ACL Configuration

```yaml
rules:
  - name: block_admin
    condition: path_beg
    value: /admin
    action: deny

  - name: allow_get
    condition: method
    value: GET
    action: allow

  - name: block_post_images
    condition: method_path_beg
    value:
      method: POST
      path: /images
    action: deny

  - name: redirect_images
    condition: path_beg
    value: /images
    action: redirect
    options:
      - https://images.example.com

  - name: block_ip
    condition: ip_src
    value: 192.168.1.1
    action: deny

  - name: block_user_agents
    condition: header
    value: EvilBot
    options:
      - User-Agent
    action: deny

  - name: query_param_check
    condition: query_param_val
    value: token
    options:
      - abc123
    action: deny

  - name: allow_all
    condition: always
    action: allow
```


## How It Works
- **Load Configuration:** The ACL rules are loaded from the specified YAML file during server initialization.
- **Match Requests:** Incoming requests are checked against the rules in order. The first matching rule determines the action.
- **Apply Actions:** If a rule matches, its action is executed (e.g., deny, redirect). If no rule matches, the request proceeds normally.

## Extending ACL Functionality
To add a new condition:

Define the condition in HandleRequestWithACL.
Update validateACLConfig to include the new condition.

To add a new action:

Implement the action logic in HandleRequestWithACL.
Update validateACLConfig to include the new action.