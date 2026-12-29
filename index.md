---
layout: default
title: Home | Xi Sun
display_title: SUN, Xi
description: Researcher · Decoder · Narrator
nav_key: home
---

<section class="home-hero">
  <div class="home-copy">
    <h2>Welcome</h2>

    <p>Xi is a Financial Economist working on information and institutional dynamics, currently serving as a Research Affiliate at <a href="https://www.ceibs.edu/">China Europe International Business School</a> and visiting <a href="https://ceas.stanford.edu/people/xi-sun">Stanford University</a>.</p>
    
    <p>She is interested in how individuals and organizations process policy information and make decisions, and how their interactions shape the emergence and evolution of markets, institutions, and societies.</p>
  </div>

  <aside class="home-photo">
    <img src="images/home-portrait-2026.jpg" alt="Portrait of Xi Sun">
  </aside>
</section>

<section class="home-news">
  <h2>News</h2>

  <ul class="home-news-list">
    <li class="home-news-item" data-news-date="2027-01-09">
      <span class="home-news-date">January 2027</span>
      <span>🎤 <span data-news-future="I will present" data-news-past="I presented">I will present</span> at Asian PolMeth 2027 at HKU.</span>
    </li>
    <li class="home-news-item" data-news-date="2026-12-27">
      <span class="home-news-date">December 2026</span>
      <div class="home-news-updates">
        <span>🎤 I presented at <a href="https://fba.um.edu.mo/ciffp2026/">CIFFP 2026</a>, <a href="https://sof.sufe.edu.cn/36/1d/c7770a275997/page.htm">SUFE</a>, UIBE, and PKU.</span>
        <span>🏆 <i>Industrial Policy via the IPO Market</i> won one of three <a href="https://www.nse.pku.edu.cn/zxdt/c98f15b9e4c84374a3813befd2018648.htm">Outstanding Paper Awards</a> at PKU.</span>
      </div>
    </li>
    <li class="home-news-item" data-news-date="2026-10-01">
      <span class="home-news-date">October 2026</span>
      <span>📝 <a href="https://www.nber.org/papers/w35889"><i>Industrial Policy via the IPO Market</i></a> is now available as NBER Working Paper.</span>
    </li>
    <li class="home-news-item" data-news-date="2026-05-01">
      <span class="home-news-date">May 2026</span>
      <span>🚀 Shared <a href="https://github.com/xisun0/SpotPaper"><code>SpotPaper</code></a>, an agent skill for dataviz-ready paper briefs.</span>
    </li>
    <li class="home-news-item" data-news-date="2026-04-01">
      <span class="home-news-date">April 2026</span>
      <span>🏛️ Began my visit to the <a href="https://ceas.stanford.edu/">Center for East Asian Studies</a> at Stanford University.</span>
    </li>
    <li class="home-news-item" data-news-date="2026-04-01">
      <span class="home-news-date">April 2026</span>
      <span>🚀 First release of <a href="https://github.com/xisun0/CotVis"><code>codex-speak</code></a>, a terminal-side companion for Codex.</span>
    </li>
    <li class="home-news-item" data-news-date="2026-01-01">
      <span class="home-news-date">January 2026</span>
      <span>📝 New working paper, <a href="/research/"><i>From Rhetoric to Regime: Policy Transitions in China</i></a>.</span>
    </li>
  </ul>
</section>

<script>
(() => {
  const list = document.querySelector('.home-news-list');
  if (!list) return;
  const now = new Date();
  const today = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`;
  // Include the current month and the previous month in Latest.
  const recentStart = new Date(now.getFullYear(), now.getMonth() - 1, 1);
  const cutoff = `${recentStart.getFullYear()}-${String(recentStart.getMonth() + 1).padStart(2, '0')}-01`;
  const items = [...list.querySelectorAll('[data-news-date]')];
  const latest = items.filter(item => item.dataset.newsDate >= cutoff)
    .sort((a, b) => b.dataset.newsDate.localeCompare(a.dataset.newsDate));
  const earlier = items.filter(item => item.dataset.newsDate < cutoff)
    .sort((a, b) => b.dataset.newsDate.localeCompare(a.dataset.newsDate));
  list.replaceChildren();
  // Keep the full history in the source; display only the five newest earlier items.
  for (const [label, group] of [['Latest', latest], ['Earlier', earlier.slice(0, 5)]]) {
    if (!group.length) continue;
    const heading = document.createElement('li');
    heading.className = 'home-news-divider';
    const title = document.createElement('h3');
    title.textContent = label;
    heading.append(title);
    list.append(heading);
    group.forEach((item, index) => {
      if (label === 'Earlier') {
        item.classList.add('home-news-item--past');
        item.style.setProperty('--news-opacity', [1, 0.85, 0.70, 0.50, 0.30][index]);
      }
      const tense = item.querySelector('[data-news-past]');
      if (tense) tense.textContent = item.dataset.newsDate < today ? tense.dataset.newsPast : tense.dataset.newsFuture;
      list.append(item);
    });
  }
})();
</script>
