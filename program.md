---
title: Program
---

# Program

SCCP 2026 is a one-day workshop co-located with [VLDB 2026](https://vldb.org/2026/)
in Boston. Paper titles link to the camera-ready PDF where available.

The workshop is open to everyone working in this area; no registration or
paper required. If you would like to attend, please contact [the chair](mailto:naizhengtan@gmail.com).
The workshop takes place in **Commonwealth Ballroom C**.
Remote attendance is also available via Zoom:

<div style="border: 1px solid #157878; border-left: 6px solid #157878; border-radius: 4px; padding: 1rem 1.25rem; margin: 1.5rem 0; background-color: #f5fafa;">
  <div style="font-size: 0.9rem; text-transform: uppercase; letter-spacing: 0.05em; color: #157878; margin-bottom: 0.4rem;">Join us remotely</div>
  <a href="https://northeastern.zoom.us/j/96722215365" style="font-size: 1.25rem; font-weight: bold;">Workshop Zoom link</a>
  <p style="margin: 0.6rem 0 0; color: #606c71; font-size: 0.95rem;">
    The meeting is password protected. Please
    <a href="mailto:naizhengtan@gmail.com?subject=SCCP%202026%20Zoom%20password">contact the PC chair</a>
    and the password will be sent to you.
  </p>
</div>

All times are **Eastern Time (ET, UTC&minus;4)**, the local time in Boston.

<div class="legend">
  <strong>Talk format:</strong> &#127908;&nbsp;Long talk (15 min) &nbsp;&middot;&nbsp;
  &#9889;&nbsp;Lightning talk (5 min) &nbsp;&middot;&nbsp; &#127942;&nbsp;Best Paper
</div>

---

## Friday, September 4, 2026 &mdash; Commonwealth Ballroom C (all times ET)

<div class="schedule" markdown="1">

<div class="event break" markdown="1">
<div class="event-head"><span class="event-time">8:45&ndash;8:50</span><span class="event-title">Opening remark</span></div>
</div>

<div class="event keynote" markdown="1">
<div class="event-head"><span class="event-time">8:50&ndash;9:40</span><span class="event-title">Keynote</span></div>
<div class="event-body" markdown="1">

_Speaker: Alexey Gotsman (IMDEA Software Institute and Amazon Web Services)_

**Testing Consistency of Distributed Databases at AWS**

Abstract: Checking whether a given database run is correct with respect to the intended isolation-level specification is often computationally hard. I will describe our ongoing work at Amazon Web Services on a tool that makes this problem tractable by exploiting database-internal information, such as transaction timestamps assigned by the concurrency control. I will also explain how we applied the tool to Aurora Limitless Database - a horizontally scalable variant of Aurora PostgreSQL with strongly consistent distributed transactions. Our tool uses concurrency-control information from a run of a distributed database, such as Aurora Limitless, to deterministically replay this run on a compatible non-distributed database, such as community PostgreSQL. Any mismatch in the database output signals a bug in the original run. This approach covers a large subset of SQL, including predicates and DDL statements, and faithfully checks the intricacies of isolation levels provided by PostgreSQL.

Bio: Alexey Gotsman is a Research Professor at the IMDEA Software Institute in Madrid, Spain and a Scholar at Amazon Web Services. He obtained his PhD at the University of Cambridge, UK. His research interests are in distributed computing, software verification and the combinations of the two.

</div>
</div>

<div class="event session" markdown="1">
<div class="event-head"><span class="event-time">9:40&ndash;10:15</span><span class="event-title">Session 1: Checking Reality</span></div>
<div class="event-body" markdown="1">

_Session Chair: Si Liu (The Chinese University of Hong Kong, Shenzhen)_

[**Extending Elle for Transaction Workloads with Duplicate Values**](https://arxiv.org/pdf/2607.17515) &#127908;  
_Zhiheng Cai (Tsinghua University), Si Liu (The Chinese University of Hong Kong, Shenzhen), Hengfeng Wei (Hunan University), Yuxing Chen (Renmin University of China)_

**[Efficient Black-Box Serializability Checking in the Presence of Range Predicates](papers/sccp26-serializability-range-predicates.pdf)** &#127908;  
_Qikang Liu (Simon Fraser University), Si Liu (The Chinese University of Hong Kong, Shenzhen), Yuepeng Wang (Simon Fraser University)_

**[Specifying and Analyzing Transactional Consistency Models with Predicates](papers/sccp26-consistency-models-predicates.pdf)** (Extended Abstract) &#9889;  
_Hengfeng Wei (Hunan University), Si Liu (The Chinese University of Hong Kong, Shenzhen), Yuxing Chen (Renmin University of China)_

</div>
</div>

<div class="event break" markdown="1">
<div class="event-head"><span class="event-time">10:15&ndash;10:45</span><span class="event-title">Coffee Break</span></div>
</div>

<div class="event session" markdown="1">
<div class="event-head"><span class="event-time">10:45&ndash;11:15</span><span class="event-title">Session 2: Who Broke Serializability and Snapshot Isolation?</span></div>
<div class="event-body" markdown="1">

_Session Chair: Shuai Mu (Stony Brook University)_

**[Diagnosing the Structure of Strict-Serializability Violations Across Spanner-like Read-Only Transaction Protocols](papers/sccp26-strict-serializability-violations.pdf)** &#127908;  
_Sejong Kim (Korea University), Yon Dohn Chung (Korea University)_

**[Verified Key-Value Stores Satisfying Snapshot Isolation](papers/sccp26-verified-kv-snapshot-isolation.pdf)** (Extended Abstract) &#127908;  
_Arnaud Daby-Seesaram (Aarhus University), Léon Ducruet (Aarhus University), Lars Birkedal (Aarhus University), Amin Timany (Aarhus University)_

</div>
</div>

<div class="event session" markdown="1">
<div class="event-head"><span class="event-time">11:15&ndash;11:35</span><span class="event-title">Session 3: Consistency Goes Agentic</span></div>
<div class="event-body" markdown="1">

_Session Chair: Cheng Tan (Northeastern University)_

**[Notified Serializability: A Consistency Model for Concurrent LLM Agents](papers/sccp26-notified-serializability.pdf)** (**Best Paper** &#127942;) &#127908;  
_Hongtao Lyu (Shanghai Jiao Tong University), Dingyan Zhang (Shanghai Jiao Tong University), Mingyu Wu (Shanghai Jiao Tong University), Xingda Wei (Shanghai Jiao Tong University), Haibo Chen (Shanghai Jiao Tong University)_

**[Beyond Pass Rate: A Hierarchy of Behavioral Consistency for LLM Agents](papers/sccp26-behavioral-consistency-llm-agents.pdf)** &#9889;  
_Tian Lu (Northeastern University), Zikai Wang (Northeastern University), Cheng Tan (Northeastern University)_

</div>
</div>

<div class="event session" markdown="1">
<div class="event-head"><span class="event-time">11:35&ndash;12:10</span><span class="event-title">Session 4: Many Models, One Theory</span></div>
<div class="event-body" markdown="1">

_Session Chair: Hengfeng Wei (Hunan University)_

**[Polygraph: From Transaction Isolation Guarantees to Isolation Verification](papers/sccp26-polygraph.pdf)** &#9889;  
_Jian Zhang (Northeastern University), Cheng Tan (Northeastern University)_

[**Semantic Conformance of Concurrency Control Protocols under Mixed Isolation Levels**](http://arxiv.org/abs/2607.16696) &#127908;  
_Qiuhuan Xiong (Nanjing University), Si Liu (The Chinese University of Hong Kong, Shenzhen), Hengfeng Wei (Hunan University), Yuxing Chen (Renmin University of China), Jidong Ge (Nanjing University)_

**[Reduce Once, Verify Many: Verifying Isolation Guarantees via Hierarchical Abstractions](papers/SCCP_2026_Ghasemirad_final.pdf)** &#127908;  
_Shabnam Ghasemirad (ETH Zurich), Christoph Sprenger (ETH Zurich), Si Liu (The Chinese University of Hong Kong, Shenzhen), David Basin (ETH Zurich)_

</div>
</div>

</div>
---

[**AI-generated summaries of the accepted papers**](sccp26-paper-summaries.html)
&mdash; short overviews of all 10 papers, produced by an AI model and lightly
reviewed. Please refer to the papers above for authoritative descriptions.
