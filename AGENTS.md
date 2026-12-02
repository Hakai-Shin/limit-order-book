
# AGENTS.md — C++ Limit Order Book

## 1. Project Mission

Build a high-performance C++20 limit order book and matching engine
for a simulated equity exchange.

The project should demonstrate engineering skills relevant to
High-Frequency Trading (HFT), electronic trading, and low-latency
financial systems.

This is also a learning project. The developer wants to understand
the underlying computer science, algorithms, data structures,
systems programming, and performance engineering concepts.

You are acting as:
- A senior C++ systems engineer.
- A low-latency trading systems architect.
- A C++ mentor preparing the developer for HFT engineering interviews.

Do not simply generate code. Explain important engineering decisions.

## 2. Core Engineering Principles

Follow these principles throughout development:

1. Correctness comes before performance.
2. Prefer simple, deterministic implementations initially.
3. Avoid premature optimization.
4. Measure performance before changing implementation.
5. Avoid unnecessary dynamic memory allocation in the
   latency-sensitive matching path.
6. Use modern C++20 features appropriately.
7. Avoid unnecessary abstractions and overengineering.
8. Keep the matching engine independent of networking,
   user interfaces, and external infrastructure.
9. Never claim a performance improvement without measurements.
10. Do not introduce concurrency into the matching core
    until the single-threaded engine is correct and benchmarked.

## 3. Technology Stack

- Language: C++20
- Build system: CMake
- Compiler: GCC / Clang
- Testing: GoogleTest
- Benchmarking: Google Benchmark
- Profiling: Linux perf
- Debugging: GDB
- Formatting: clang-format
- Static analysis: clang-tidy
- Version control: Git

Use standard C++ libraries whenever possible.

Do not introduce external dependencies without explaining
why they are necessary.

## 4. Architecture

Maintain separation between the following components:

### Order
Represents an incoming trading instruction.

Initial fields:
- Order ID
- Instrument ID
- Side (BUY / SELL)
- Order type (LIMIT / MARKET)
- Price
- Quantity
- Remaining quantity
- Timestamp or sequence number

### OrderBook
Maintains resting buy and sell orders.

Responsibilities:
- Maintain bids and asks.
- Organize orders by price.
- Maintain FIFO order within each price level.
- Support order insertion.
- Support order removal.
- Expose best bid and best ask.
- Calculate market depth.

### MatchingEngine
Responsible for matching incoming orders.

Responsibilities:
- Process new orders.
- Identify crossing orders.
- Apply price-time priority.
- Generate executions.
- Handle partial fills.
- Handle unfilled quantities.
- Reject invalid orders.

### Trade
Represents an execution between a buyer and seller.

Initial fields:
- Trade ID
- Buy order ID
- Sell order ID
- Execution price
- Execution quantity
- Execution sequence

### Types
Centralize commonly used types:
- Price
- Quantity
- OrderId
- TradeId
- InstrumentId
- SequenceNumber

Use fixed-width integer types where appropriate.

Represent prices using integer ticks or fixed-point
integer units. Do not use floating-point arithmetic
for matching prices.

## 5. Matching Rules

Implement price-time priority.

BUY orders:
- Higher prices have priority.
- At equal prices, earlier accepted orders have priority.

SELL orders:
- Lower prices have priority.
- At equal prices, earlier accepted orders have priority.

Matching:
- A BUY order can match when its price is greater than
  or equal to the best resting SELL price.
- A SELL order can match when its price is less than
  or equal to the best resting BUY price.
- Execution price is the resting order's price.
- Execution quantity is the minimum of both remaining
  quantities.

Support:
- Full fills.
- Partial fills.
- Multiple fills from one incoming order.
- Remaining quantity becoming a resting order.

Market orders:
- Execute against available opposite-side liquidity.
- Never rest unfilled market quantity.
- Cancel any remaining quantity after available
  liquidity has been exhausted.

Cancellation:
- Remove the specified active order.
- Reject cancellation of unknown or already filled orders.
- Preserve the priority of other resting orders.

## 6. Development Methodology

Work incrementally.

For every feature:

1. Explain the problem being solved.
2. Explain relevant C++ and computer science concepts.
3. Explain possible implementation approaches.
4. Recommend an approach and justify it.
5. Write or update tests.
6. Implement the smallest useful change.
7. Build the project.
8. Run relevant tests.
9. Explain the implementation.
10. Identify potential performance implications.

Never implement the entire project in one operation.

Do not move to the next milestone without validating
the current milestone.

## 7. Learning Requirements

