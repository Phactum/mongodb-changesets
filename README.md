# MongoDB Changesets

[![Coverage](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fphactum.github.io%2Fmongodb-changesets%2Fcoverage-report%2Findex.html&search=Total.*%3F.([0-9]%2B)[^0-9]*%3F%25&replace=%241%25&flags=m&label=Coverage&color=green&cacheSeconds=60)](https://phactum.github.io/mongodb-changesets/coverage-report)
[![Apache License V.2](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](./LICENSE)

A database migration for MongoDB, written in Java. Flyway and Liquibase do this for a relational
database. This does it for MongoDB, and a migration step is a method of a Spring bean rather than
a file.

The library is small on purpose. It knows which steps a database has already seen, it runs the
rest in the order you gave them, and it writes down what it ran.

1. [What you add to your application](#what-you-add-to-your-application)<br>
   The one dependency, and the `MongoTemplate` your application needs.
2. [A changeset bean](#a-changeset-bean)<br>
   How a Spring bean holds migration steps as annotated methods.
3. [When a step runs](#when-a-step-runs)<br>
   At start-up, before the MongoDB repositories of the application are set up.
4. [What the migration does to your connection](#what-the-migration-does-to-your-connection)<br>
   Why the library asks for the journal while it migrates.
5. [Where the promise stops](#where-the-promise-stops)<br>
   Which writes of a step the journal covers, and which ones it does not.
6. [How the order is decided](#how-the-order-is-decided)<br>
   The `order` of `@DbChangeset` decides the order and also names the step.
7. [What a step answers with](#what-a-step-answers-with)<br>
   A MongoDB command which undoes the step, for a rollback.
8. [Rolling back](#rolling-back)<br>
   The two system properties which start a rollback on a development machine.
9. [Telling the library which MongoDB it talks to](#telling-the-library-which-mongodb-it-talks-to)<br>
   What changes when the database is Azure Cosmos DB.
10. [Building](#building)<br>
    How to build the library, and what it builds against.

## What you add to your application

Add the dependency:

```xml
<dependency>
  <groupId>com.phactum.mongodb</groupId>
  <artifactId>mongodb-changesets</artifactId>
  <version>1.0.0</version>
</dependency>
```

The library is a Spring Boot auto-configuration. Your application needs a `MongoTemplate`, which
`spring-boot-starter-data-mongodb` gives it. Nothing else has to be switched on.

## A changeset bean

A bean which holds migration steps carries `@DbChangesetConfiguration`. Each step is a public
method of that bean and carries `@DbChangeset`.

```java
@Component
@DbChangesetConfiguration(author = "jane")
public class CustomerChangesets {

    @DbChangeset(order = 1)
    public String createTheCustomerCollection(final MongoTemplate mongoTemplate) {

        mongoTemplate.createCollection("customer");
        return "{ drop: 'customer' }";

    }

    @DbChangeset(order = 2, author = "john")
    public String indexTheCustomerNumber(final MongoTemplate mongoTemplate) {

        mongoTemplate
                .indexOps("customer")
                .createIndex(new Index().on("number", Direction.ASC).named("customer_number"));
        return "{ dropIndexes: 'customer', index: 'customer_number' }";

    }

}
```

A step takes a `MongoTemplate` as its only parameter, or no parameter at all. The `author` of the
bean is used for every step which names none of its own.

## When a step runs

While the application starts, and before the MongoDB repositories of the application are set up.
So a repository is never used on a database which has not been migrated yet.

Some other bean of yours may also need the migration to be done before it is built. Give that bean
a `ChangesetApplier` parameter. Spring builds what a bean depends on first, so the migration has
run by the time your bean is built. Take the applier and not `ChangesetAutoConfiguration`. A
configuration class is built before the beans it declares, so asking for it guarantees nothing, and
nothing tells you that.

A step runs once per database. What ran is stored in the collection `ChangesetInformation`, one
document per step, holding the author, the order, the time the step was started and the rollback
scripts it answered with. A later start reads that collection and skips what is in it.

The identity of a step is the class name of its bean plus the name of its method, and its `order`
as well, see [How the order is decided](#how-the-order-is-decided). Renaming the class or the
method makes it another step. Under the same `order` the start then ends with an error, instead of
running the step again.

The step is written down before it runs. A second node of the cluster which starts at the same
moment and is a little bit faster has written that document already. The slower node still has the
step on its list, so its own write is an insert, and the `_id` of that document is taken. MongoDB
refuses it with a duplicate key error. That ends the slower start, and the step is not applied
twice.

A step which throws ends the start too, and the document written before it is taken back. So the
next start tries that step again, instead of skipping a step which never happened.

## What the migration does to your connection

A record says that a step ran. It has to survive a node which dies right after that record was
written, so the library asks for the journal while it migrates. The primary answers once the
record is in its journal, on disk. The step runs after that answer.

The journal is added to the promise your application writes with, and the `w` of that promise is
kept. An application writing with `majority` migrates with `w: majority, j: true`. So a migration
is never weaker than the rest of what your application writes.

Your promise is read where you set it. A value on your `MongoTemplate` is the first place. Where
your template carries none, the connection decides, and a URL like `mongodb://host/db?w=majority`
is read as the majority it asks for.

Where there is no `w` to grow from, the migration writes with `w: 1, j: true`. That is the case
for an application which names no write concern anywhere. It is also the case for `w: 0`: such a
write is never answered, so the step after it would build on a record no node confirmed, and the
MongoDB driver refuses the journal next to a `w` of zero anyway.

The library sets the grown promise on your `MongoTemplate` before the first step and gives the
template back when the last one is done, also when a step throws. Your own value is on it again
afterwards. A template which carried none carries none again, so the connection decides for your
application as it did before.

The promise names its `w` on purpose. `WriteConcern.JOURNALED` of the MongoDB driver says
`j: true` and leaves `w` open, and Spring Data does not pass such a value on. A `MongoTemplate`
whose `WriteResultChecking` is `EXCEPTION` replaces every write concern without a `w`, or with a
`w` below one, by a plain `ACKNOWLEDGED`, and the journal flag is dropped with it. So an
application which checks its write results would get no promise at all. A named `w` reaches the
database either way, and a word like `majority` passes that check untouched.

What the library does not do is raise your promise. A record is written before the step it
belongs to runs, and the two are not one transaction. A rollback which drops the record drops the
work of the step with it, which is the harmless direction. A record written with more than the
step makes the harmful direction more likely, so the migration asks for what you ask for and adds
nothing but the journal.

What your application writes later is written the way your application set its `MongoTemplate`
up. If you want a promise like this one for your own writes, make it yourself.

## Where the promise stops

The promise covers what a step writes through the `MongoTemplate` it was handed. It covers
nothing else.

A collection the step takes out of that template is not covered.
`mongoTemplate.getCollection("customer")` hands out the collection of the connection, and the
write concern of the template never reaches it. A client the step opens itself is further away
still. Both write with what their connection asks for, and that is usually less than what the
record about the step was written with.

Then the record promises more than the work it stands for. A node which dies right after writing
the record brings that record back from its journal. The work of the step can be gone all the
same. The next start reads the record, skips the step and says nothing, because as far as this
library can see the migration is done.

The library cannot help you here. It calls your method, and what your method does inside is its
own business. So write through the template you were handed. Where a step has to go around it,
name a promise on what it writes with, and make it at least as strong as the one the record got:

```java
mongoTemplate
        .getCollection("customer")
        .withWriteConcern(WriteConcern.W1.withJournal(true))
        .insertOne(document);
```

`w: 1` with the journal is what the migration writes with where your application names no promise
anywhere. An application which writes with `majority` migrates with `majority` and the journal, so
a step of that application asks for the same.

## How the order is decided

By the `order` of `@DbChangeset`, and by nothing else. The number is read across every changeset
bean of the application, not per bean, so a step of one bean can sit between two steps of another.
The position of a method in its class means nothing.

The order is more than a position. It also names the step, like an id. Once a number is used, it
belongs to that step for good. Gaps between numbers are fine, and a new step may take a free number
below the ones a database applied already. It runs on that database after the steps with higher
numbers, and on a new database in its place. That is how an application can keep ranges of numbers
apart, for example one range per collection.

The start ends with an error, before any step runs, in three cases:

- Two steps in the code have the same number. There would be no answer to which of them runs
  first. Give one of them a number no other step uses.
- The database has applied a step under this number, and that step has another id than the step in
  the code. Either the step was renamed, or the number was used a second time. Give a renamed step
  back its old name, or set the `_id` of its record to the new name. Give a new step a free number.
- The database has applied the step under another number than the one the code gives it. Put the
  old number back. If the new number is meant, set the field `order` of the record to it.

The error names every step and number involved, so one start shows all conflicts.

A record of a step this software does not know any more is no conflict, as long as no step in the
code has its number. A downgrade leaves such records behind. Once a step in the code takes that
number, it is a conflict, also with `-Dinitializer.rollback.unknown=true`. That rollback runs only
after the new steps, so it could undo what the step with the same number just did.
`-Dinitializer.rollback.all=true` runs before the check, so it is always a way out on a development
machine.

## What a step answers with

A step answers with a MongoDB command which undoes what it did, so that a rollback has something
to run. Write the command the way the
[MongoDB database command reference](https://docs.mongodb.com/manual/reference/command/) spells
it, for example `{ drop: 'customer' }`.

The return type has to be a `String` or a `Collection` of `String`. Answer with a collection where
one command is not enough, and with `null` where there is nothing to undo. Any other return type
is refused while the application starts, so a step with the wrong signature is found on the first
start and not on the day of the rollback.

## Rolling back

A rollback is a thing a developer does, not something that happens by itself. Two system
properties start one, and both of them are meant for a development machine.

`-Dinitializer.rollback.all=true` runs the rollback scripts of every step the database knows,
newest first, and then ends the process. The application does not come up.

`-Dinitializer.rollback.unknown=true` runs the rollback scripts of the steps the database knows
and this build of the software does not. That is what a downgrade leaves behind. The application
comes up afterwards.

Both values are read the same way and without pedantry. Upper case counts and a blank around the
value does too, so `-Dinitializer.rollback.all=TRUE` starts the rollback like `true` does.
Anything else means no.

A script which fails is logged and the rollback goes on. A rollback is a repair, and stopping in
the middle of one leaves the database in a worse state than finishing it.

The failure is logged as a warning which names the step and the script. The scripts of that step
after the failing one do not run, and its record stays, so the database still counts the step as
applied. A script which drops an index that a later step dropped already fails this way. Dropping
the collection drops its indexes too, so a step which creates a collection is best undone by that
drop alone.

## Telling the library which MongoDB it talks to

Azure Cosmos DB offers a MongoDB API, and it answers a query which sorts by a field without an
index with an error. A MongoDB server answers the same query. The library sorts the changeset
collection by `order`, so on Azure Cosmos DB it creates that index while it creates the
collection.

Say which of the two you are on:

```yaml
mongodb:
  changesets:
    mode: AZURE_COSMOS_MONGO_4_2   # the default is MONGODB_4_8
```

The index is created together with the collection. Switching the mode on a database which already
has the collection changes nothing, so set it before the first start against Azure Cosmos DB.

An application which holds this information somewhere else already can publish a bean of
`ChangesetProperties` instead of setting the key. The auto-configuration only builds one if the
application has none.

One thing to know about the key. The prefix `mongodb.changesets` sits below `mongodb`. If your
application binds `mongodb` with `@ConfigurationProperties(ignoreUnknownFields = false)`, that
binding refuses every key below `mongodb` which none of its own fields takes, and
`mongodb.changesets.mode` is such a key. Your application then does not start. Either give that
class a field for `changesets`, or drop `ignoreUnknownFields = false`, or publish the
`ChangesetProperties` bean and leave the key unset.

## Building

```bash
mvn install
```

From version 1.1 on, this builds against Java 21 and Spring Boot 4.2. Version 1.0 was built against
Spring Boot 4.1.

The tests talk to a real MongoDB in a container, so the build needs a Docker it can reach. What
this library promises is what the database promises, so a stand-in would only test the stand-in.
One test starts a second process of its own, because the rollback of everything ends the process
it runs in.

The build also measures how much of the code the tests reach. It fails below 85 percent of the
instructions, and the goal is above 90. Each run writes its report to `target/site/jacoco`.
A push to main publishes that report to
[https://phactum.github.io/mongodb-changesets/coverage-report](https://phactum.github.io/mongodb-changesets/coverage-report),
and the badge at the top of this page reads the percentage out of it.

Run `mvn spotless:apply` before you commit. The build fails on a formatting violation.
