---
title: "Resume"
date: 2022-06-13T21:28:51+01:00
draft: false

showDate : false
showDateOnlyInArticle : false
showDateUpdated : false
showHeadingAnchors : false
showPagination : false
showReadingTime : false
showTableOfContents : true
showTaxonomies : false 
showWordCount : false
showSummary : false
sharingLinks : false
showEdit: false
showViews: false
showLikes: false
layoutBackgroundHeaderSpace: false

---


## Education

<table>
    <thead>
        <tr>
            <th>School</th>
            <th>Link</th>
            <th>Degree</th>
            <th>Date</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><img class="customEntitityLogo" src="mit.png"/></td>
            <td><a href="https://micromasters.mit.edu/ds/" target="_blank">MIT xPro</a></td>
            <td>Mini Masters in Statistics & Data Science</td>
            <td>2025</td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="uab.svg"/></td>
            <td><a href="https://www.uab.edu/home/" target="_blank">University of Alabama at Birmingham</a></td>
            <td>Masters in Data Science</td>
            <td>2024</td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="nie.png"/></td>
            <td><a href="https://www.nie.ac.in" target="_blank">National Institute of Enginering</a></td>
            <td>Bachelors in Information Science</td>
            <td>2017</td>
        </tr>
    </tbody>
</table>

## Publications

<table>
    <thead>
        <tr>
            <th>Journal</th>
            <th>Title</th>
            <th>Description</th>
            <th>Link</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><img class="customEntitityLogo" src="icml.svg"/></td>
            <td>LLM-Guided Hard Negative Mining for Structured Product Data Matching</td>
            <td><strong>Manoj Chandrashekar Rao</strong>, Mohammed Abraar, Raj Abhijit Dandekar, Prathamesh Dinesh Joshi, Rajat Dandekar, Sreedath Panat. 2nd ICML Workshop on Foundation Models for Structured Data, 2026.</td>
            <td><a href="https://openreview.net/forum?id=oTxjy6BBcb" target="_blank">OpenReview</a></td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="paper.svg"/></td>
            <td>How Many Latent-Attention Layers Does a Mamba-2 Hybrid Need to Retrieve?</td>
            <td><strong>Manoj Chandrashekar Rao</strong>, Yash Dixit. Accepted at EMC2 at AAAI.</td>
            <td>—</td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="arxiv.png"/></td>
            <td>Sensitivity-Positional Co-Localization in GQA Transformers</td>
            <td>Discovered that task-sensitive and RoPE-influential layers sit at opposite ends of Llama 3.1 8B, yet targeting both LoRA and RoPE adaptations at the sensitive layers beats all alternatives by 4–16pp across six benchmarks at just $100 compute - proving where you fine-tune matters more than why.</td>
            <td><a href="https://doi.org/10.48550/arXiv.2604.07766" target="_blank">arXiv</a></td>
        </tr>
    </tbody>
</table>


## Projects

<table>
    <thead>
        <tr>
            <th>Project</th>
            <th>Name</th>
            <th>Description</th>
            <th>Link</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><img class="customEntitityLogo" src="legal-slm.svg"/></td>
            <td>Legal/Financial SLM family - pretraining → alignment → eval, from scratch</td>
            <td>Built a legal/financial SLM family end-to-end: pretrained a 125M Llama-style model from scratch on a self-cleaned 2.04B-token corpus (16K BPE, 8×H100, ppl 9.13), then layered SFT/RAFT/DPO/RLAIF (reward model + GRPO), a QLoRA Gemma-2-2B baseline, and KV-cache/speculative/ONNX-WebGPU inference - 22 models on HuggingFace, scored on a tokenizer-fair + independent LLM-judge leaderboard, served on Modal + Vercel.</td>
            <td><a href="https://github.com/mcrao/legal-slm-125M" target="_blank">GitHub</a><br/><a href="https://legal-slm-125.vercel.app" target="_blank">Vercel</a></td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="infertutor.svg"/></td>
            <td>Optimized a Production-grade Multimodal LLM Inference Serving System</td>
            <td>Developed and optimized a scalable multimodal LLM serving infrastructure using Qwen3-VL-4B, vLLM, Modal, and H100 GPUs, systematically tuning inference parameters (batching, prefix caching, chunked prefill, replicas, and concurrency) to maximize throughput while minimizing p95 latency and GPU cost under production-scale load tests.</td>
            <td><a href="https://github.com/mcrao/infert-tutor-arena-capstone" target="_blank">GitHub</a></td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="rag.png"/></td>
            <td>Production-Ready RAG Pipeline</td>
            <td>Achieved production-grade document retrieval and generation, as validated by modular architecture and scalable design, by implementing a RAG system with LangChain, vector stores, and LLM orchestration.</td>
            <td><a href="https://github.com/mcrao/RAG/tree/main/prod-rag" target="_blank">GitHub</a></td>
        </tr>
    </tbody>
</table>


## Experience

<table>
    <thead>
        <tr>
            <th>Company</th>
            <th>Link</th>
            <th>Role</th>
            <th>Dates</th>
            <th>Type</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><img class="customEntitityLogo" src="711.png"/></td>
            <td><a href="https://www.7-eleven.com/" target="_blank">7-Eleven, Inc</a></td>
            <td>AI Engineer</td>
            <td>2025-Present</td>
            <td>Full Time</td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="711.png"/></td>
            <td><a href="https://www.7-eleven.com/" target="_blank">7-Eleven, Inc</a></td>
            <td>Machine Learning Intern</td>
            <td>2024 (Summer)</td>
            <td>Full Time</td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="kent.png"/></td>
            <td><a href="https://www.kentucky.gov/Pages/home.aspx" target="_blank">Commonwealth of Kentucky</a></td>
            <td>Student University Partnership Intern</td>
            <td>2024 (Spring)</td>
            <td>Remote</td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="711.png"/></td>
            <td><a href="https://www.7-eleven.com/" target="_blank">7-Eleven, Inc</a></td>
            <td>Lead Data Engineer</td>
            <td>2022-2023</td>
            <td>Full Time</td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="ilabs.png"/></td>
            <td><a href="https://www.concentrix.com/" target="_blank">Concentrix iLabs</a></td>
            <td>Senior Data Engineer</td>
            <td>2021-2022</td>
            <td>Remote</td>
        </tr>
        <tr>
            <td><img class="customEntitityLogo" src="mindtree.png"/></td>
            <td><a href="https://www.ltimindtree.com/" target="_blank">Mindtree Limited</a></td>
            <td>Senior Data Engineer</td>
            <td>2017-2021</td>
            <td>Full Time</td>
        </tr>
    </tbody>
</table>
