<p align="center">
  <img src="assets/logo.svg" alt="vmscope logo: a heron" width="180">
</p>

<h1 align="center">vmscope</h1>

**vmscope is a command line debugger for virtual machines written in JavaScript, the kind that bot checks such as Cloudflare use to hide their code. It opens the page in Chrome, finds the loop that runs the hidden program, checks at real stops that it reads the instructions correctly, and compares visits to show what differed between them.**

- **For:** reverse engineers and security researchers who look at obfuscated scripts, for example bot checks.
- **You get:** the bytecode as files, the checked instructions in order, a table of what differed between visits, and a recording of each run that others can check without a browser.
- **Runs on:** Chrome on macOS. Linux is being tested.
- **Status:** not released. The code is not in this repository yet.

## What it adds to CDP

vmscope drives Chrome through the Chrome DevTools Protocol (CDP). CDP can stop a script, step it and read its variables. It does not know what a VM is.

| | CDP alone | vmscope |
|---|---|---|
| Find the VM | gives you the script's text | finds the loop that reads the bytecode |
| Be there in time | a script can finish before your breakpoint is set | holds every script before it runs, also in iframes, workers and `eval` |
| Know the instruction | shows variables, not what they mean | computes the next instruction number (*opcode*) itself and compares it with the page's |
| Know what you missed | says nothing | records the gaps it knows of, and never reads silence as "it did not run" |
| Vendor scripts | knows no vendor | finds the loops of Cloudflare, Humbucker, DataDome and PerimeterX by their shape, without code made for one vendor |
| Check it later | the session is gone | `vmscope verify` works out the result again from the saved files |

## Vendors

vmscope looks for the shape of a VM, not for a vendor's name. When a vendor ships a new build, vmscope keeps working as long as the loop still has a known shape.

| Vendor | Status | Where it stands |
|---|---|---|
| **Cloudflare** (challenge page and Turnstile) | ✅ works | All 6 VM loops checked on a live page, 3 in the page and 3 in Turnstile. 333 of 333 checks matched, across three different builds. |
| **Humbucker** | ✅ works | 6 VM loops checked on a live page, in every one of 4 visits. 3 more were found, but the page did not run them. |
| **DataDome** | ✅ works | Device check: its VM loop was checked on a live page, 111 of 111 checks matched, and the page let the visit through. Slider captcha: both VM loops checked while a person solved it, 111 of 111 each. |
| **PerimeterX (HUMAN)** | ✅ works | Its VM loop was checked on live pages of four sites, 16 of 16 checks matched, once while a person solved "Press & Hold". Its captcha also uses WebAssembly, which vmscope does not look into yet. |
| **Akamai** | 🔨 work in progress | The VM is analyzed from saved scripts. Support is planned next. |
| **Kasada** | 🔨 work in progress | The VM is analyzed from saved scripts. Support is planned next. |
| **F5 Shape** | 🔨 work in progress | The VM is analyzed from saved scripts. Support is planned next. |
| **AWS WAF**, **Fastly** | 🔨 work in progress | Their challenges were seen on live pages. Whether they use a VM is being looked at. |

Measured with Chrome 159 on macOS, Cloudflare and Humbucker on 30 December 2026, DataDome and PerimeterX on 1 and 2 January 2027. More vendors will follow.

It is not limited to these vendors. On a large betting site that runs a VM of its own, which vmscope had no special code for, 16 of 16 checks matched too.

It does not solve or bypass a challenge. With `--person` you can solve one yourself in the window, and vmscope shows page by page what it saw before and after.

