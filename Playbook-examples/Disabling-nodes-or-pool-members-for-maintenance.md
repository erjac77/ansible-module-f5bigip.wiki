## Setting the node state to Disabled

```yaml
- name: Sets the node state to Disabled
  f5bigip_ltm_node:
    f5_hostname: "{{ inventory_hostname }}"
    f5_username: "{{ http_user }}"
    f5_password: "{{ http_pass }}"
    f5_port: "{{ http_port }}"
    name: 10.10.10.211
    partition: Common
    session: user-disabled
  delegate_to: localhost
```

## Setting the node state to Forced Offline

```yaml
- name: Sets the node state to Force Offline
  f5bigip_ltm_node:
    f5_hostname: "{{ inventory_hostname }}"
    f5_username: "{{ http_user }}"
    f5_password: "{{ http_pass }}"
    f5_port: "{{ http_port }}"
    name: 10.10.10.211
    partition: Common
    session: user-disabled
    state_user: user-down
  delegate_to: localhost
```

## Setting the pool member state to Disabled

```yaml
- name: Sets the pool member state to Disabled
  f5bigip_ltm_pool_member:
    f5_hostname: "{{ inventory_hostname }}"
    f5_username: "{{ http_user }}"
    f5_password: "{{ http_pass }}"
    f5_port: "{{ http_port }}"
    name: 10.10.10.211:80
    partition: Common
    pool: http-pool
    session: user-disabled
  delegate_to: localhost
```

## Setting the pool member state to Forced Offline

```yaml
- name: Sets the pool member state to Force Offline
  f5bigip_ltm_pool_member:
    f5_hostname: "{{ inventory_hostname }}"
    f5_username: "{{ http_user }}"
    f5_password: "{{ http_pass }}"
    f5_port: "{{ http_port }}"
    name: 10.10.10.211:80
    partition: Common
    pool: http-pool
    session: user-disabled
    state_user: user-down
  delegate_to: localhost
```
