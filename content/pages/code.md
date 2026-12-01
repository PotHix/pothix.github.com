+++
path = "/code/"
title = "Code"
description = "Software PotHix built for a living, like Todoist's API and Locaweb's Cloud Server PRO, and the games he made on the side."
template = "code.html"
aliases = [
  "mywork.html",
  "coding",
]

[taxonomies]
tags = [
  "english",
]

[[extra.work]]
label = "Todoist Inc · since 2017"
title = "Todoist"
subtitle = "The to-do list app used by millions"
image = "/images/code/todoist.jpg"
facts = [
  "Python",
  "Public API",
  "~2,000 req/s",
]
links = [
  { name = "Visit Todoist", url = "https://www.todoist.com" },
  { name = "API docs", url = "https://developer.todoist.com" },
]
description = """
I've used Todoist since 2007, the year I started programming professionally,
and joined Todoist Inc ten years later to take care of its API and integrations.
I'm still the go-to person for anything API-related, and the API now handles
about 2,000 requests per second.

- Led a team of three senior backend engineers from 2023 to 2025 and shipped
  Todoist API v1, which merged the Sync and REST APIs into one with 100+
  endpoints
- Moved filters from the apps to the server: parsing the filter text into an
  AST and querying multiple databases to return what the apps compute locally
- Moved the REST API from a Go microservice into the main Python app with no
  user impact, then retired the Go service
- Made builds ~30% faster with images half the size, and CI 3x faster
- Built and maintained integrations with IFTTT, Zapier, Slack and Google
  Assistant
"""

[[extra.work]]
label = "Todoist Inc · beta"
title = "Todoist Automations"
subtitle = "Automate your team's routine work"
image = "/images/code/todoist-automations.jpg"
facts = [
  "AI agents",
  "Integrations",
]
links = [
  { name = "Try Automations", url = "https://www.todoist.com/automations" },
]
description = """
Describe a routine to the chat in Todoist, or to Claude or ChatGPT, and Todoist
Automations turns it into a fixed set of steps that run on their own across
your team's apps, like Gmail, Google Sheets, HubSpot and Todoist. AI builds the
workflow once. After that, every run follows the same steps, and the whole team
can see what ran.

It's the newest thing I work on at Todoist Inc.
"""

[[extra.work]]
label = "Todoist Inc · since 2017"
title = "Twist"
subtitle = "Organized work communication for flexible teams"
image = "/images/code/twist.jpg"
facts = [
  "Public API",
  "OAuth",
  "Integrations",
]
links = [
  { name = "Visit Twist", url = "https://twist.com" },
  { name = "API docs", url = "https://developer.twist.com" },
]
description = """
Twist is the messaging app for teams who'd rather focus on their work than keep
up with an endless real-time chat. I joined Todoist Inc a few weeks before it
launched to take care of its API, OAuth platform and integrations, and later
worked on its backend features too.
"""

[[extra.work]]
label = "Intervac · since 2015"
title = "Intervac"
subtitle = "The original home exchange service"
image = "/images/code/intervac.jpg"
facts = [
  "Main developer",
  "Freelance",
  "Ruby on Rails",
]
links = [
  { name = "Visit Intervac", url = "https://www.intervac-homeexchange.com" },
]
description = """
Since 1953, Intervac has helped families, singles and retirees swap homes for
their holidays, with national representatives around the world.

The company runs entirely on freelancers, and since 2015 I've been the main
developer tying it all together: fixing bugs, maintaining the infrastructure
and adding new features, from the jQuery frontend to the Rails and PostgreSQL
backend. Along the way, the app moved from MongoDB to PostgreSQL, from Rails 3
to Rails 8, and from Linode to Heroku.
"""

