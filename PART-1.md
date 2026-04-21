## Part 1: Why Kubernetes?

Before writing any YAML, work through these questions with your group and record your answers in your group document. The goal is to build a mental model before the hands-on work makes it concrete.

**Questions to answer:**

1. Your Flask container is running under Docker Compose. You run `docker rm -f <flask-container>`. What happens? Now imagine k3s is managing it instead. What *should* happen, and why does that difference matter in production?

2. What does "desired state" mean in the context of Kubernetes? Who declares it, and what is responsible for continuously enforcing it?

3. What does Kubernetes add that Docker Compose cannot provide? What does it give up to get those capabilities?

You will revisit questions 2 and 3 in Part 5 once you have seen them in action.