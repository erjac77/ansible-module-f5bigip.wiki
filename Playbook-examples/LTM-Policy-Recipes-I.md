The playbooks shown below are based on the following DevCentral technical article:
[LTM Policy Recipes](https://devcentral.f5.com/articles/ltm-policy-recipes)

They also used the following role to abstract the configuration of an LTM Policy:
[LTM Policy Role](LTM-Policy-Role) 

## Preventing the Nimda worm

```yaml
- name: Preventing the Nimda worm
  hosts: bigips
  connection: local
  roles:
    - erjac77.module-f5bigip
  vars:
    http_user: admin
    http_pass: admin
    http_port: 443
    bigip_partition: Common
    policy:
      name: nimbda-be-gone
      description: Preventing the Nimda worm
      controls:
        - forwarding
      requires:
        - http
      rules:
        - name: rule-1
          actions:
            - name: 0
              forward: True
              reset: True
          conditions:
            - name: 0
              http_uri: True
              contains: True
              values:
                - "root.exe"
                - "admin.dll"
                - "cmd.exe"
          ordinal: 1
      strategy: /Common/first-match
      drafts: Drafts

  tasks:

    - name: Configure the policy
      include_role:
        name: ltm_configure_policy
```

## Preventing spoofing of X-Forwarded-For

```yaml
- name: Preventing spoofing of X-Forwarded-For
  hosts: bigips
  connection: local
  roles:
    - erjac77.module-f5bigip
  vars:
    http_user: admin
    http_pass: admin
    http_port: 443
    bigip_partition: Common
    policy:
      name: xff
      description: Preventing spoofing of X-Forwarded-For
      requires:
        - http
      rules:
        - name: rule-1
          actions:
            - name: 0
              http_header: True
              replace: True
              tm_name: X-foRWardED-for
              value: "tcl:[IP::client_addr]"
          ordinal: 2
      strategy: /Common/first-match
      drafts: Drafts

  tasks:

    - name: Configure the policy
      include_role:
        name: ltm_configure_policy
```

## Mitigating Shellshock

```yaml
- name: Mitigating Shellshock
  hosts: bigips
  connection: local
  roles:
    - erjac77.module-f5bigip
  vars:
    http_user: admin
    http_pass: admin
    http_port: 443
    bigip_partition: Common
    policy:
      name: shellshock
      description: Mitigating Shellshock
      controls:
        - forwarding
      requires:
        - http
      rules:
        - name: rule-1
          actions:
            - name: 0
              log: True
              write: True
              message: "tcl:Shellshock detected from [IP::client_addr], blocked"
            - name: 1
              forward: True
              reset: True
          conditions:
            - name: 0
              http_uri: True
              contains: True
              values:
                - "() {"
          ordinal: 1
      strategy: /Common/first-match
      drafts: Drafts

  tasks:

    - name: Configure the policy
      include_role:
        name: ltm_configure_policy
```

## Selective compression

```yaml
- name: Selective compression
  hosts: bigips
  connection: local
  roles:
    - erjac77.module-f5bigip
  vars:
    http_user: admin
    http_pass: admin
    http_port: 443
    bigip_partition: Common
    policy:
      name: blanket
      description: Selective compression
      controls:
        - compression
      requires:
        - http
      rules:
        - name: rule-1
          actions:
            - name: 0
              compress: True
              response: True
              enable: True
          conditions:
            - name: 0
              http_header: True
              response: True
              tm_name: Content-type
              starts_with: True
              values:
                - "text/"
            - name: 1
              cpu_usage: True
              response: True
              last_1min: True
              less_or_equal: True
              values:
                - "5"
          ordinal: 1
      strategy: /Common/first-match
      drafts: Drafts

  tasks:

    - name: Configure the policy
      include_role:
        name: ltm_configure_policy
```