[[extra.work]]
label = "Locaweb · 2015–2017"
title = "Mesos platform"
subtitle = "Ship and scale apps across Locaweb's datacenter"
image = "/images/code/mesos.jpg"
facts = [
  "Tech lead",
  "Mesos & Marathon",
  "Docker",
]
links = [
  { name = "Watch the talk", url = "https://www.youtube.com/watch?v=t2olaBrgR9A" },
]
description = """
At the end of 2015, I proposed a new team at Locaweb to build internal tools
that made the whole product engineering team more productive, and I led it as
tech lead.

Our main project was a platform on Apache Mesos and Marathon that let
developers ship and scale their apps on their own, running them as Docker
containers across the company's datacenter. We also took ownership of the
internal tools that ~100 developers depended on, and wrote what we needed in
Elixir, Ruby and Go. Along the way, I gave four talks about Mesos (in pt-BR).
"""

[[extra.work]]
label = "Locaweb · 2010–2013"
title = "Cloud Server PRO"
subtitle = "Windows and Linux cloud servers in Brazil"
image = "/images/code/cloudserverpro.jpg"
facts = [
  "Ruby on Rails",
  "Xen",
  "Cloud provisioning",
]
links = [
  { name = "Archived product page", url = "https://web.archive.org/web/20170105052820/http://www.locaweb.com.br/cloud/cloud-server-pro/" },
]
description = """
I joined Locaweb in 2010 as one of the main developers of Cloud Server PRO,
while it was still in private beta, and kept working on it until the end of
2013.

It was mostly a Ruby on Rails application. It ran the state machine that
provisioned virtual machines on the Xen hypervisor, and configured the
infrastructure around them: DHCP servers, firewalls and software-defined
networks. I added multi-pool and multi-network provisioning, upgraded it from
Rails 2.2 to 3 and Ruby 1.8 to 1.9, and maintained our Python patch to Xen's
networking.
"""

[[extra.projects]]
title = "Awesome Dactyl"
image = "/images/code/awesome-dactyl.jpg"
details = "2020 · Curated list"
links = [
  { name = "Browse the list", url = "https://github.com/PotHix/awesome-dactyl" },
  { name = "My build", url = "/series/dactyl" },
]
description = """
My passion for custom mechanical keyboards turned into a curated list of
Dactyl-like keyboards: split, concave and ergonomic. I started it in 2020,
while building my own Dactyl-cc (pictured), and with 170+ stars it's now my
most popular repo.
"""

[[extra.projects]]
title = "Skeleton Jigsaw"
image = "/images/code/skeleton-jigsaw.png"
details = "HTML5 · ImpactJS"
links = [
  { name = "Play", url = "https://plaev.github.io/skeleton-jigsaw/" },
  { name = "Source", url = "https://github.com/Plaev/skeleton-jigsaw" },
]
description = """
A platformer about a cursed soldier turned into a pile of bones, hunting
jigsaw pieces to rebuild his memories. It started as a prototype and became our
first platformer at [Plaev](https://plaev.github.io).
"""

[[extra.projects]]
title = "RECONQUEST"
image = "/images/code/reconquest.jpg"
details = "2011 · JavaScript · Akihabara"
links = [
  { name = "Play", url = "https://pothix.com/RECONQUEST/" },
  { name = "Source", url = "https://github.com/PotHix/RECONQUEST" },
]
description = """
Our Global Game Jam 2011 entry, made in a weekend with three friends. Melting
glaciers wake an ancient Ice Titan, who sets out to take the planet back from
humanity.
"""

[[extra.projects]]
title = "Jogando e aprendendo"
image = "/images/code/jogando-e-aprendendo.png"
details = "2011 · JavaScript · Akihabara"
links = [
  { name = "Play", url = "https://pothix.com/jogando_e_aprendendo/" },
  { name = "Source", url = "https://github.com/PotHix/jogando_e_aprendendo" },
]
description = """
A game to help children practice their elementary school subjects, made for a
university project. In Portuguese.
"""

[[extra.projects]]
title = "Robotz Warehouse"
image = "/images/code/robotz-warehouse.jpg"
details = "2009 · C++ · Allegro"
links = [
  { name = "Source", url = "https://github.com/PotHix/RobotzWarehouse" },
]
description = """
It's game jam code, so... it's bad code, but we took second place at the Itaú
Cultural Game Jam.
"""
+++

I've been writing code professionally since 2007. Some of it I did for a
living, and some just because I love making things.
