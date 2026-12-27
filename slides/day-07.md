---
marp: true
theme: default
paginate: true
footer: 'FOMA • Docker From Zero to Hero • William Foma'
---

# Day 07 — Persistent Storage

**FOMA | Docker From Zero to Hero**  
Instructor: William Foma  
Live classroom • Ubuntu 22.04 lab • #foma.life

**By the end:** Explain persistent storage; identify when the capability is useful; execute the core workflow safely; verify results from Docker output; diagnose a common failure.

<!-- Instructor cue: Set context, state outcomes and connect to the previous lesson. -->

---

**Real-world context**

Writable container layer, named volumes, bind mounts, tmpfs, ownership and backup concepts

**Opening question:** Where would this capability reduce deployment risk, manual work or operational uncertainty in a real team?

<!-- Instructor cue: Use a practical workplace story; invite two student examples. -->

---

**Concepts to teach**

Writable container layer, named volumes, bind mounts, tmpfs, ownership and backup concepts

**Remember:** understand the object, its lifecycle, its dependencies and how to verify it before running commands.

<!-- Instructor cue: Explain each term and check understanding before moving on. -->

---

**Workflow**

1. Declare or identify the desired configuration.
2. Ask Docker to perform the operation.
3. Observe the resulting state.
4. Verify the application behavior.
5. Record evidence and clean up only lab resources.

**Whiteboard prompt:** Draw the request path and identify the host, daemon, image/container, network and storage components relevant today.

<!-- Instructor cue: Draw the workflow on a board; ask students to predict each transition. -->

---

**Instructor live demo**

```bash
docker volume create site-data
docker run -d --name site -p 8081:80 -v site-data:/usr/share/nginx/html nginx:alpine
docker volume inspect site-data
docker run --rm -v site-data:/data alpine ls -la /data
```

Pause after each command. Ask students to predict the result, run it, then interpret the output.

<!-- Instructor cue: Run slowly in the terminal. Narrate flags and pause for predictions. -->

---

**What students must observe**

- What changed: image, container, network, volume or service?
- What is the current state and how is it proven?
- Which values are identifiers versus human-readable labels?
- What evidence would you capture in a real incident or change review?

<!-- Instructor cue: Ask learners to interpret actual output rather than memorize syntax. -->

---

**Lab: Persistent Storage**

Write data to a named volume, recreate the container, and verify the data persists. Compare a bind mount.

**Evidence to submit:** commands used, sanitized output, one screenshot or diagram, and a short explanation of what proves success.

<!-- Instructor cue: Let students drive their own terminals; circulate and coach without taking over. -->

---

**Challenge**

Repeat the lab with one changed requirement: a different name/tag/port/configuration or a failure condition. Do not copy the instructor's exact sequence. Explain the difference in behavior.

<!-- Instructor cue: Give students 10–15 minutes to solve independently and explain their reasoning. -->

---

**Common failure patterns**

Permission mismatch, wrong mount target, accidental anonymous volume, or assuming container removal deletes named volumes.

**Method:** state → logs → inspect → dependencies → ports/network/storage → smallest safe correction → retest. Never delete persistent data as a first diagnostic step.

<!-- Instructor cue: Do not reveal the fix immediately; ask for evidence and a hypothesis first. -->

---

**Production checklist**

- Pin and document versions where reproducibility matters.
- Keep credentials and private data out of images, source control and logs.
- Apply least privilege and expose only required interfaces.
- Define health, logging, backup and rollback expectations.
- Verify application behavior, not only container status.

<!-- Instructor cue: Tie each recommendation to a concrete failure mode or risk. -->

---

**Discuss as a group**

1. Define the key object or mechanism taught today.
2. What problem does it solve?
3. Which command inspects its state?
4. Which command changes its state?
5. What is one dangerous misconception?
6. What evidence confirms success?
7. Name two likely failure causes.
8. How would you secure it?
9. What should be documented?
10. What would you do before cleanup?

<!-- Instructor cue: Use as oral discussion or short written exit ticket; answers belong in instructor guide. -->

---

**Homework**

1. Reproduce the lab independently.
2. Document the workflow with a diagram and annotated commands.
3. Create one intentional failure and write a root-cause analysis.
4. Answer the ten knowledge-check questions in your own words.

**Next session:** continue the 30-day progression.  
**FOMA | https://www.foma.life | #foma.life

<!-- Instructor cue: Assign evidence, set a submission standard and preview the next lesson. -->
