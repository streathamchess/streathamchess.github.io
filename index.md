---
title: Welcome
layout: default
heading: "Streatham & Brixton Chess Club"
seo_title: "Streatham & Brixton Chess Club - Free Chess in South London"
description: "Free, friendly chess every Tuesday 4.30-7.30pm at Streatham Library, SW16. All ages and abilities, no membership needed. League chess across London too."
---

<div class="hidden-xs">
{% include image.html url="/assets/chessart/soldier.jpg" description="Jean Metzinger, Soldat jouant aux échecs (Soldier at a Game of Chess)" %}
</div>

{% include tuesday.html %}

<!-- Upcoming event announcement (remove after 15 December 2026) -->
<div class="event-banner" role="region" aria-label="Upcoming club event">
<a href="/2026/12/04/christmas-blitz-2026.html"><img src="/assets/image_uploads/christmas-blitz-2026.jpg" alt="Artistic impression of a festive evening chess table with mince pies and mulled wine"></a>
<p class="event-kicker">Upcoming event &middot; Chess at the Café</p>
<p class="event-title"><a href="/2026/12/04/christmas-blitz-2026.html">Christmas Blitz &mdash; Tuesday 15 December</a></p>
<p class="event-meta">7.30pm prompt at St Thomas&rsquo; Café (SW2 4XW). Seven rounds of ECF-rated blitz, mince pies and mulled wine (£3 members, £5 guests). Plus a free rated standardplay game on Tuesday 8 December.</p>
<a class="btn btn-primary" href="/2026/12/04/christmas-blitz-2026.html">Full details &amp; how to enter</a>
</div>

<div class="visible-xs">
{% include image.html url="/assets/chessart/soldier.jpg" description="Jean Metzinger, Soldat jouant aux échecs (Soldier at a Game of Chess)" %}
</div>

You’ve arrived at Streatham & Brixton Chess Club’s website.
We hope you’ll take a few moments to find out more about us – we’re a lively chess club
with a fast-growing membership and we provide opportunities for chess players of all
abilities.

We’re keen to attract new players of all kinds: experienced players who are looking for serious competitive chess,
casual players who want to play friendly social chess, and newcomers to the game who want
to develop their chess skills.

We offer one of the best-value membership packages in London with a special reduced rate
for the first year of membership. If all you want is to play ungraded games of friendly
chess, you won't have to pay anything at all.

So read on to learn a little more [about us](/about/index.html), [where we play](/about/venues.html) and [how to join](/join.html). Feel free to drop by at one our Tuesday sessions at [Streatham Library](/about/venues.html#streatham-library), or [get in touch](contact.html) for more information on the club.
<!--br>
<b>Please note that this website is currently being updated and some of the information may no longer be correct.</b--> 

    
<style>
    #latestarticles {
        color: #333;
        background-color: #eef3f7;
        border-left: 5px solid #428bca;
        padding: 10px 15px 2px 15px;
        margin-top: 20px;
        overflow: hidden; /* sit beside the floated picture instead of running under it */
    }
    #latestarticles h2 { margin-top: 0; }
    #latestarticles li p:empty { display: none; }
   
   
</style>
<div id="latestarticles">

<h2>Latest news</h2>

<ul>
{% for post in site.posts limit:3 %}

    <li>
    	<h4><a href="{{ post.url }}">{{ post.title }}</a>  &nbsp; <small>{{ post.date | date_to_long_string }}</small></h4>
    	<p>
    		{{ post.description }}
    	</p>
    	<p>

    	</p>
    </li>

{% endfor %}
</ul>

<p><a href="/noticeboard/">More news and games</a></p>
 </div>
