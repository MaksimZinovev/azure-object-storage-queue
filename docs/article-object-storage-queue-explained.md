# Article explained: “How to build a distributed queue in a single JSON file on object storage”

Source: turbopuffer blog (Feb 12, 2026)

## The problem they had
They needed an internal job queue that **notifies indexing workers** to do asynchronous work after data is written (not in the critical write path). The old queue was sharded by worker, so a slow worker could block jobs assigned to it even if other workers were idle.

They replaced it with a design that:
- uses a **single queue file** on object storage
- adds a **stateless broker**
- provides **FIFO execution** and **at-least-once** delivery
- improved tail latency (they mention ~10x lower tail latency)

## Core insight
Object storage gives you a few strong primitives:
- read object
- write object
- **compare-and-set (CAS)** write (write only succeeds if the object hasn’t changed since you read it)

With CAS, you can coordinate multiple writers without a classic “lock service”.

## Step 1 — One file: `queue.json`
They start with the simplest possible thing:
- Keep the whole queue inside one JSON file in object storage.
- A “pusher” reads the file, appends a job, and CAS-writes it back.
- A “worker” reads the file, claims the first unclaimed job, and CAS-writes the updated file.

They use a simple “status symbol” mental model:
- `○` = unclaimed
- `◐` = in progress

Why it works:
- CAS makes updates atomic and strongly consistent *for the file*.
- If your CAS fails, you retry: read latest, apply change, CAS again.

Where it breaks:
- object storage writes are slow-ish (they mention writes can be ~200ms)
- some providers have request-per-second limits (they note GCS has a 1 RPS constraint for this design)
So you can’t do tons of writes per second to the same object.

## Step 2 — Group commit (batch writes)
Problem: writing every job as a separate CAS write is too slow.

Solution: **batch** multiple incoming “push” or “claim” requests into memory, then write them together as the next CAS update when the previous write finishes.

This is the same “group commit” pattern databases use to amortize expensive `fsync()` calls.

Effect:
- throughput becomes limited more by bandwidth than by per-write latency
- but… contention increases when many clients try to update the same file

## Step 3 — Brokered group commit
Problem: lots of clients contending to CAS-write the single queue file (only one write can “win” at a time). Even if each client batches, they still fight over the same object.

Solution: introduce a **stateless broker**:
- clients talk to the broker (not object storage)
- broker is the only thing that touches the queue file on storage
- broker runs the group-commit loop on behalf of everyone
- important: broker **does not acknowledge** a client write until the CAS write has landed in object storage (durability before ACK)

This reduces contention to “one writer” (the broker), while still keeping the system mostly stateless and easy to fail over.

## “Ship it” takeaway
They conclude you can build a robust distributed queue with:
- one object (`queue.json`)
- a few stateless processes (broker + workers)
- careful use of CAS + batching

Their framing: object storage is simple and scalable; if you design within its constraints, you can build reliable systems with fewer dependencies.

## How this relates to your mock storage
Even though you aren’t building a queue, the *mental model* transfers:
- store big JSON as immutable blobs
- list by prefix for history
- optionally add a “broker” layer (your Express service) to control writes and enforce naming/retention policies
