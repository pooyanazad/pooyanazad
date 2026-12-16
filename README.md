
# Hi, I'm Pooyan

Senior DevOps Engineer at Aptiv · Gothenburg, Sweden

[LinkedIn](https://www.linkedin.com/in/pooyan-azad/) · [Medium](https://medium.com/@pooyan.azadparvar)

## What I build

- **[ansible-power](https://github.com/pooyanazad/ansible-power)**: A lightweight web UI for Ansible playbooks.
- **[yamlguard](https://github.com/pooyanazad/yamlguard)**: YAML validation with optional security checks.
- **[kube-saver](https://github.com/pooyanazad/kube-saver)**: Kubernetes cost and resource insights.

## Linux Kernel Contributions 🐧

### ZRAM - Memory Management

While exploring ZRAM to optimize memory for running AI models locally, I came across a bug in its debugfs `block_state` interface.

I fixed the issue where small reads incorrectly returned EOF by switching to `seq_file`.

🔗 [zram: fix short reads from block_state](https://github.com/torvalds/linux/commit/372012202260db088b489ed00059c4571a602552)

**Available in:** Linux 7.4 (mainline, RC), 7.3.6 (stable), and all currently supported LTS branches (6.1, 6.6, 6.12, 6.18).

### Raydium - Input Subsystem

Fixed report parameter validation in the Raydium I2C touchscreen driver to prevent integer underflow, division by zero, and out-of-bounds reads.

🔗 [Input: raydium_i2c_ts - validate report parameters](https://github.com/torvalds/linux/commit/47d15cbc6b0d602f237108e415f15e57640fb7c7)

**Available in:** Linux 7.4 (mainline, RC), with backports under stable review for 7.3 (stable) and 6.6, 6.12, 6.18 (LTS).

**6.1.y:** Manually backported and submitted for stable review.

## Open Source Contributions

I also contribute to projects like **[Apptainer](https://github.com/apptainer/apptainer/pulls?q=is%3Apr+is%3Amerged+author%3Apooyanazad)**, **[Podman](https://github.com/podman-container-tools/podman/pulls?q=is%3Apr+is%3Amerged+author%3Apooyanazad)**, **[NGINX Agent](https://github.com/nginx/agent/pulls?q=is%3Apr+is%3Amerged+author%3Apooyanazad)**, and **[psutil](https://github.com/giampaolo/psutil/pulls?q=is%3Apr+is%3Amerged+author%3Apooyanazad)**.

<p><strong>A little more about me</strong></p>

<table>
  <tr>
    <td>I'm a <strong>gamer at heart</strong>, especially when it comes to <strong>Dota 2</strong>.</td>
    <td width="84" align="center" valign="middle"><img src="assets/dota2-clean.svg" alt="Dota 2 logo" width="28" height="28" /></td>
  </tr>
  <tr>
    <td>I love <strong>travelling</strong> and discovering new places.</td>
    <td width="84" align="center" valign="middle"><img src="assets/earth.png" alt="Planet Earth" width="28" height="28" /></td>
  </tr>
  <tr>
    <td>I unwind with a good <strong>movie or series</strong>.</td>
    <td width="84" align="center" valign="middle"><img src="assets/stranger-things-muted.svg" alt="Stranger Things logo" width="64" height="23" /></td>
  </tr>
  <tr>
    <td>I have a soft spot for <strong>arcade games</strong> and “one more try”.</td>
    <td width="84" align="center" valign="middle"><img src="assets/arcade.png" alt="Arcade game machine" width="22" height="32" /></td>
  </tr>
</table>
