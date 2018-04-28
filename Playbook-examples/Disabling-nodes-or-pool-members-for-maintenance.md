## Setting the node state to Disabled

```yaml
- name: Sets the node state to Disabled
  f5bigip_ltm_node:
    f5_hostname: "{{ bigip_host }}"
    f5_username: "{{ bigip_username }}"
    f5_password: "{{ bigip_password }}"
    f5_port: "{{ bigip_port }}"
    name: 10.10.10.211
    partition: Common
    session: user-disabled
  delegate_to: localhost
```

## Setting the node state to Forced Offline

```yaml
- name: Sets the node state to Force Offline
  f5bigip_ltm_node:
    f5_hostname: "{{ bigip_host }}"
    f5_username: "{{ bigip_username }}"
    f5_password: "{{ bigip_password }}"
    f5_port: "{{ bigip_port }}"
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
    f5_hostname: "{{ bigip_host }}"
    f5_username: "{{ bigip_username }}"
    f5_password: "{{ bigip_password }}"
    f5_port: "{{ bigip_port }}"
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
    f5_hostname: "{{ bigip_host }}"
    f5_username: "{{ bigip_username }}"
    f5_password: "{{ bigip_password }}"
    f5_port: "{{ bigip_port }}"
    name: 10.10.10.211:80
    partition: Common
    pool: http-pool
    session: user-disabled
    state_user: user-down
  delegate_to: localhost
```
