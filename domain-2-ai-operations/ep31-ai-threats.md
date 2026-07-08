---
layout: default
title: "AI Threats: Data Poisoning, Prompt Injection & Model Theft | ISACA AAIA Ep. 31"
description: "Explore AI threats across three attack surfaces: data leakage, data and model poisoning, model theft, prompt injection, evasion, inversion, and disruption."
keywords: "AI threats, attack surface, training data leakage, data exfiltration, data poisoning, model poisoning, model theft, prompt injection, model evasion, model inversion, denial of service, retrieval augmented generation, ISACA AAIA"
author: "RooCloud"
image: "https://img.youtube.com/vi/kh95HOcRPkk/maxresdefault.jpg"
permalink: /domain-2-ai-operations/ep31-ai-threats.html
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "AI Threats: Data Poisoning, Prompt Injection & Model Theft",
  "description": "Explore AI threats across three attack surfaces: data leakage, data and model poisoning, model theft, prompt injection, evasion, inversion, and disruption.",
  "thumbnailUrl": "https://img.youtube.com/vi/kh95HOcRPkk/maxresdefault.jpg",
  "uploadDate": "2026-05-01",
  "contentUrl": "https://www.youtube.com/watch?v=kh95HOcRPkk",
  "embedUrl": "https://www.youtube.com/embed/kh95HOcRPkk",
  "publisher": {
    "@type": "Organization",
    "name": "RooCloud",
    "logo": {
      "@type": "ImageObject",
      "url": "https://roocloud.com/assets/logo.png"
    }
  }
}
</script>
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What are the three attack surfaces of an AI system?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "An attack surface is any digital location where an unauthorized person might try to break in or cause damage. The three surfaces are development-time threats that occur while the system is being built, runtime security threats that target the conventional servers and infrastructure hosting the model, and threats through use that happen during routine daily operations involving what users type in and what the system answers back."
      }
    },
    {
      "@type": "Question",
      "name": "What is the difference between data poisoning and model poisoning?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Data poisoning means deliberately injecting malicious or corrupted information into the training dataset to manipulate how the system behaves, which can also affect retrieval augmented generation when an attacker sneaks false information into documents the AI reads. Model poisoning is different because the attacker directly tampers with the mathematical parameters, core architecture, or software libraries of the model itself, which can also happen if you buy a pre-trained system that was tampered with before delivery."
      }
    },
    {
      "@type": "Question",
      "name": "How can an AI model be stolen without breaking into the server?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Beyond directly downloading the model files, an attacker can send thousands of carefully designed questions to the system and analyze the exact answers it gives to reverse engineer the mathematical logic and build an exact digital clone. It is like a rival chef tasting your signature dish every day until they figure out your secret recipe without ever stepping into your kitchen."
      }
    },
    {
      "@type": "Question",
      "name": "What is a prompt injection attack?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A prompt injection targets generative systems with specifically crafted text commands that manipulate the system into ignoring its original safety rules, like hypnotizing a loyal guard into opening a vault. An indirect prompt injection happens when the system reads a seemingly normal file containing hidden malicious instructions. Developers defend with structural templates that sanitize inputs and filters that monitor and block inappropriate outputs."
      }
    }
  ]
}
</script>

**[🏠 Back to Exam Syllabus](../README.md)** | **[📺 RooCloud on YouTube](https://youtube.com/@roocloud)** | **[🌐 RooCloud Practice Exams](https://roocloud.com)**

---

# AI Threats: Data Poisoning, Prompt Injection, and Model Theft

This episode of the **ISACA Advanced in AI Audit (AAIA)** exam prep series walks through the major threats facing AI systems across the entire life cycle, from build through to live use. You'll see how attackers target different stages, the distinct categories of malicious activity that exist, and the unique risks that come with adopting vendor-built AI. The discussion equips auditors to ask sharp security questions of any internal team or external supplier proposing an AI tool.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0QZ0z5TrNTU" title="AI Threats: Data Poisoning, Prompt Injection & Model Theft" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

<div class="takeaways" markdown="1">

## What this episode covers

* **The three AI attack surfaces** — development-time, runtime security, and threats through use.
* **Training data leakage and exfiltration** — how weak supply chain controls let sensitive data walk out of the workspace.
* **Data poisoning and RAG risks** — corrupting training datasets and the documents AI systems read at run time.
* **Model poisoning** — tampering with parameters, architecture, libraries, or pre-trained vendor models.
* **Model theft** — direct file theft and reverse engineering by querying the model thousands of times.
* **Prompt injection, model evasion, and model inversion** — the main threats that arise during normal user interaction.
* **Vendor risk and AI solution disruption** — inherited supplier vulnerabilities and denial-of-service attacks on AI services.

Watch the full episode above for the worked examples and detailed explanations of each concept.

</div>

## Frequently Asked Questions

### What are the three attack surfaces of an AI system?
An attack surface is any digital location where an unauthorized person might try to break in or cause damage. The three surfaces are development-time threats that occur while the system is being built, runtime security threats that target the conventional servers and infrastructure hosting the model, and threats through use that happen during routine daily operations involving what users type in and what the system answers back.

### What is the difference between data poisoning and model poisoning?
Data poisoning means deliberately injecting malicious or corrupted information into the training dataset to manipulate how the system behaves, which can also affect retrieval augmented generation when an attacker sneaks false information into documents the AI reads. Model poisoning is different because the attacker directly tampers with the mathematical parameters, core architecture, or software libraries of the model itself, which can also happen if you buy a pre-trained system that was tampered with before delivery.

### How can an AI model be stolen without breaking into the server?
Beyond directly downloading the model files, an attacker can send thousands of carefully designed questions to the system and analyze the exact answers it gives to reverse engineer the mathematical logic and build an exact digital clone. It is like a rival chef tasting your signature dish every day until they figure out your secret recipe without ever stepping into your kitchen.

### What is a prompt injection attack?
A prompt injection targets generative systems with specifically crafted text commands that manipulate the system into ignoring its original safety rules, like hypnotizing a loyal guard into opening a vault. An indirect prompt injection happens when the system reads a seemingly normal file containing hidden malicious instructions. Developers defend with structural templates that sanitize inputs and filters that monitor and block inappropriate outputs.

<div class="cta" markdown="1">

### 📚 Master the ISACA AAIA Exam!

Ready to test your knowledge? Access chapter-specific **Multiple Choice Questions (MCQs)** and full-length practice exams for the ISACA AAIA certification at **[RooCloud.com](https://roocloud.com)**. Solve the chapter-wise questions to reinforce this lesson before moving to the next episode.

</div>

---

*Reference: This article is based on concepts discussed in [AI Threats: Data Poisoning, Prompt Injection & Model Theft](https://www.youtube.com/watch?v=kh95HOcRPkk).*
