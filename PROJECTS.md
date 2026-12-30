# Selected software projects

I build software across developer tooling, Python automation, Flutter and Dart applications, and experimental machine learning. These are selected public projects with source, documented limitations, and genuine demo images where available.

## Independent neural and AI research

### [Neurocore](https://github.com/shah77pc/neurocore)

Neurocore is my exploration of local learning rules in a Python spiking neural circuit, using NumPy and Numba. The archived MNIST visualization shows 400 learned receptive fields; it is not a benchmark or accuracy claim. Eight unit tests passed in a reproducible environment. A 792-trial synthetic STDP sweep checked numerical consistency against the analytic update rule; it is not evidence of biological validity.

![Neurocore learned receptive fields](https://raw.githubusercontent.com/shah77pc/neurocore/0e1e8a92a19425bf6c6efb01228193373331d40b/learned_fields.png)

![Neurocore measured synthetic STDP consistency](https://raw.githubusercontent.com/shah77pc/neurocore/86f45fa37094237b864713333b2f27ac6349cdef/docs/stdp-robustness.png)

### [BrainGPT](https://github.com/shah77pc/braingpt)

I wanted to explore character-sequence learning through local reward-modulated plasticity. BrainGPT is a NumPy prototype of discrete spiking populations, recurrent memory, a reward critic and optional replay. Three synthetic tests passed; the toy demo does not establish competitive performance or generalization.

### [Voltage Brain](https://github.com/shah77pc/voltage-brain)

This educational simulator explores leaky integrate-and-fire membrane voltage, threshold spikes, refractory dynamics and synthetic word associations. It includes actual computed traces with seven simulated spike events; the association model is illustrative, not biological language validation.

[Computed voltage and spike trace](https://github.com/shah77pc/voltage-brain/blob/5ea65670ad6e999a14c9fa01175567794f92fac8/docs/voltage-trace.svg)

### [Grimoire LM](https://github.com/shah77pc/grimoire-lm)

I experimented with byte-level next-token language models in Python and PyTorch, comparing dense and shared causal-attention and state-space approaches with seeded corpus preparation, training, validation and sampling.

### [External-Memory Micro-Core](https://github.com/shah77pc/external-memory-micro-core)

I explored external fact retrieval with a Python/PyTorch research prototype and compared real memory with shuffled-memory baselines. This is experimental research, not a production model.

## Product engineering and design systems

### [Wall Street Rides](https://github.com/shah77pc/wall-street-rides)

Wall Street Rides explores how one mobility and delivery platform can serve different roles. My prototype uses Flutter, Dart, FastAPI, Python and SQLite, with separate rider, driver, courier, merchant and operations interfaces. Its demo accounts are synthetic and payments are simulated. The backend passed 52 tests in the release review.

## Developer tools and automation

### [Ultimate IDE](https://github.com/shah77pc/ultimate-ide)

Ultimate IDE grew out of my interest in making collaborative coding predictable. The Flutter/Dart workspace combines synchronized editing, syntax highlighting, file navigation, and an agent activity panel.

![Ultimate IDE demo](https://raw.githubusercontent.com/shah77pc/ultimate-ide/1e3f2eb336bc64ad766412f5cb12c274d8f93097/assets/ide-sample-workspace.png)

### [ValueTracer](https://github.com/shah77pc/valuetracer)

When a calculation produces an unexpected result, I want to know where the number came from. ValueTracer is my dependency-free Python debugger for tracing calculations to observed inputs and source lines. It generates interactive offline HTML reports and JSON exports. The screenshot demonstrates a synthetic invoice calculation.

![ValueTracer synthetic invoice demo](https://raw.githubusercontent.com/shah77pc/valuetracer/e6b5af154cb01b93b47511cf2a85734684479762/demo/invoice-demo.png)

## Other computational research

### [Schur Certificate Verifier](https://github.com/shah77pc/schur-certificate-verifier)

To make finite coloring proofs independently inspectable, I wrote a dependency-free Python checker that validates supplied witnesses, reconstructs logical constraints and replays RUP proof steps. The source-only release includes four passing synthetic tests, not research certificates or claims of new mathematical thresholds.

## Additional software projects

### [Wall Street Flutter Design and Core](https://github.com/shah77pc/wall-street-flutter-packages)

Two reusable Dart packages for shopping and delivery interfaces. `wall_street_design` contains Flutter themes, tokens, motion, and components; `wall_street_core` contains protocol models, pricing helpers, route planning, and delivery tracking without a Flutter dependency. The repository includes a component preview and package tests.

### [NextGen Server-Driven UI](https://github.com/shah77pc/nextgen-server-driven-ui)

A Flutter scene receiver driven by a local Node.js WebSocket server. The server sends full scenes and incremental patches, and the client renders and interpolates the specified components. The repository documents the JSON protocol and contains 50 server effect modules.

### [UltraAgent JavaScript Runtime](https://github.com/shah77pc/ultraagent-js-runtime)

A local JavaScript agent runtime with worker coordination, tool dispatch, terminal operator feedback, Realtime text and voice paths, and experimental music workflows. The repository includes the command-line entry point, terminal views, audio modules, and offline tests.

### [Continues MCP](https://github.com/shah77pc/continues-mcp)

Dart MCP tools for asynchronous editing in a shared UIDE workspace. The `continues`, `parallel`, and `super` entry points cover background edits, concurrent file writers, and coordinated agents. The repository includes a shared editor hub library and documents ordered per-file edits and progress reporting.

### [SongHealer Recovery](https://github.com/shah77pc/songhealer-recovery)

A command-line audio remix pipeline for four separated WAV tracks. It gates drums and bass, adjusts backing beneath vocals, and writes a peak-scaled 24-bit WAV. Whole-song input can first pass through Demucs; the repository includes a deterministic synthetic gate chart.

### [StemTrain](https://github.com/shah77pc/stemtrain)

An experimental audio tool that cuts separate song tracks into reusable clips, records their timing, rebuilds a mix, and swaps selected sounds. A separate module explores drum-hit timing with a small Transformer and renders patterns using a supplied kit. The repository includes a synthetic demo and verification script.

### [UltraAgent C++](https://github.com/shah77pc/ultraagent-cpp)

A Windows terminal interface for agent conversations with a native prompt composer, workspace history, local HTTP and server-sent event streaming, and coordination modules. The repository documents the local service protocol and eight CTest targets.

### [Endpoint Watch](https://github.com/shah77pc/endpoint-watch)

A Windows PowerShell endpoint triage tool that inventories accessible processes and modules, checks Authenticode status, reads selected hook configuration, and compares selected `ntdll.dll` entry bytes. It emits structured findings and optional local JSON Lines reports.

### [ROD OS PE Inspector](https://github.com/shah77pc/rod-os-pe-inspector)

A Python command-line inspector for Windows Portable Executable files. It reports headers, sections, and imports, validates file bounds, and handles malformed inputs with concise errors. The repository includes focused tests and documents the planned loader and kernel work separately.

### [Windows Kernel Startup Audit](https://github.com/shah77pc/windows-kernel-startup-audit)

A PowerShell and C# toolkit for live and offline Windows startup evidence. It inventories configured drivers, loaded kernel images, selected events, offline registry control sets, EFI files, and BCD data, then writes local evidence reports. The repository also includes WinPE media helpers and synthetic tests.

### [UltraAgent Dashboard](https://github.com/shah77pc/ultraagent-dashboard)

A local browser monitor for UltraAgent workspaces. It displays worker availability, activity, room messages, tool output, and file-edit claims through HTTP snapshots and WebSocket updates. The repository includes a real empty-workspace screenshot and local server tests.

### [Calculator Expression Parser](https://github.com/shah77pc/calculator-expression-parser)

A browser calculator with a hand-written recursive-descent arithmetic parser, keyboard and keypad controls, accessible result output, and 13 expression tests. Its README includes a screenshot of the running interface. [Try the live demo](https://shah77pc.github.io/calculator-expression-parser/).

### [Roost Rental Marketplace](https://github.com/shah77pc/roost-rental-marketplace)

A Node.js and SQLite vacation-rental demo with search, booking, trips, reviews, wishlists, and host tools. It includes a real local home screenshot, fictional seed data, and 11 API tests. The demo server binds to loopback by default.

### [CrossBorder Flutter Design](https://github.com/shah77pc/crossborder-flutter-design)

A bilingual English and Spanish Flutter component library with themes, formatting, interaction helpers, and reusable inputs, navigation, messaging, and border-crossing presentation components. Analysis and 41 foundation tests pass; bundled fonts retain their OFL notices.

[Starred repository references](STARRED.md)
