---
name: negative-unrelated-request
description: Unrelated Python coding prompt must NOT trigger any Leadsales skill.
tags: [negative, trigger-precision]
runs: 2
max_turns: 4
allowed_tools: [Skill]
---

Escribe una función corta en Python llamada `total_con_iva` que reciba una lista de precios numéricos y devuelva el total con 16% de IVA redondeado a 2 decimales.
