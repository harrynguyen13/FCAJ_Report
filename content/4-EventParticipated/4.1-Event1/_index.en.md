---
title: "Cloud & AI Infrastructure Meetup"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

### Event Details

- **Event name:** From Learning to Building & Cloud & AI Infrastructure Meetup
- **Date:** 24/10/2026
- **Location:** AWS Office, Grand Terra Tower, 36 Cat Linh Street, Hanoi
- **Role:** Attendee, learning, following technical sessions, and participating in discussions and Q&A.

### Main Topics

- **Morning – Cloud Quest:** Explored an interactive 3D approach to learning AWS, with simulated labs, quizzes, and flashcards that make AWS concepts more visual.
- **Afternoon – Cloud & AI Infrastructure:** Covered Object Storage beyond S3, including Ceph, MinIO, and SeaweedFS; LLM Serving and GPU Inference optimization using Multi-Tenant, KV Cache, and NVIDIA Dynamo; and AI applications such as RAG, Chatbot, Memory, Digital Twin, and Agentic AI. The program also included a Panel Discussion & Q&A.

### Lessons Learned and Team Contributions

- **AI data storage and comparison with the team's architecture:** The sessions on Ceph, MinIO, and SeaweedFS broadened the team's perspective on the trade-offs among performance, scalability, and cost in Object Storage beyond the S3 ecosystem. The team then reviewed the design of the *Isolated Internal Storage System Using S3 VPC Endpoints* to clarify why an isolated AWS model was selected and to document access-control boundaries and data flows more rigorously.
- **Optimizing AI infrastructure performance and cost:** The topics of Multi-Tenant, KV Cache, and NVIDIA Dynamo helped the team better identify ways to reduce compute waste when serving models in production. They also reinforced the value of evaluating latency, throughput, and total cost of ownership (TCO), instead of relying on individual configuration details alone.
- **Turning knowledge into hands-on deliverables:** The *Cloud Quest* approach, combining visual models, simulated labs, and knowledge checks, suggested ways to make the team's architecture diagrams, test scenarios, and VPC Endpoint configuration guide easier for report reviewers to read and verify.
- **The team's direct contribution at the event:** Members coordinated note-taking across the morning and afternoon sessions and asked questions during Q&A and the Panel Discussion to clarify the intersection of network security and AI infrastructure. The team then consolidated its notes into a shared architecture record to keep the worklog and project documentation aligned.


### Event Photos

<figure>
  <img src="/FCAJ_Report/images/event1.jpg" alt="Group photo at the Cloud & AI Infrastructure Meetup" style="max-width:100%; height:auto;" />
  <figcaption>Attendees at the Cloud & AI Infrastructure Meetup.</figcaption>
</figure>

<figure>
  <img src="/FCAJ_Report/images/event1%281%29.jpg" alt="AI applications presentation at the Cloud & AI Infrastructure Meetup" style="max-width:100%; height:auto;" />
  <figcaption>Presentation on AI applications.</figcaption>
</figure>

