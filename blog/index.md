---
layout: default
title: Patio Reviews
permalink: /blog/
---

<div class="blog-title">
    <h1>🍺 Patio Reviews</h1>
    <p>A collection of fun reviews of favorite bar patios around the region</p>
</div>

<div class="posts-grid">
    {% for post in site.posts %}
    <div class="post-card">
        <div class="post-card-image">
            {% if post.emoji %}{{ post.emoji }}{% else %}🍺{% endif %}
        </div>
        <div class="post-card-content">
            <h3 class="post-card-title">{{ post.title }}</h3>
            <div class="post-card-meta">
                📍 {{ post.location }} | 📅 {{ post.date | date: "%B %d, %Y" }}
            </div>
            <p class="post-card-excerpt">{{ post.excerpt | strip_html | truncatewords: 20 }}</p>
            <a href="{{ post.url | relative_url }}" class="post-card-link">Read Review →</a>
        </div>
    </div>
    {% endfor %}
</div>
