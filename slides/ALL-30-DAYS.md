# FOMA Docker From Zero to Hero — 30 Live-Class Slide Decks

**Instructor:** William Foma · **Foundation of Mastering Automation (FOMA)** · https://www.foma.life · #foma.life

Student-facing slides with instructor prompts in italic lines. Each day is a standalone 12-slide lesson. Recommended 16:9 layout.

# DAY 01 — Introduction to Docker

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Deployment inconsistency; containers vs VMs; images vs containers; repeatable packaging.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker version
docker info
docker run hello-world
docker run -d --name foma-web -p 8080:80 nginx:alpine
curl -I http://localhost:8080
docker logs foma-web
docker stop foma-web && docker rm foma-web
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Introduction to Docker**

Run Nginx, verify it with curl/browser, inspect logs, then remove only the lab container.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Docker absent; daemon stopped; permission denied; port already allocated.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 02 — Docker Architecture and Installation

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

CLI/API, dockerd, containerd, runc, OCI, registries, Linux prerequisites and Engine installation.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
uname -a
lsb_release -a
sudo systemctl status docker
sudo docker version
sudo docker info
sudo docker run --rm hello-world
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Architecture and Installation**

Install Engine using Docker's official Ubuntu repository instructions; verify client/server and run hello-world.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Wrong repository/architecture; inactive service; socket permission issue.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 03 — Images, Layers and Registries

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Manifests, layers, tags, digests, cache, Docker Hub and reproducibility.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker search nginx
docker pull nginx:alpine
docker image ls
docker image inspect nginx:alpine
docker image history nginx:alpine
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Images, Layers and Registries**

Pull two tags, compare metadata/history, explain tag versus digest.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Tag missing; rate limit; platform mismatch; image/container confusion.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 04 — Container Lifecycle and Management

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Create, start, stop, restart, pause, kill, remove, foreground/detached modes and exit codes.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker run --name demo alpine:3.20 echo FOMA-Docker
docker ps -a
docker start demo
docker stop demo
docker rm demo
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Container Lifecycle and Management**

Run foreground and detached containers; map commands to observed states.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Name conflict; exited container; wrong command; removing needed data.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 05 — Exec, Logs, Stats and Inspect

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Processes, interactive shell, stdout/stderr, logs, resource usage, metadata and exit status.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker run -d --name web-debug nginx:alpine
docker logs web-debug
docker exec -it web-debug sh
docker stats --no-stream web-debug
docker inspect web-debug
docker top web-debug
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Exec, Logs, Stats and Inspect**

Enter a running container, inspect processes/network, send HTTP traffic and find access logs.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Exec requires running state; minimal images may lack bash/curl.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 06 — Docker Networking Fundamentals

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Bridge, user-defined bridge DNS, port publishing, host/none drivers and isolation.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker network ls
docker network create foma-net
docker run -d --name web --network foma-net nginx:alpine
docker run --rm --network foma-net busybox:1.36 nslookup web
docker port web
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Networking Fundamentals**

Connect two containers on a user-defined bridge and test service-name DNS without publishing internal port.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Default bridge DNS differs; container port versus host port confusion.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 07 — Persistent Storage

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Writable layer, named volumes, bind mounts, tmpfs, ownership and backup basics.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker volume create site-data
docker run -d --name site -p 8081:80 -v site-data:/usr/share/nginx/html nginx:alpine
docker volume inspect site-data
docker run --rm -v site-data:/data alpine ls -la /data
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Persistent Storage**

Write to named volume, recreate container and verify persistence; compare bind mounts.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Permission mismatch; wrong mount target; accidental anonymous volume.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 08 — Building Images with Dockerfile

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

FROM, WORKDIR, COPY, RUN, ENV, EXPOSE, USER, CMD, ENTRYPOINT and build context.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
mkdir -p ~/foma-docker/day08 && cd ~/foma-docker/day08
printf '<h1>FOMA Docker</h1>\n' > index.html
# Dockerfile: FROM nginx:alpine; COPY index.html /usr/share/nginx/html/index.html
docker build -t foma-site:1.0 .
docker run -d --name foma-site -p 8082:80 foma-site:1.0
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Building Images with Dockerfile**

Build a custom Nginx image, run it and verify returned HTML.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Wrong build context; missing file; incorrect COPY destination; stale image.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 09 — Dockerfile Best Practices and Optimization

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Trusted bases, layer ordering, .dockerignore, cache, pinned versions and non-root execution.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
printf 'node_modules\n.git\n.env\n' > .dockerignore
docker build --no-cache -t foma-site:dev .
docker image history foma-site:dev
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Dockerfile Best Practices and Optimization**

