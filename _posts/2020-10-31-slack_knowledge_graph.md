---
layout: post
image: /images/articles/defaultbk.png
title: Slack Knowledge Graph
resume: Pruebas de consultas sobre grafo de slack.
---

```
MATCH (u:User)-[:POSTED]->(m:Message)<-[:TO_MESSAGE]-(r:Reaction)<-[:REACTED]-(u2:User)
RETURN u.name AS name, count(r) AS reactions,
       count(distinct u2) as reacters
ORDER BY reacters DESC
LIMIT 10
```

# todos los mensajes con mas reacciones del tipo "heart"

MATCH (m:Message)-[:TO_MESSAGE]-(r:Reaction)-[type:REACTION_TYPE]-(e:Emoji)
WHERE e.name = 'heart'
RETURN m,count(r) as reactions
ORDER BY reactions DESC
LIMIT 10

# Mensajes enviados por Masoero para ver que msg fue el que mas reacciones tuvo

MATCH (u:User)-[:POSTED]->(m:Message)<-[:TO_MESSAGE]-(r:Reaction)<-[:REACTED]-(u2:User)
WHERE u.last_name='Masoero'
RETURN m.text, count(r) AS reactions
ORDER BY reactions DESC
LIMIT 10

# Los mensajes mas populares en el channel "general"

MATCH (u:User)-[:POSTED]-(m:Message)-[:TO_MESSAGE]-(r:Reaction)-[type:REACTION_TYPE]-(e:Emoji)
WHERE exists((m)-[:IN_CHANNEL]->(:Channel {name: 'general'}))
RETURN m,count(r) as reactions, u
ORDER BY reactions DESC
LIMIT 50

