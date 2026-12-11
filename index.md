---
---
header: images/background.jpg
header-dark: false
header-big: false

<div class="home-hero">
  <div class="home-hero-copy">
    <p class="home-eyebrow">Penn State · Intelligent Systems Laboratory</p>
    <h1>Intelligent control for complex systems</h1>
    <p class="home-hero-lead">
      We develop control theory and artificial intelligence for safer, more flexible,
      and more efficient manufacturing and connected systems.
    </p>
    <div class="home-actions">
      <a class="home-button home-button-primary" href="{{ '/research/' | relative_url }}">
        Explore our research
        <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
      </a>
      <a class="home-button home-button-secondary" href="{{ '/team/' | relative_url }}">
        Meet the team
      </a>
    </div>
  </div>
  <div class="home-hero-media">
    <img src="{{ '/images/p1.png' | relative_url }}" alt="Research areas in control, automation, and artificial intelligence">
  </div>
</div>

<div class="home-section home-research">
  <div class="home-section-heading">
    <div>
      <p class="home-eyebrow">What we study</p>
      <h2>Research at the intersection</h2>
    </div>
    <a href="{{ '/research/' | relative_url }}">View publications <i class="fa-solid fa-arrow-right" aria-hidden="true"></i></a>
  </div>

  <div class="home-card-grid">
    <article class="home-card">
      <div class="home-card-icon"><i class="fa-solid fa-gears" aria-hidden="true"></i></div>
      <h3>Complex systems</h3>
      <p>Modeling and analyzing dynamic, connected systems under uncertainty and changing conditions.</p>
    </article>
    <article class="home-card">
      <div class="home-card-icon"><i class="fa-solid fa-sliders" aria-hidden="true"></i></div>
      <h3>Control &amp; automation</h3>
      <p>Building resilient control architectures for industrial automation and autonomous operations.</p>
    </article>
    <article class="home-card">
      <div class="home-card-icon"><i class="fa-solid fa-brain" aria-hidden="true"></i></div>
      <h3>Artificial intelligence</h3>
      <p>Applying learning, optimization, and intelligent agents to improve real-world system decisions.</p>
    </article>
  </div>
</div>

<div class="home-section home-highlight">
  <div class="home-highlight-media">
    <img src="{{ '/images/project.png' | relative_url }}" alt="Connected smart manufacturing system">
  </div>
  <div class="home-highlight-copy">
    <p class="home-eyebrow">Featured work</p>
    <h2>Smarter manufacturing systems</h2>
    <p>
      Our projects combine digital twins, distributed intelligence, robotics, and
      process-aware control to make manufacturing systems more adaptive and resilient.
    </p>
    <a class="home-button home-button-secondary" href="{{ '/projects/' | relative_url }}">
      Browse projects
      <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
    </a>
  </div>
</div>

<div class="home-section home-news">
  <div class="home-section-heading">
    <div>
      <p class="home-eyebrow">Latest from the lab</p>
      <h2>News &amp; updates</h2>
    </div>
    <a href="{{ '/news/' | relative_url }}">View all news <i class="fa-solid fa-arrow-right" aria-hidden="true"></i></a>
  </div>

  <div class="home-news-grid">
    {% assign latest_posts = site.posts | sort: "date" | reverse | slice: 0, 3 %}
    {% for post in latest_posts %}
      <article class="home-news-card">
        {% if post.image %}
          <a class="home-news-image" href="{{ post.url | relative_url }}">
            <img src="{{ post.image | relative_url }}" alt="{{ post.title }}" loading="lazy">
          </a>
        {% endif %}
        <div class="home-news-text">
          <p>{{ post.date | date: "%B %-d, %Y" }}</p>
          <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
        </div>
      </article>
    {% endfor %}
  </div>
</div>

<div class="home-opening">
  <div>
    <p class="home-eyebrow">Join us</p>
    <h2>Help build the next generation of intelligent systems</h2>
  </div>
  <a class="home-button home-button-light" href="{{ '/contact/' | relative_url }}">
    Explore opportunities
    <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
  </a>
</div>