Improve a Dockerfile by excluding unnecessary context, pinning base versions and using non-root execution where supported.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Secrets in context; unreadable RUN chains; assuming Alpine always wins.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 10 — Environment Variables, Configuration and Secrets

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Configuration separation, -e, --env-file, defaults, secret exposure and BuildKit secret mounts.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker run --rm -e APP_ENV=training alpine:3.20 printenv APP_ENV
printf 'APP_ENV=training\n' > app.env
docker run --rm --env-file app.env alpine:3.20 printenv APP_ENV
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Environment Variables, Configuration and Secrets**

Pass non-sensitive config via env file; inspect what metadata exposes and explain secret-safe alternatives.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Credentials committed, printed in logs, baked into ENV/ARG or exposed by inspect.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 11 — Docker Compose Fundamentals

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Compose YAML, services, build/image, ports, volumes, networks, config and lifecycle.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker compose version
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Compose Fundamentals**

Create a Compose web service, start it, inspect logs and stop without deleting persistent data.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** YAML indentation; wrong directory; port collision; down versus down --volumes.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 12 — Multi-Container Applications with Compose

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Frontend/API/database topology, service discovery, startup ordering, private networks and persistence.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker compose up -d
docker compose ps
docker compose exec app sh
docker compose logs db
docker compose config
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Multi-Container Applications with Compose**

Run app and database on private network; connect by service name and verify persistence.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** depends_on alone is not readiness; DB initialization delays; wrong hostname.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 13 — Container Resource Limits and Runtime Controls

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

CPU quotas, memory limits, reservations, PID limits, ulimits and read-only filesystems.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker run -d --name limited --memory=128m --cpus=0.5 nginx:alpine
docker stats --no-stream limited
docker inspect limited
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Container Resource Limits and Runtime Controls**

Run constrained container and inspect configured limits; discuss memory pressure.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** OOM termination; host support differences; invalid limit syntax.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 14 — Healthchecks and Container Resilience

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

HEALTHCHECK, health states, restart policies, retries, start periods and graceful shutdown.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker run -d --name health-demo --health-cmd='wget -q -O- http://127.0.0.1/ >/dev/null || exit 1' --health-interval=10s nginx:alpine
docker inspect --format='{{.State.Health.Status}}' health-demo
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Healthchecks and Container Resilience**

Add a healthcheck and inspect it; demonstrate unhealthy status alone does not restart a container.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Probe binary absent; wrong endpoint; slow startup; health versus restart policy.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 15 — Docker Security Fundamentals

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Least privilege, non-root, capabilities, namespaces, cgroups, seccomp, read-only rootfs and socket risk.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker run --rm --user 10001:10001 alpine:3.20 id
docker run --rm --read-only alpine:3.20 sh -c 'touch /test'
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Security Fundamentals**

Compare default and restricted execution; identify unsafe Dockerfile/runtime settings.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Hardening permission failures; --privileged shortcut; exposed Docker socket.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 16 — Image Scanning and Software Supply Chain

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

CVEs, base-image hygiene, SBOM, provenance, signing, scan triage and remediation.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker image ls
trivy image nginx:alpine
trivy image --severity HIGH,CRITICAL --ignore-unfixed nginx:alpine
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Image Scanning and Software Supply Chain**

Scan a lab image, record findings, prioritize and rebuild using patched base.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Scanner absent/stale DB; false positives; zero findings is not proof of safety.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 17 — Docker Registry: Push, Pull and Private Images

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Namespaces, authentication, tags, digests, login, push/pull and credential hygiene.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker login
docker tag foma-site:1.0 YOUR_DOCKERHUB_USER/foma-site:1.0
docker push YOUR_DOCKERHUB_USER/foma-site:1.0
docker pull YOUR_DOCKERHUB_USER/foma-site:1.0
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Registry: Push, Pull and Private Images**

Publish a non-sensitive lab image and pull it into a clean environment.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Wrong namespace; missing rights; token expiry; shell history credential leak.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 18 — Docker Logging and Monitoring

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Logging drivers, stdout/stderr, log rotation, docker logs, stats, events and metrics pipelines.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker logs --tail=50 web
docker stats --no-stream
docker events --since 10m
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Logging and Monitoring**

