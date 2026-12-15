---
layout: page
title: Portfolio
description: Team Standard Deviation’s current BIOBUZZ engineering portfolio and last season’s DECODE portfolio.
permalink: /portfolio/
---

<div class="py-6">
  <section class="mb-12" aria-labelledby="biobuzz">
    <h2 id="biobuzz" class="scroll-mt-24 text-3xl md:text-4xl font-bold text-[var(--color-text)] mb-4">2026–2027 BIOBUZZ Portfolio</h2>
    <p class="text-[var(--color-text-muted)]">Explore our game strategy, robot design, software, and community outreach for the current FIRST Tech Challenge season.</p>

    <div class="flex flex-col sm:flex-row gap-3 mt-6 mb-6">
      <a href="{{ site.data.portfolios.biobuzz.pdf | relative_url }}"
         target="_blank"
         rel="noopener noreferrer"
         class="inline-flex items-center justify-center px-6 py-2.5 bg-[var(--color-accent)] hover:bg-[var(--color-accent-dark)] text-white font-medium rounded-sm transition-colors focus-visible:ring-2 focus-visible:ring-[var(--color-accent)]">
        Open BIOBUZZ PDF
      </a>
      <a href="{{ site.data.portfolios.biobuzz.pdf | relative_url }}"
         download
         class="inline-flex items-center justify-center px-6 py-2.5 border border-[var(--color-border-strong)] text-[var(--color-text-muted)] hover:text-[var(--color-accent)] hover:border-[var(--color-accent)] font-medium rounded-sm transition-colors focus-visible:ring-2 focus-visible:ring-[var(--color-accent)]">
        Download BIOBUZZ PDF
      </a>
      <a href="#decode"
         class="inline-flex items-center justify-center px-6 py-2.5 text-[var(--color-text-muted)] underline hover:text-[var(--color-accent)] focus-visible:ring-2 focus-visible:ring-[var(--color-accent)]">
        Jump to DECODE Portfolio
      </a>
    </div>

    <a href="{{ site.data.portfolios.biobuzz.pdf | relative_url }}"
       target="_blank"
       rel="noopener noreferrer"
       aria-label="Open the BIOBUZZ engineering portfolio PDF"
       class="block sm:hidden rounded-sm overflow-hidden border border-[var(--color-border)] focus-visible:ring-2 focus-visible:ring-[var(--color-accent)]">
      <img src="{{ '/assets/images/engineering-portfolio-2026-2027-biobuzz-cover.png' | relative_url }}"
           width="723" height="935" loading="lazy"
           class="w-full h-auto"
           alt="BIOBUZZ portfolio cover with a CAD drawing of Team 20037's robot">
    </a>
    <div class="hidden sm:block rounded-sm overflow-hidden shadow-lg border border-[var(--color-border-strong)] dark:border-[var(--color-border)]" style="height: min(75vh, 800px);">
      <iframe
        src="{{ site.data.portfolios.biobuzz.pdf | relative_url }}"
        class="w-full h-full"
        title="FTC Team 20037 BIOBUZZ Engineering Portfolio, 2026–2027"
        loading="lazy">
      </iframe>
    </div>
  </section>

  <!-- What's Inside -->
  <section class="mb-12 bg-[var(--color-surface-elevated)] dark:bg-[var(--color-surface)] rounded-sm p-8 border border-[var(--color-border)] dark:border-[var(--color-border-strong)]">
    <p class="text-sm font-semibold text-[var(--color-accent)] dark:text-[var(--color-accent-light)] uppercase tracking-wider mb-2">Contents</p>
    <h2 class="text-2xl font-bold text-[var(--color-text)] mb-6">What's Inside</h2>

    <div class="grid md:grid-cols-2 gap-4">
      <div class="bg-[var(--color-surface)] rounded-sm p-5 border border-[var(--color-border)] dark:border-[var(--color-border-strong)] hover:border-[var(--color-accent)] transition-colors">
        <svg class="h-6 w-6 text-[var(--color-accent)] mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
        <h3 class="font-semibold text-[var(--color-text)] mb-1">Game Strategy</h3>
        <p class="text-sm text-[var(--color-text-muted)]">Scoring goals and the design choices behind them.</p>
      </div>

      <div class="bg-[var(--color-surface)] rounded-sm p-5 border border-[var(--color-border)] dark:border-[var(--color-border-strong)] hover:border-[var(--color-accent)] transition-colors">
        <svg class="h-6 w-6 text-[var(--color-accent)] mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"/></svg>
        <h3 class="font-semibold text-[var(--color-text)] mb-1">Robot Design</h3>
        <p class="text-sm text-[var(--color-text-muted)]">CAD and design iterations for the intake, launcher, and flower-scoring mechanism.</p>
      </div>

      <div class="bg-[var(--color-surface)] rounded-lg p-5 border border-[var(--color-border)] hover:border-[var(--color-accent)] transition-colors">
        <svg class="h-6 w-6 text-[var(--color-accent)] mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
        <h3 class="font-semibold text-[var(--color-text)] mb-1">Outreach & Community</h3>
        <p class="text-sm text-[var(--color-text-muted)]">Community demos, theater projects, and engineering partnerships.</p>
      </div>

      <div class="bg-[var(--color-surface)] rounded-lg p-5 border border-[var(--color-border)] hover:border-[var(--color-accent)] transition-colors">
        <svg class="h-6 w-6 text-[var(--color-accent)] mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"/></svg>
        <h3 class="font-semibold text-[var(--color-text)] mb-1">Software and Controls</h3>
        <p class="text-sm text-[var(--color-text-muted)]">Vision-assisted aiming, driver macros, and control logic.</p>
      </div>
    </div>
  </section>

  <section class="mb-12 bg-[var(--color-surface-elevated)] rounded-sm p-8 border border-[var(--color-border)]" aria-labelledby="decode">
    <h2 id="decode" class="scroll-mt-24 text-2xl font-bold text-[var(--color-text)] mb-4">2025–2026 DECODE Portfolio</h2>
    <p class="text-[var(--color-text-muted)] mb-6">Our previous season’s portfolio documents the design of Something II, community outreach, and team development.</p>
    <div class="flex flex-col sm:flex-row gap-3">
      <a href="{{ site.data.portfolios.decode.pdf | relative_url }}"
         target="_blank"
         rel="noopener noreferrer"
         class="inline-flex items-center justify-center px-6 py-2.5 bg-[var(--color-accent)] hover:bg-[var(--color-accent-dark)] text-white font-medium rounded-sm transition-colors focus-visible:ring-2 focus-visible:ring-[var(--color-accent)]">
        Open DECODE PDF
      </a>
      <a href="{{ site.data.portfolios.decode.pdf | relative_url }}"
         download
         class="inline-flex items-center justify-center px-6 py-2.5 border border-[var(--color-border-strong)] text-[var(--color-text-muted)] hover:text-[var(--color-accent)] hover:border-[var(--color-accent)] font-medium rounded-sm transition-colors focus-visible:ring-2 focus-visible:ring-[var(--color-accent)]">
        Download DECODE PDF
      </a>
    </div>
  </section>

  <!-- Contact CTA -->
  <section class="text-center bg-[var(--color-surface-elevated)] rounded-lg p-8 border border-[var(--color-border)] hover:border-[var(--color-accent)] transition-colors">
    <h2 class="text-2xl font-bold text-[var(--color-text)] mb-4">Have questions?</h2>
    <p class="text-[var(--color-text-muted)] mb-6">Want to learn more about Team Standard Deviation?</p>
    <a href="{{ '/contact/' | relative_url }}" class="inline-flex items-center px-6 py-2.5 bg-[var(--color-accent)] hover:bg-[var(--color-accent-dark)] text-white font-medium rounded-sm transition-colors focus-visible:ring-2 focus-visible:ring-[var(--color-accent)]">
      Get in Touch
    </a>
  </section>
</div>
