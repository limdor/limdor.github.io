---
layout: page
title: WG21 Papers
permalink: /wg21papers/
---

## Active papers

This is the list of active papers to improve C++ that I am involved as an author:

| Paper | Authors | Github Issue | Status |
| --- | --- | --- | --- |
| [is_*_type should imply is_type](https://wg21.link/p3781) | Xavier Bonaventura | [Issue](https://wg21.link/p3781/github) | Discussed in [SG20 Telecon on October 2025](https://github.com/cplusplus/papers/issues/2391#issuecomment-3488201783). Rejected for C++26 by [LEWG in Kona meeting](https://github.com/cplusplus/nbballot/issues/760#issuecomment-3707439116). To be discussed on [LEWG telecon on January 12th](https://github.com/cplusplus/LEWG/wiki/2027-Telecons). |
| [cstring_view](https://wg21.link/p3655) | Peter Bindels<br>Hana Dusíková<br>Jeremy Rifkin<br>Marco Foco<br>Alexey Shevlyakov<br>Thomas Köppe<br>Xavier Bonaventura | [Issue](https://wg21.link/p3655/github) | Multiple direction polls taken. To be seen again by LEWG, not scheduled yet. |
| [Stopping the train as the least bad option](https://wg21.link/p4478) | Xavier Bonaventura | [Issue](https://wg21.link/p4478/github) | Informational only. |
| [Add `std::span<char>` overload to `to_chars`](https://isocpp.org/files/papers/P4532R0.html) | Xavier Bonaventura | No GitHub issue yet. | Not yet published, it will be available in the January mailing. |

This is the list of active papers to improve C++ that I am interested in and I track their status closely:

| Paper | Authors | Github Issue | Status |
| --- | --- | --- | --- |
| [A more composable `from_chars`](https://wg21.link/p2584) | Corentin Jabot | [Issue](https://wg21.link/p2584/github) | General direction was supported by LEWG in 2022. No new revision since then. |
| [A framework for systematically addressing undefined behaviour in the C++ Standard](https://wg21.link/p3100) | Timus Doumler<br>Joshua Berne | [Issue](https://wg21.link/p3100/github) | Case-by-case wording review has been done in several telecons. |
| [Controlling Contract-Assertion Properties](https://wg21.link/p3400) | Joshua Berne | [Issue](https://wg21.link/p3400/github) | R3 was seen by EWG and encouraged more work and approved direction. EWG also asked to be seen by LEWG. |
| [Profile invalidation - eliminating dangling pointers](https://wg21.link/p3446) | Bjarne Stroustrup | [Issue](https://wg21.link/p3446/github) | Seen by SG23 in Wroclaw. No new revision since then. |
| [You shall not pass char* - Safety concerns working with unbounded null-terminated strings](https://wg21.link/p3566) | Marco Foco<br>Joshua Krieghauser<br>Alexey Shevlyakov<br>Giuseppe D'Angelo | [Issue](https://wg21.link/p3566/github) | R0 was seen by SG23 and forwarded to LEWG. R1 was seen by LEWG and requested further work. SG16 also wants to see the paper. |
| [C++ Profiles: The Framework](https://wg21.link/p3589) | Gabriel Dos Rios | [Issue](https://wg21.link/p3589/github) | R2 version seen in EWG and encouraged more work. |
| [Making Safe C++ happen](https://wg21.link/p3700) | Peter Bindels | [Issue](https://wg21.link/p3700/github) | More worked was encouraged after seeing R0 in SG23 and EWG. |
| [What are profiles?](https://wg21.link/p3704) | Bjarne Stroustrup | [Issue](https://wg21.link/p3704/github) | Informational only. |
| [Subsetting](https://wg21.link/p3716) | Peter Bindels | [Issue](https://wg21.link/p3716/github) | More worked was encouraged after seeing R0 in SG23. |
| [A type-safety profile](https://wg21.link/p3984) | Bjarne Stroustrup | [Issue](https://wg21.link/p3984/github) | R0 was seen and SG23 and polled showing support. |
| [A proposed plan for profiles in C++](https://wg21.link/p4186) | Peter Bindels | [Issue](https://github.com/cplusplus/papers/issues/2742) | |
| [An initialization profile](https://wg21.link/p4222) | Bjarne Stroustrup | [Issue](https://wg21.link/p4222/github) | R0 was seen and SG23 and encouraged more work. |
| [Proposed wording for the initialization profile](https://wg21.link/p4416) | Michael Wong<br>Bjarne Stroustrup | [Issue](https://wg21.link/p4416/github) | To be seen by SG23, not yet scheduled. |

## Approved papers

This is the list of papers to improve C++ that I was involved as an author, and they were incorporated in the draft:

| Paper | Authors | Github Issue | Status |
| --- | --- | --- | --- |
| [mdspan.at()](https://wg21.link/p3383) | Stephan Lachnit<br>Xavier Bonaventura | [Issue](https://wg21.link/p3383/github) | Approved for C++26. Available in the [latest C++ draft](https://eel.is/c++draft/mdspan.mdspan.members). |

This is the list of papers to improve C++ that I was interested in, I was tracking their status closely, and they were incorporated in the draft:

| Paper | Authors | Github Issue | Status |
| --- | --- | --- | --- |
| [Thread attributes](https://wg21.link/p2019) | Corentin Jabot | [Issue](https://wg21.link/p2019/github) | R7 with prposed SG16 changes approved by LEWG and forwarded to LWG. Approved for C++29. |
| [Undefined Behavior and IFNDR Annexes](https://wg21.link/p3596) | Joshua Berne<br>Timur Doumler<br>Jens Maurer<br>Shafik Yaghmour | [Issue](https://wg21.link/p3596/github) | It is in CWG. Approved for C++29. |
| [Addenda to the Undefined Behavior and IFNDR Annexes](https://wg21.link/p4284) | Joshua Berne | [Issue](https://wg21.link/p4284/github) | Approved for C++29. |

## Inactive papers

This is the list of inactive papers to improve C++ that I was involved as an author:

| Paper | Authors | Github Issue | Status |
| --- | --- | --- | --- |
| [Allow `[[nodiscard]]` in type alias declarations](https://wg21.link/p3245) | Xavier Bonaventura | [Issue](https://wg21.link/p3245/github) | Rejected (I have no plan to continue purusing this paper. After initial feedback it was seen that cost/benefit is not worth it.) |

This is the list of inactive papers to improve C++ that I was interested in and I was tracking their status closely:

| Paper | Authors | Github Issue | Status |
| --- | --- | --- | --- |
| [Adding an Undefined Behavior and IFNDR Annex](https://wg21.link/p3075) | Shafik Yaghmour | [Issue](https://wg21.link/p3075/github) | Superseded by P3596 that was approved for C++29. |
| [Core safety profiles for C++26](https://wg21.link/p3081) | Herb Sutter | [Issue](https://wg21.link/p3081/github) | Consensus against inclusion for C++26 but in favor for a whitepaper. Abandoned according the author. |
| [A framework for Profiles development](https://wg21.link/p3274) | Bjarne Stroustrup | [Issue](https://wg21.link/p3274/github) | R0 was seen in SG23. GitHub issue is closed. |
| [A Safety Profile Verifying Initialization](https://wg21.link/p3402) | Marc-André Laverdière<br>Christopher Lapkowski<br>Charles-Henri Gros | [Issue](https://wg21.link/p3402/github) | R3 seen in SG23 and polled to forward it to EWG. Superseded by P4222 and P4416. |
| [Strategy for removing safety-related UB by default](https://wg21.link/p3436) | Herb Sutter | [Issue](https://wg21.link/p3436/github) | Seen by SG23 in Wroclaw. Superseded by P3656. |
| [Profiles syntax](https://wg21.link/p3447) | Bjarne Stroustrup | [Issue](https://wg21.link/p3447/github) | SG23 liked the syntax. GitHub issue is closed. |
| [Stop the Bleeding but, First, Do No Harm](https://wg21.link/p3498) | Gabriel Dos Reis<br>Thomas Wise<br>Zachary Henkel | [Issue](https://wg21.link/p3498/github) | Informational only. GitHub issue is closed. |
| [Dealing with pointer errors: Separating static and dynamic checking](https://wg21.link/p3611) | Bjarne Stroustrup | [Issue](https://wg21.link/p3611/github) | Informational only. GitHub issue is closed. |
| [A principled approach to safety profiles](https://wg21.link/p3649) | Jonathan Müller | [Issue](https://wg21.link/p3649/github) | Informational only. GitHub issue is closed. |
| [Initial draft proposal for core language UB white paper: Process and major work items](https://wg21.link/p3656) | Herb Sutter<br>Gasper Azman | [Issue](https://wg21.link/p3656/github) | R1 seen by EWG and agreed on the strategy proposed. I believe this has been superseded by P3596 and P3100. GitHub issue is closed. |
| [Safer StringViewLike Functions for Replacing char* strings](https://wg21.link/p3711) | Marco Foco | [Issue](https://wg21.link/p3711/github) | No consensus to dedicate more time. |
| [A gentle introduction to pointer authentication](https://wg21.link/p3751) | Oliver Hunt<br>John McCall | [Issue](https://wg21.link/p3751/github) | Informational only. GitHub issue is closed. |
