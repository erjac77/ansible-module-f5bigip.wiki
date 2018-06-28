```
roles/
    ltm_configure_policy/
        tasks/
            main.yml
            rules.yml
```

_main.yml_

```yaml
- name: Create the policy
  f5bigip_ltm_policy:
    f5_hostname: "{{ inventory_hostname }}"
    f5_username: "{{ http_user }}"
    f5_password: "{{ http_pass }}"
    f5_port: "{{ http_port }}"
    name: "{{ policy.name }}"
    partition: "{{ bigip_partition }}"
    sub_path: "{{ policy.drafts | default('Drafts') }}"
    description: "{{ policy.description | default(omit) }}"
    strategy: "{{ policy.strategy | default(omit) }}"
    state: present
  delegate_to: localhost

- name: Add rules to the policy
  include_tasks: rule.yml
  with_items: "{{ policy.rules }}"
  loop_control:
    loop_var: rule

- name: Publish the policy
  f5bigip_ltm_policy:
    f5_hostname: "{{ inventory_hostname }}"
    f5_username: "{{ http_user }}"
    f5_password: "{{ http_pass }}"
    f5_port: "{{ http_port }}"
    name: "{{ policy.name }}"
    partition: "{{ bigip_partition }}"
    sub_path: "{{ policy.drafts | default('Drafts') }}"
    publish: yes
    state: present
  delegate_to: localhost
```

_rules.yml_
```yaml
- name: Add rule
  f5bigip_ltm_policy_rule:
    f5_hostname: "{{ inventory_hostname }}"
    f5_username: "{{ http_user }}"
    f5_password: "{{ http_pass }}"
    f5_port: "{{ http_port }}"
    name: "{{ item.name }}"
    ordinal: "{{ item.ordinal | default(omit) }}"
    policy: "/{{ bigip_partition }}/{{ policy.drafts | default('Drafts') }}/{{ policy.name }}"
    state: present
  delegate_to: localhost
  with_items: "{{ policy.rules }}"

- name: Add action to the rule
  f5bigip_ltm_policy_rule_action:
    f5_hostname: "{{ inventory_hostname }}"
    f5_username: "{{ http_user }}"
    f5_password: "{{ http_pass }}"
    f5_port: "{{ http_port }}"
    name: "{{ action.name }}"
    policy: "/{{ bigip_partition }}/{{ policy.drafts | default('Drafts') }}/{{ policy.name }}"
    rule: "{{ rule.name }}"
    compress: "{{ action.compress | default(omit) }}"
    enable: "{{ action.enable | default(omit) }}"
    forward: "{{ action.forward | default(omit) }}"
    http_header: "{{ action.http_header | default(omit) }}"
    log: "{{ action.log | default(omit) }}"
    message: "{{ action.message | default(omit) }}"
    tm_name: "{{ action.tm_name | default(omit) }}"
    pool: "{{ action.pool | default(omit) }}"
    replace: "{{ action.replace | default(omit) }}"
    reset: "{{ action.reset | default(omit) }}"
    response: "{{ action.response | default(omit) }}"
    value: "{{ action.value | default(omit) }}"
    write: "{{ action.write | default(omit) }}"
    state: present
  delegate_to: localhost
  with_items: "{{ rule.actions }}"
  when: rule.actions is defined
  loop_control:
    loop_var: action

- name: Add condition to the rule
  f5bigip_ltm_policy_rule_condition:
    f5_hostname: "{{ inventory_hostname }}"
    f5_username: "{{ http_user }}"
    f5_password: "{{ http_pass }}"
    f5_port: "{{ http_port }}"
    name: "{{ condition.name }}"
    policy: "/{{ bigip_partition }}/{{ policy.drafts | default('Drafts') }}/{{ policy.name }}"
    rule: "{{ rule.name }}"
    contains: "{{ condition.contains | default(omit) }}"
    cpu_usage: "{{ condition.cpu_usage | default(omit) }}"
    http_header: "{{ condition.http_header | default(omit) }}"
    http_uri: "{{ condition.http_uri | default(omit) }}"
    last_1min: "{{ condition.last_1min | default(omit) }}"
    less_or_equal: "{{ condition.less_or_equal | default(omit) }}"
    tm_name: "{{ condition.tm_name | default(omit) }}"
    response: "{{ condition.response | default(omit) }}"
    starts_with: "{{ condition.starts_with | default(omit) }}"
    values: "{{ condition['values'] | default(omit) }}"
    state: present
  delegate_to: localhost
  with_items: "{{ rule.conditions }}"
  when: rule.conditions is defined
  loop_control:
    loop_var: condition
```