## How it works

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#13262b", "primaryTextColor": "#e8f1ee", "primaryBorderColor": "#3f7f80", "lineColor": "#6fb7b4", "textColor": "#e8f1ee", "edgeLabelBackground": "#0d1117", "fontSize": "17px"}, "flowchart": {"wrappingWidth": 330, "nodeSpacing": 40, "rankSpacing": 38}}}%%
flowchart TB
    vendor["Vendor script<br/>Cloudflare, Humbucker, ..."] --> hold
    site["Any other script on the page"] --> hold
    hold["1 · Hold it before it runs"] --> find["2 · Find the loop, set breakpoints"]
    find --> stop["3 · Let it run until the loop reads<br/><code>op = code[pc]</code>"]
    stop -->|"code is 17, 4, 92, 8 and pc is 2"| compute["4 · Compute: op must be 92"]
    stop -->|"a few steps later"| page["The page's own op is 92"]
    compute --> compare{"5 · Same?"}
    page --> compare
    compare -.->|"next check"| stop
    compare --> save[("6 · Save scripts and events")]
    save --> result["7 · Work out the result from the files"]
    result --> yes(["Dispatch verified"])
    result --> no(["No verdict, and why"])

    classDef box fill:#13262b,stroke:#3f7f80,color:#e8f1ee
    classDef hot fill:#ffa62b,stroke:#ffa62b,color:#12333a
    class vendor,site,hold,find,stop,compute,page,save,result,no box
    class compare,yes hot
```

The numbers are an example. The page's script is not changed. For some loops, vmscope runs a copy of the page's own decoding step, and Chrome refuses it if it would change anything in the page. Each script is parsed in a separate process with limits on time and memory, because it is untrusted.

**`Dispatch verified`** means that every check that gave an answer matched. vmscope aims for 16 matching checks per loop. If the page ends earlier, 4 can be enough, and the output says how many there were. A single mismatch means no verdict for that loop. It does not mean that every instruction was checked, or that you now know what the program does.

## Commands

Each command answers one question. They all work today in the development version.

| You want to know | Command |
|---|---|
| Is there a VM on this page, and can its instructions be read? | [`run`](#run-find-the-vm-and-check-it) |
| What happens if I solve the challenge myself? | [`run --person`](#--person-solve-the-challenge-yourself) |
| Does the page act differently with a debugger, or in an incognito window? | [`compare`](#compare-change-one-thing-and-see-what-differs) |
| What differs between the visits that passed and the others? | [`outcomes`](#outcomes-what-separates-the-visits-that-passed) |
| What did the page send, and what came back? | [`--capture`](#--capture-keep-the-traffic-of-a-visit) |
| How does the page look from another country? | [`--proxy`](#--proxy-visit-from-another-country) |
| Did I miss anything on this page? | [`complete`](#complete-what-was-not-seen) |
| Which instructions ran, in which order? | [`trace`](#trace-the-checked-instructions-in-order) |
| Where is the bytecode? | [`code`](#code-the-bytecode-as-files) |
| Did the VM change between two recordings? | [`diff`](#diff-one-loop-in-two-recordings) |
| Can somebody else check my result? | [`verify`](#verify-check-a-recording-without-a-browser) |
| Can my AI agent use all this? | [`mcp`](#mcp-let-an-ai-agent-use-it) |

The outputs below are from real visits to pages with a Cloudflare challenge. They are shortened, and the addresses in the commands are examples.

### `run`: find the VM and check it

```nushell
vmscope run https://example.com --save out
```

Opens the page in a fresh Chrome, holds every script before it runs, finds the loops that read bytecode, and stops in them to check that the instructions are read correctly. It makes two visits unless you say otherwise with `--repeat`.

```
Dispatch verified (VMS-RUN-001)
Summary f59173be257e:0 at 0:283150: verified in 1, different in 0, of 1 runs.
Summary f59173be257e:1 at 0:357695: verified in 1, different in 0, of 1 runs.
Summary 102d9aef1ab7:0 at 0:288001: verified in 1, different in 0, of 1 runs.
```

**What it gives you:** the exact place of each VM loop inside a script of several hundred kilobytes, checked against what the page really did. `f59173be257e:0` is the name of a loop. You use it in the other commands.

### `--person`: solve the challenge yourself

```nushell
vmscope run https://example.com --person --save solved
```

Shows the browser window and waits while you click the checkbox, move the slider or pick the pictures. vmscope clicks nothing itself. It records what the scripts did and shows page by page what it saw before and after.

**What it gives you:** a recording of a challenge that a person really solved, to hold against one that failed. It also works with `compare`, where you solve it once in each visit.

### `--capture`: keep the traffic of a visit

```nushell
vmscope run https://example.com --save out --capture all
vmscope capture out --address challenge
```

Keeps every request of the visit in order, with address, status and sizes. You choose what else is kept: `headers`, `cookies`, `sent`, `answers`, or `all`. The second command lists the requests, and `--show 12` prints one in full.

**What it gives you:** what the scripts sent and what the server answered, beside what the VM did. Such a folder can hold logins and cookies, so keep it on your computer.

### `--proxy`: visit from another country

```nushell
vmscope run https://example.com --proxy proxies.json --proxy-country US
```

Sends the whole visit through an HTTP proxy from your file, and nothing around it. If no page comes through the proxy, you get an error and no result. The login is never shown or saved. The time zone and language stay those of your computer.

**What it gives you:** pages that are blocked by country, and a way to see whether your address is the reason for a refusal.

### `compare`: change one thing and see what differs

```nushell
vmscope compare https://example.com --vary level=off,full --expect "Welcome" --save visits
```

Visits a page several times with exactly one thing changed, in mixed order, and lists what differed. `--expect` is a text that only the page you want has, so vmscope can tell whether you got there.

| `--vary` | What changes |
|---|---|
| `level=off,count,light,full` | how much vmscope watches, see below |
| `window=yes,no` | with a visible browser window or without |
| `profile=fresh,incognito` | a normal window or a private one |
| `automation=announced,quiet` | whether pages are told that a program drives the browser |

| Level | What vmscope does |
|---|---|
| `off` | no debugger. It only notes requests, answers and how the visit ended |
| `count` | no debugger. It also counts how often each function and each VM loop ran |
| `light` | the debugger reads the scripts, but nothing stops |
| `full` | stops in the VM loops and checks them, as `run` does |

At `count`, a visit that got past a Cloudflare challenge looks like this:

```
How it ended: passed, and whether somebody acted in the page is not known.
Seen: Cloudflare interstitial (page, 603 ms), Cloudflare widget (frame, 1970 ms).
Bytecode loops: 7 in 98 scripts.
  script 3 of isolate 1 at 0:355550: at least 86010 dispatches.
  script 4 of isolate 3 at 0:208959: at least 4016 dispatches.