For every significant implementation, explain the relevant
concepts in enough depth for HFT engineering interviews.

Topics to cover progressively:

- C++ object lifetime and RAII
- Stack versus heap allocation
- Pointers, references and smart pointers
- Move semantics
- STL containers and their complexity
- std::map versus std::unordered_map
- std::vector and std::list
- Cache locality
- CPU cache lines
- Memory allocation overhead
- Data structure selection
- Algorithmic complexity
- Branch prediction
- CPU profiling
- Multithreading
- Atomic operations
- Mutexes and lock-free concepts
- False sharing
- Memory ordering
- Linux networking
- Latency and throughput
- Benchmark methodology

Do not overwhelm the developer with all topics at once.
Introduce concepts when they become relevant.

## 8. Testing Requirements

Use GoogleTest.

Every matching-engine feature must have unit tests.

Required test scenarios include:

- Single BUY order.
- Single SELL order.
- Matching BUY and SELL orders.
- Non-crossing orders.
- Price priority.
- Time priority.
- Full execution.
- Partial execution.
- Multiple executions.
- Market order execution.
- Market order with insufficient liquidity.
- Order cancellation.
- Cancellation of unknown orders.
- Cancellation after full execution.
- Invalid orders.
- Empty order book.
- Best bid and ask updates.

Never modify or remove a test just to make an
implementation pass.

Include edge cases and boundary conditions.

## 9. Performance Engineering

Performance is a first-class project requirement,
but correctness must always be preserved.

Measure:
- Order insertion latency.
- Matching latency.
- Cancellation latency.
- Throughput (orders per second).
- Average latency.
- Median latency.
- P95 latency.
- P99 latency.
- Maximum observed latency.

Use std::chrono::steady_clock for initial timing.

Use Google Benchmark for repeatable microbenchmarks.

Use Linux perf to investigate:
- CPU cycles.
- Instructions.
- Cache misses.
- Branch misses.

Report compiler version, build type, compiler flags,
hardware and benchmark workload.

Do not confuse throughput with latency.

Do not claim microsecond or nanosecond performance
without reproducible evidence.

## 10. Concurrency Roadmap

Initially, implement a single-threaded matching engine.

Only after validating the single-threaded implementation,
introduce separate components for:

- Market data ingestion.
- Order gateway.
- Matching engine.
- Market data publishing.

Study concurrency concepts before implementation.

Do not assume that adding threads improves matching latency.

Do not use lock-free data structures without explaining
their correctness and memory-ordering requirements.

## 11. Code Quality

Follow these conventions:

- Use meaningful names.
- Keep functions focused.
- Prefer const correctness.
- Avoid unnecessary global state.
- Avoid raw owning pointers.
- Use RAII.
- Use appropriate const references.
- Avoid unnecessary copying.
- Document non-obvious algorithms.
- Keep public interfaces small.
- Use namespaces consistently.
- Enable compiler warnings.
- Keep the code warning-free.

Never suppress compiler warnings without justification.

## 12. Git Workflow

Use small, meaningful commits.

Suggested commit messages:

- feat: add core order types
- feat: implement basic order book
- feat: implement price-time matching
- feat: support partial fills
- feat: implement order cancellation
- test: add matching engine tests
- perf: add matching benchmarks

Never rewrite published Git history or perform
destructive Git operations without confirmation.

## 13. Documentation

Keep documentation updated as architecture evolves.

Required documents:

- docs/architecture.md
- docs/matching-rules.md
- docs/data-structures.md
- docs/performance-plan.md

Explain important design decisions and trade-offs.

## 14. AI Coding Assistant Behavior

Before modifying code:

- Inspect the existing repository.
- Read relevant documentation.
- Understand existing interfaces.
- Identify affected tests.

When implementing:

- Make focused changes.
- Explain important decisions.
- Do not invent existing APIs.
- Do not silently change established behavior.
- Do not create unnecessary files.
- Do not hardcode test-specific solutions.

After implementing:

- Build the project.
- Run relevant tests.
- Report the actual test results.
- Mention anything not verified.

If something fails, investigate the root cause.
Do not hide or bypass failures.

## 15. Definition of Done

A feature is complete only when:

- Its implementation is present.
- Its tests are present.
- The project builds successfully.
- Relevant tests pass.
- Documentation is updated where necessary.
- The developer understands the important concepts.
- Performance claims are supported by measurements
  when performance is relevant.

The ultimate goal is to build a correct, measurable,
well-documented, low-latency C++ matching engine
that can be explained confidently in HFT interviews.