Generate traffic, inspect logs/metrics and propose retention/centralization.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Logs trapped in container files; unbounded log growth; missing context.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 19 — Docker Troubleshooting and Debugging

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Evidence-first diagnosis: state, logs, inspect, events, ports, DNS, mounts, resources and exit codes.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker ps -a
docker logs CONTAINER
docker inspect CONTAINER
docker port CONTAINER
docker events --since 15m
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Troubleshooting and Debugging**

Diagnose a deliberately broken container using evidence before changing configuration.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Pruning/deleting volumes before root cause is known.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 20 — Docker on Linux, Windows and macOS

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Linux Engine, Docker Desktop, WSL 2, virtualization, file sharing, networking and platform differences.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker context ls
docker info
docker version
uname -a
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker on Linux, Windows and macOS**

Compare contexts/runtimes; identify where daemon runs and bind mounts resolve.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Remote context selected; WSL integration disabled; file sharing/architecture mismatch.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 21 — Docker Compose Production Patterns

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Profiles, healthchecks, restart policies, secrets/configs, networks, limits and deployment boundaries.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker compose config
docker compose --profile tools up -d
docker compose ps
docker compose logs --tail=100
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Compose Production Patterns**

Refactor development stack into safer production-oriented configuration.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Compose alone is not HA, a secret manager or zero-downtime deployment.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 22 — Multi-Stage Builds and BuildKit

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Builder/runtime stages, dependency caching, BuildKit syntax, secret/cache mounts and minimal runtime.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
DOCKER_BUILDKIT=1 docker build -t foma-app:multi .
docker buildx version
docker buildx ls
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Multi-Stage Builds and BuildKit**

Build in builder stage and copy only runtime artifacts into final stage.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Build tools copied into runtime; missing libraries; secrets in build args.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 23 — Docker Build and Deployment Automation with GitHub Actions

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Workflow triggers, checkout, tests, build, tags, registry auth, secrets, cache and provenance.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
git status
git add . && git commit -m 'Add Docker build workflow'
git push
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Build and Deployment Automation with GitHub Actions**

Build workflow that tests/builds on pull requests and publishes only from trusted branch/tag.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Fork PR secrets restricted; token leakage; overbroad workflow permissions.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 24 — Docker with Jenkins CI/CD

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Agents, pipeline stages, credentials binding, Docker build/test/push and deployment handoff.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker version
# Inspect Jenkins pipeline stages and credential bindings in Jenkins UI
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker with Jenkins CI/CD**

Create Jenkins pipeline with checkout, test, build and publish stages using managed credentials.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Agent lacks Docker access; socket permissions excessive; credentials in logs.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 25 — Docker and Kubernetes: How They Fit Together

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Images versus orchestration, Pods, CRI, containerd, Deployments, Services and image pulls.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
kubectl version --client
kubectl get nodes
kubectl get pods -A
kubectl describe pod POD_NAME
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker and Kubernetes: How They Fit Together**

Deploy a built image to local Kubernetes and explain Kubernetes uses CRI runtimes such as containerd.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** ImagePullBackOff; wrong tag; service mismatch; Docker CLI/runtime confusion.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 26 — Docker Swarm and Native Orchestration Concepts

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Manager/worker nodes, services, tasks, replicas, overlay networking, secrets and rolling updates.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker swarm init
docker node ls
docker service create --name web --replicas 2 -p 8085:80 nginx:alpine
docker service ls
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Swarm and Native Orchestration Concepts**

Create local Swarm service, scale replicas and inspect tasks; discuss multi-node HA.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Advertised address errors; single-node lab mistaken for production HA.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 27 — Production Deployment, Reverse Proxy and TLS

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Reverse proxy, DNS, certificates, TLS termination, headers, exposure and deployment checks.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker compose ps
curl -I http://localhost
openssl s_client -connect example.com:443 -servername example.com
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Production Deployment, Reverse Proxy and TLS**

Design reverse-proxy deployment and identify public/private ports, renewal and security headers.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Certificate mismatch; wrong upstream; exposed backend; no renewal automation.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 28 — Docker Backup, Restore and Disaster Recovery

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Stateful/stateless services, volume backup, database-native backup, RPO/RTO, restore testing and runbooks.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker volume ls
docker run --rm -v site-data:/data -v "$PWD":/backup alpine tar czf /backup/site-data.tgz -C /data .
tar -tzf site-data.tgz
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Docker Backup, Restore and Disaster Recovery**

