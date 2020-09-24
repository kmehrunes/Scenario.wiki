Scenario Wiki

Scenario is a non-opinionated testing framework for the JVM. It was designed to be simple, extensible, and flexible and easy to work with.

**The framework is by no means finished, and still has some way to go, but it's a start**

## Why Scenario and not X?
Scenario was designed while looking at other frameworks, in particular [Karate](https://github.com/intuit/karate) and [JBehave](https://jbehave.org/).

### JBehave
In contrast to JBehave, Scenario doesn't follow any particular paradigm. JBehave is for Behavior-Driven Development (BDD), while Scenario is just a way to organize and group your test steps. You can definitely structure steps, or scenarios, in a BDD style. As we said, it's not an opinionated framework.

### Karate
As for Karate, although it's popular, it's way too much. Similar to the argument mentioned with JBehave, Karate is a BDD framework. Aside from that, it mixes Gherkin with JavaScript, which adds a learning curve to it. If you're already using a JVM language then it's just convenient to use that language for your tests.
