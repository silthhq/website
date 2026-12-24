---
title: Concurrency
description: Fibers, parallel maps, timeouts, retries and deferred work.
---
# Concurrency

Crystal runs each request in a lightweight fiber. Silth adds structured helpers:

```crystal
users, posts = Silth::Concurrency.run(-> { User.count }, -> { Post.count })

statuses = Silth::Concurrency.map(urls, workers: 8) { |url| Silth::HTTPClient.get(url).status }

Silth::Concurrency.defer { Analytics.track(event) }          # fire and forget, errors reported

Silth::Concurrency.timeout(2.seconds) { slow_service.call }  # raises Concurrency::Timeout

Silth::Concurrency.retry(times: 3, base_delay: 200.milliseconds) { flaky_api.call }
```

`map` preserves order and raises `Concurrency::Failed` with every error. Database queries inside fibers each check out their own pooled connection (transactions are pinned to the fiber that opened them).

## Several threads

Fibers take turns on one thread, unless `threads` in `config/server.yml` ([Deployment](../tooling/deployment.md#threads)) or `queue:work --threads` allows more: they then run in parallel. Silth's own state (cache, pools, events, sessions, pub/sub) is safe. Protect what your application shares between requests, usually class variables:

```crystal
class Visits
  @@total = Atomic(Int32).new(0)         # a counter
  @@pages = {} of String => Int32        # a collection: always under the mutex
  @@mutex = Mutex.new

  def self.track(path : String) : Nil
    @@total.add(1)
    @@mutex.synchronize { @@pages[path] = (@@pages[path]? || 0) + 1 }
  end
end
```

Local variables, instance variables of a controller, component or job, and records loaded by a request belong to one fiber: nothing to do. The blocks given to `Concurrency.map` and `run` may run at the same time, so they must not write to the same variable.

Run your specs with several threads by calling `Silth::App.run_on_threads(4)` in `spec/spec_helper.cr`.
