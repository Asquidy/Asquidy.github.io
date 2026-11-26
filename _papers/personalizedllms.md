---
layout: default
title: "The Value of Personalization in Large Language Model Responses"
abstract: "We measure the benefits of matching large language model (LLM) responses to users and prompts. To do so, we estimate user preferences and use them to evaluate routing strategies. Against always serving the single model with the highest average utility, a router using both the prompt and the user's preferences attains a 65% predicted win rate, versus 54% for a router using the prompt alone, so most of the gain comes from knowing the user. These routers choose among already-generated responses; picking a model before generation performs worse, since it requires predicting each model's response. Steering the baseline model by stating a user's preferences in its prompt performs about as well as personalized routing, and combining routing with steering performs even better. The router that knows the user achieves these gains while selecting models with lower average benchmark scores. Because users have heterogeneous preferences over responses, routing across diverse models creates value that benchmark rankings miss."
category: research
journal: "Working paper."
link: "/assets/personalizedllms.pdf"
coauthors: with <a href="https://www.bu.edu/cds-faculty/profile/yan-stella-si/">Yan (Stella) Si</a> and <a href="https://people.bu.edu/zg/">Giorgos Zervas</a>
js: "toggleMe('personalizedllms'); return false;"
js_abbrev: 'personalizedllms'
order: -2026.4
trueyear: 2026
published: "0"
---
