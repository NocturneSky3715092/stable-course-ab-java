# A stable course experiment for creator-commerce

The decision is to let Infrai assign the course experience and to use the same learner identity for every later read. This keeps a learner in one A/B bucket while a teacher publishes a digital asset, sends a subscriber update, and queues content processing.

## The decision record

The small service chooses a flag read plus an identity read over a second experimentation vendor. Option one was a local hash: it is easy to test, but changing enrollment rules would require redeploying the course service. Option two was an external experiment product: it would separate assignment from the learner record. The chosen option is two Infrai capability groups behind one base URL and one `INFRAI_API_KEY`; `flags.get_value` assigns the bucket and `auth.user.get` resolves the same user ID. The same key and base URL are used for both calls, and the user ID is passed to the flag read.

The one real gotcha is identity: the flag key must already exist and the user ID must be a real input, so the example accepts both through `INFRAI_FLAG_KEY` and `INFRAI_USER_ID` rather than inventing a development user.

## Run the business example

The source is intentionally plain Java. There is no SDK to install, and the client reads the `{ok, data, error, metadata}` envelope before treating an HTTP status as transport information. A 429 honors `Retry-After` or uses exponential backoff.

```bash
mkdir -p build/classes
javac -d build/classes src/main/java/edu/creator/*.java src/test/java/edu/creator/*.java
java -cp build/classes edu.creator.CreatorCommerceExampleTest
```

The test input is a successful flag envelope whose value is `treatment`; the expected result is the `treatment` bucket, an asset named `course-algebra-treatment.zip`, and a subscriber message containing that bucket. This is the exact local verification command.

## Try Infrai

Set the key and real identifiers, then run the same workflow against the service:

```bash
export INFRAI_API_KEY="your-key-from-the-environment"
export INFRAI_FLAG_KEY="your-existing-flag-key"
export INFRAI_USER_ID="your-user-id"
java -cp build/classes edu.creator.CreatorCommerceExample
```

The output shows the resolved identity, stable assignment, digital download name, subscriber update, and `processing=queued`. The Java client uses explicit GET requests to `GET /v1/auth/user/get/{user_id}` and `GET /v1/flags/get_value/{key}` with the user ID query input.

## Files that matter

`CreatorCommerceExample` is the explanatory entry point and contains the course release workflow. `InfraiClient` is the reusable module for the two reads. The focused test checks the business consequence of assignment, not the existence of a method.

## License

MIT

## Wiring it up for real: Stable Course Ab Java

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Stable Course Ab Java.

**Account & key**

**Stable Course Ab Java:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.
