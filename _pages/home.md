---
title: "UNSAT - Home"
layout: homelay
excerpt: "UNSAT at Hunan University."
sitemap: false
permalink: /
---

<h4>Research Theme</h4>

<p><font size=4>"UNSAT" stands for the two key aspects of our research endeavor: one for physics and mechanics of UNSATurated porous media; another for UNderground Space Advanced Technologies. </font></p>
<p><font size=4>This group is directed by Prof. Chao Zhang in the Department of Civil Engineering at Hunan University. We are part of the Center for Underground Space Advanced Technologies directed by Prof. Renpeng Chen. </font></p>

<font size=4>Our current research at Hunan University encompasses the following interconnected areas:</font>
<ul>
    <li><font size=4>Phase Equilibrium and Transition in Porous Media</font></li>
    <li><font size=4>AI for Testing and Modelling of Unsaturated Soils</font></li>
    <li><font size=4>Soil - Shield Machine Interaction and Its Intelligent Control</font></li>
    <li><font size=4>Advanced Testing and Resilience for Underground Structures</font></li>
</ul>

<hr />

<h4 id="recent" style="scroll-margin-top:75px">Recent News</h4>

<!-- 自动读取 _posts 文件夹中 category: news 的新闻，并按日期自动排序 -->
{% assign pinned_news = site.categories.news | where: "pinned", true %}
{% assign other_news = site.categories.news | where_exp: "item", "item.pinned != true" %}
{% assign recent_news = pinned_news | concat: other_news %}
{% for post in recent_news %}
<p>
    <font size=4>
        {% if post.quick_news %}
            {{ post.news_prefix }} "<a href="{{ post.external_url }}">{{ post.title }}</a>" by {{ post.journal }}. -{{ post.date | date: "%m/%Y" }}
        {% else %}
            <a href="{{ post.url | relative_url }}">{{ post.display_title | default: post.title }}</a>
            <br>
            {% if post.display_title %}{{ post.excerpt }}{% else %}{{ post.excerpt | strip_html }}{% endif %} -{{ post.date | date: "%m/%Y" }}
        {% endif %}
    </font>
</p>
{% endfor %}

<!-- 以下为原首页中的六条静态新闻 -->
<p><font size=4> Congratulations to Lijun, Shaojie, and Lingyun for accepting a paper titled "<a href="https://www.sciencedirect.com/science/article/pii/S0017931023010591">Physical origin of adsorption heat and its significance in the isotherm equation.</a>" by International Journal of Heat and Mass Transfer. -11/2023</font></p>
<p><font size=4> Congratulations to Ningning and Shaojie for accepting a paper titled "<a href="https://www.sciencedirect.com/science/article/pii/S0927775723009354#:~:text=It%20is%20demonstrated%20that%20freezing,for%20freezing%20instead%20of%20capillarity">Physical Origins of Freezing and Melting Temperature Depressions of Water in Millimeter-Sized Pores.</a>" by Colloids and Surfaces A: Physicochemical and Engineering Aspects. -06/2023</font></p>
<p><font size=4> Prof. Zhang, Zhengan, Zhixiong, Yangkai, Ziheng, Jiaxing and Yuhao attended the <a href="https://jres2023.xhby.net/fz/hydt/202303/t20230306_7853945.shtml">National Highway Tunnel Academic Annual Conference</a>. -03/2023</font></p>
<p><font size=4> Congratulations to Lingyun and Shaojie for accepting a paper titled "<a href="https://ascelibrary.org/doi/abs/10.1061/JGGEFK.GTENG-11388">A Soil Hydraulic Conductivity Equation Incorporating Adsorption and Capillarity.</a>" by JGGE. -03/2023</font></p>
<p><font size=4> Congratulations to Yuhao and Minxiang for accepting a paper titled "<a href="https://link.springer.com/article/10.1007/s11440-023-01859-8">Significance and formulation of ground loss in tunneling-induced settlement prediction: a data-driven study.</a>" by Acta Geotechnica. -02/2023</font></p>
<p><font size=4> Congratulations to Zhixiong and Ningning for accepting a paper titled "<a href="https://www.sciencedirect.com/science/article/pii/S0886779823000810#:~:text=The%20proposed%20paradigm%20is%20implemented,state%20to%20the%20reverse%20one">A paradigm for seismic resilience assessment of subway system.</a>" by TUST. -02/2023</font></p>

<hr />

<script type='text/javascript' id='mapmyvisitors' src='https://mapmyvisitors.com/map.js?cl=ffffff&w=a&t=tt&d=rV_FSnvRFb-I-PNYfxZUtI5UHqNNZVKwqMqIWwWh5Uo'></script>