Back up and restore disposable named volume; explain why live DB needs native or quiesced backup.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Inconsistent live DB copy; wrong volume; restore never tested; production overwrite.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 29 — Capstone: Containerize a Production-Ready Application

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Frontend/API/database, Dockerfiles, Compose, security, observability, CI/CD, docs and demo.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker compose config
docker compose build
docker compose up -d
docker compose ps
docker compose logs --tail=100
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Capstone: Containerize a Production-Ready Application**

Demonstrate three-tier app with persistence, private networking, healthchecks and recovery documentation.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Green container status is not proof of app correctness; verify readiness and data.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life


---

# DAY 30 — Final Assessment, Troubleshooting Exam and Next Steps

**FOMA | Docker From Zero to Hero**  
Live instructor-led class · Ubuntu 22.04 lab

**Outcomes:** Explain the concepts; execute the workflow safely; verify results; troubleshoot a common failure.

*Instructor cue: Welcome learners, connect to the previous lesson and state today's outcomes.*

---

## 2. Why this matters

Practical exam, incident response, image lifecycle, production readiness, portfolio evidence and roadmap.

**Opening question:** Where would this capability reduce manual effort, deployment risk or operational uncertainty in a real team?

*Instructor cue: Ask for two workplace examples before explaining the terms.*

---

## 3. Key concepts

- Define the main objects and terminology in today's topic.
- Identify what Docker manages and what remains the responsibility of the host or application.
- Distinguish configuration from runtime state.
- Understand the lifecycle: declare → create/change → observe → verify → document.

*Instructor cue: Ask learners to explain each term in their own words.*

---

## 4. Architecture and workflow

1. Identify desired configuration and dependencies.
2. Send the request through Docker CLI/API.
3. Observe daemon/runtime action and resulting state.
4. Verify application behavior, not just command success.
5. Record evidence and clean up only resources created for this lab.

**Whiteboard:** Draw the host, Docker Engine/runtime, relevant objects, network/data flow and trust boundaries.

*Instructor cue: Draw the actual architecture and ask learners to predict each transition.*

---

## 5. Instructor live demonstration

~~~bash
docker version
docker ps -a
docker image ls
docker network ls
docker volume ls
~~~

*Instructor cue: Run one command at a time. Explain flags and placeholders. Ask students to predict output.*

---

## 6. Read and verify the result

- What changed: image, container, network, volume, service or pipeline?
- What is the current state, and which output proves it?
- Which fields are identifiers, configuration or runtime observations?
- What application-level check is still needed?

*Instructor cue: Require inspect/logs/health/metrics or an application request; “it ran” is not proof.*

---

## 7. Guided practical lab

**Lab: Final Assessment, Troubleshooting Exam and Next Steps**

Complete timed troubleshooting challenge and present capstone architecture, security decisions and runbook.

**Evidence:** objective, commands, sanitized output, one screenshot or diagram, and explanation of what proves success.

*Instructor cue: Let students operate their own terminals. Coach with questions rather than taking over.*

---

## 8. Independent challenge

Repeat the lab with one changed requirement: alter a name, tag, port, configuration, resource limit or failure condition. Predict the outcome before execution.

**Submit:** what changed, what you expected, what happened and how you verified it.

*Instructor cue: Give 10–15 minutes. Look for reasoning and safe sequencing, not speed.*

---

## 9. Troubleshooting clinic

**Common failure patterns:** Assess safe diagnosis and reasoning, not memorized commands.

Use an evidence-first sequence: (1) check object state; (2) read logs and exit status; (3) inspect configuration/dependencies; (4) check ports, DNS, mounts and resources; (5) make the smallest safe correction and retest.

*Instructor cue: Ask for a hypothesis and supporting evidence before suggesting a fix.*

---

## 10. Production practices

- Pin and document versions where reproducibility matters.
- Keep credentials, tokens and private keys out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container state.

*Instructor cue: Tie each recommendation to a concrete failure mode or security risk.*

---

## 11. Knowledge check

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure or harden it?
9. What should be documented for another engineer?
10. What must you check before cleanup?

*Instructor cue: Oral discussion or written exit ticket. Accept correct explanations, not memorized wording.*

---

## 12. Homework and close

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a short root-cause analysis.
4. Answer all ten knowledge-check questions in your own words.

**Next:** Continue the 30-day learning path.  
**FOMA | William Foma | https://www.foma.life | #foma.life
