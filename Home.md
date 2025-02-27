# Proxy Chain Router

Welcome to **Proxy Chain Router**—a universal, framework-agnostic solution for orchestrating multiple proxies, anonymity (via [proxy-chain](https://github.com/apify/proxy-chain)), and advanced routing logic. This Wiki contains everything you need to get started, understand the project’s vision, and stay updated on new features.

## What is Proxy Chain Router?

**Proxy Chain Router** is a [TypeScript](https://www.typescriptlang.org/) library (and optional Docker image) that:
- Provides **ephemeral proxy management** using `proxy-chain`.
- Offers **advanced routing** rules (domain-based, geo-based, or custom logic).
- Manages **concurrency limits**, **failover**, and **load balancing** across multiple upstream proxies.
- Works with **any** HTTP/HTTPS client or headless browser (Playwright, Puppeteer, Selenium, etc.).

## Why Use It?

- **Framework-Agnostic**: No Puppeteer lock-in. Works with any tool that can use a proxy.  
- **Easier Proxy Orchestration**: Central place to define concurrency limits, domain routing, header stripping, etc.  
- **Scalable**: Official Docker image lets you run the router as a microservice, plugging into any containerized scraping pipeline.  
- **Customizable**: Hooks and configuration options for advanced use cases (geolocation, failover, caching, etc.).

## Table of Contents

1. [Project Proposal & Vision](./Project-Proposal-&-Vision)  
   Learn about why **Proxy Chain Router** was created, the initial proposal, and long-term goals.

2. [Features & Roadmap](./Features-&-Roadmap)  
   A breakdown of current features, planned updates, and community suggestions.

3. [Usage Guides - TODO](./Usage-Guides)  
   - **[Using as a Library](./Usage-Guides#using-as-a-library)**: Step-by-step examples on installing and integrating in your Node.js app.  
   - **[Docker Usage](./Usage-Guides#docker-usage)**: How to run **Proxy Chain Router** in a Docker container, with environment variables or mounted config files.  
   - **[Advanced Configuration](./Usage-Guides#advanced-configuration)**: Set up domain-based routing, concurrency, failover, and more.

4. [API Reference - TODO](./API-Reference)  
   Detailed docs for functions, classes, and types.

5. [Changelog](./Changelog)  
   Track changes, fixes, and new features per release.

6. [FAQ / Troubleshooting - TODO](./FAQ--Troubleshooting)  
   Common issues, tips, and solutions.

## Get Involved

We encourage contributions of all kinds! Check out our [Features & Roadmap](./Features-&-Roadmap) page to see what’s planned or propose your own ideas. Feel free to open issues, submit PRs, or ask questions in the repository’s Discussions/Issues tab.