```

**What it gives you:** you can see whether the debugger itself changes how a page treats you, instead of guessing. At `count` you learn how often each VM loop ran without a debugger on the page. If something was not counted, the number says "at least".

### `outcomes`: what separates the visits that passed

```nushell
vmscope outcomes visits --pack cloudflare.json
```

Visits nothing. It reads what `compare` saved, puts the visits that passed beside those that did not, and lists the facts that separate them. A *pack* is a small JSON file that says how a vendor's challenge is recognized.

```
passed: 3 visits. not passed: 3 visits.
163 facts could be judged. 154 the same in all visits, 1 separate them.
  start: window - passed: yes | not passed: no
```

**What it gives you:** out of 163 things that could have been the reason, one is left. It does not claim that this is the cause. You test that with another `compare` that changes only this one thing.

### `complete`: what was not seen

```nushell
vmscope complete out
```

Goes through a saved visit and answers eight questions, such as "was everything that was loaded seen?" and "was every script judged?". Each line is full, a gap with its name and place, or not checked.

**What it gives you:** a list of what you do not know. Today it can check three of the eight, so it never says `COMPLETE` yet.

### `trace`: the checked instructions in order

```nushell
vmscope trace out --subject f59173be257e:0 --steps 1..3
```

```
1: pause 139 depth 1 counter=9637 code=18 computed=64 opcode=64 equal
2: pause 173 depth 1 counter=9927 code=177 computed=138 opcode=138 equal
3: pause 177 depth 1 counter=9937 code=6 computed=186 opcode=186 equal
```

Each line is one instruction: where the VM was in its bytecode (`counter`), the raw value there (`code`), the instruction number that vmscope worked out (`computed`) and the one that the page used (`opcode`).

**What it gives you:** the bytecode is encoded, so 18 in the file means instruction 64. This shows that the decoding is understood.

### `code`: the bytecode as files

```nushell
vmscope code out bytecode
```

Writes the bytecode of each checked loop as JSON and, if it fits, as plain bytes. For one Cloudflare challenge that was 42,920 values in the page and 40,771 in Turnstile.

**What it gives you:** the hidden program itself, ready for your own disassembler.

### `diff`: one loop in two recordings

```nushell
vmscope diff monday friday
```

Compares the same loop in two recordings, each made with `--repeat 3` or more.

**What it gives you:** the answer to "did the instructions change, or is it only the normal difference between two visits?". If the recordings cannot decide it, it says so.

### `verify`: check a recording without a browser

```nushell
vmscope verify out
```

Works out the result again from the saved files alone.

**What it gives you:** you can hand a recording to somebody else, and they do not have to trust you.

### `mcp`: let an AI agent use it

```nushell
vmscope mcp --dir recordings
```

Offers the commands to an AI agent through the Model Context Protocol. The agent can only read saved recordings, unless you add `--allow-run`. Then it can also open pages, and `--allow-host` limits which ones.

**What it gives you:** you can ask "which loop changed since Monday?" in plain words.

### Small helpers

- `vmscope explain VMS-RUN-001` says what a code in a report means and what to do next.
- `--json` makes every command but `mcp` print JSON, for your own scripts.

A recording holds full addresses and the text of every script. Look through it before you share it. Use vmscope only on pages you are allowed to examine.

## Limits

- **A sample, not a full trace:** 16 matching checks per loop, more for some kinds of loops or if you ask for them, and up to 16 loops per run. Tracing every instruction is on the roadmap.
- **Known loop shapes only.** If it finds none, the page can still have a VM. It does not look inside WebAssembly.
- **A blind moment in Chrome 159:** after a page asks for another document, no breakpoint stops until that document arrives or the request ends. vmscope records it.
- **It can be noticed.** Stops take time, and a page can measure time. In rare cases a stop also makes Chrome run a small piece of the page's own code. A way to check a loop without stopping the page is being worked on. `compare` can also visit a page without the debugger and show what differed, but not why.
- **Chrome only,** tested on macOS. On Linux, 1,150 offline tests and 33 of 35 tests in Chrome passed on 31 December 2026. The other two need a screen, and the server had none. Other browsers and systems are not supported.

## Roadmap

✅ works today, 🔨 being worked on, ⬜ planned. No dates.

| | Before the first release |
|---|---|
| ✅ | Hold every script before it runs, also in iframes, workers and `eval` |
| ✅ | Find the loops and check their opcodes at real stops |
| ✅ | Save a run and verify it without a browser |
| ✅ | Trace, bytecode export, comparing two recordings |
| ✅ | `--person`: act in the page yourself, see each page before and after |
| ✅ | `compare`: visit a page several times with one thing changed, such as the debugger or an incognito window, and see what differs |
| ✅ | MCP server, so that an AI agent can use vmscope |
| ✅ | How a visit ended: passed, refused, still at a challenge, or asked again |
| ⬜ | Compare a first visit with a returning one |
| ✅ | `outcomes`: list what separates visits that passed from visits that failed |
| ⬜ | Which script and line sent a request, as far as Chrome tells |
| 🔨 | `complete`: one report that lists everything loaded and everything missed |
| ✅ | Keep the traffic of a visit beside what the scripts did: requests, headers, cookies, what was sent and answered |
| ✅ | Visit through a proxy, for pages that are blocked by country |
| ⬜ | Record mouse, touch and key events while a person solves a challenge |
| ⬜ | Which browser values a script reads, and which it looked for and did not find |
| 🔨 | `disasm`: a listing of the bytecode that marks each line as observed or computed |
| ✅ | Count how often each part of a script ran, without the debugger |
| ✅ | Show only a part of a long trace |
| ✅ | DataDome and PerimeterX on live pages |
| 🔨 | Akamai, Kasada and F5 Shape on live pages |
| 🔨 | Check a loop without stopping the page |
| ⬜ | Set your own breakpoints, step and watch values, also in scripts without a VM |
| 🔨 | Tested on Linux |

| | Later |
|---|---|
| ⬜ | Trace every instruction instead of a sample |
| ⬜ | Report what changed between two builds of a script |
| ⬜ | Search a recording for a value, and list the strings decoded at run time |
| 🔨 | Vendor packs: how to recognize one vendor's challenge (works), and which stages it should show, so that a missing one is reported |
| ⬜ | WebAssembly |
| ⬜ | Desktop: Edge, Brave, Firefox, Safari |
| ⬜ | Android: Chrome, Firefox |
| ⬜ | iOS: Safari, Chrome, Firefox |
| ⬜ | Windows |

## License

[MIT](LICENSE)
