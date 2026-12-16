---
layout: default
title: People
---

<div class="container py-4">
    <h1 class="mb-4 display-5 fw-bold">Utah NLP People</h1>

    <div class="row people-split">
        <section class="col-12 col-lg-6 mb-5">
            <h2 class="border-bottom pb-2 mb-4">Faculty</h2>
            {% make_people who:faculty %}
        </section>

        {% if site.data.people.postdocs.size > 0 %}
            <section class="col-12 col-lg-6 mb-5">
                <h2 class="border-bottom pb-2 mb-4">Postdoctoral Researchers</h2>
                {% make_people who:postdocs degree:Postdoctoral %}
            </section>
        {% endif %}
    </div>

    <section class="mb-5">
        <h2 class="border-bottom pb-2 mb-4">Doctoral Students</h2>
        {% make_people who:doctoral degree:PhD %}
    </section>

    {% if site.data.people.masters.size > 0 %}
        <section class="mb-5">
            <h2 class="border-bottom pb-2 mb-4">Master's Students</h2>
            {% make_people who:masters degree:MS %}
        </section>
    {% endif %}

    {% if site.data.people.undergraduates.size > 0 %}
        <section class="mb-5">
            <h2 class="border-bottom pb-2 mb-4">Undergraduate Students</h2>
            {% make_people who:undergraduates %}
        </section>
    {% endif %}

    <section class="mb-5">
        <h2 class="border-bottom pb-2 mb-4">Former Members</h2>
        {% make_people who:alumni %}
    </section>
</div>
