The playbooks shown below are based on the following DevCentral technical article:
[LTM Policy Recipes II](https://devcentral.f5.com/articles/ltm-policy-recipes-ii)

They also used the following role to abstract the configuration of an LTM Policy:
[LTM Policy Role](LTM-Policy-Role) 

## Forcing SSL connections

```yaml
- name: Forcing SSL connections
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
      name: force-ssl
      description: Forcing SSL connections
      controls:
        - forwarding
      requires:
        - http
      rules:
        - name: rule-1
          actions:
            - name: 0
              http_reply: True
              redirect: True
              location: "tcl:https://[HTTP::host][HTTP::uri]"
          ordinal: 1
      strategy: /Common/first-match
      drafts: Drafts

  tasks:

    - name: Configure the policy
      include_role:
        name: configure_ltm_policy
```

## Rewrite URI without issuing a redirect

```yaml
- name: Rewrite URI without issuing a redirect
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
      name: rewrite-uri
      description: Rewrite URI without issuing a redirect
      requires:
        - http
      rules:
        - name: rule-1
          conditions:
            - name: 0
              http_uri: True
              path: True
              starts_with: True
              values:
                - /private
          actions:
            - name: 0
              http_uri: True
              replace: True
              path: True
              value: /public/
          ordinal: 1
      strategy: /Common/first-match
      drafts: Drafts

  tasks:

    - name: Configure the policy
      include_role:
        name: configure_ltm_policy
```

## Prevent other sites from using images

```yaml
- name: Prevent other sites from using images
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
      description: Prevent other sites from using images
      requires:
        - http
      rules:
        - name: rule-1
          conditions:
            - name: 0
              http_referer: True
              contains: False
              values:
                - mydomain.com
            - name: 1
              http_uri: True
              extension: True
              values:
                - jpg
                - gif
                - png
          actions:
            - name: 0
              http_uri: True
              replace: True
              path: True
              value: /images/unavailable.jpg
          ordinal: 1
      strategy: /Common/first-match
      drafts: Drafts

  tasks:

    - name: Configure the policy
      include_role:
        name: configure_ltm_policy
```
