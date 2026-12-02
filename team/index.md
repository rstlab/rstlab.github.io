---
title: Team
nav:
  order: 3
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

{% include list.html data="members" component="portrait" filter="role == 'principal-investigator'" %}

{% include section.html %}

## 第 3 代（2025-2027）

{% include list.html data="members" component="portrait" filter="gen == 3" %}

{% include section.html %}

## 第 2 代（2023-2025）

{% include list.html data="members" component="portrait" filter="gen == 2" %}

{% include section.html %}

## 第 1 代（2022-2023）

{% include list.html data="members" component="portrait" filter="gen == 1" %}
