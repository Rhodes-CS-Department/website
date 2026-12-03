---
layout: subpage-template
title: Maymesters
description: The computer science department's two Maymesters, faculty-led summer courses abroad with no prerequisites. COMP 106, Robotics in Japan, is new for summer 2027.

# Photo galleries. Full-size files (1600px) live in assets/img/photos/, with 800px
# copies of the same name in assets/img/photos/thumbs/ for the grid.
# Click a photo to see it larger.
uk_photos:
  - file: uk-bletchley-park-group.jpg
    caption: Bletchley Park
    alt: The class in front of the mansion at Bletchley Park
  - file: uk-tnmoc-bombe.jpg
    caption: The Turing Bombe rebuild at The National Museum of Computing
    alt: Students looking at the rebuilt Turing Bombe codebreaking machine
  - file: uk-enigma-demo.jpg
    caption: An Enigma machine demonstration
    alt: Students watching a museum volunteer demonstrate an Enigma machine
  - file: uk-computing-history-keyboards.jpg
    caption: Hands-on with vintage computers at the Centre for Computing History, Cambridge
    alt: Students typing on vintage computers in a museum gallery
  - file: uk-computing-history-arcade.jpg
    caption: The retro arcade at the Centre for Computing History
    alt: Students playing classic arcade games
  - file: uk-jacquard-loom.jpg
    caption: A Jacquard loom, programmed with punched cards
    alt: A wooden Jacquard loom on display in a museum
  - file: uk-cambridge-corpus-clock.jpg
    caption: The Corpus Clock, Cambridge
    alt: Three students in front of the gold Corpus Clock in Cambridge
  - file: uk-harlaxton-group.jpg
    caption: Harlaxton Manor
    alt: The class on the lawn in front of Harlaxton Manor
  - file: uk-edinburgh-group.jpg
    caption: Edinburgh
    alt: The class in front of a castle in Edinburgh

japan_photos:
  - file: japan-robot-arm.jpg
    caption: A robot arm at the Toyota Commemorative Museum of Industry and Technology, Nagoya
    alt: A robot arm in a glass case
  - file: japan-k-computer.jpg
    caption: A rack from the K supercomputer
    alt: A rack from the K supercomputer on display behind glass
  - file: japan-teamlab.jpg
    caption: Digital art at teamLab, Tokyo
    alt: Visitors silhouetted against a large digital art projection
  - file: japan-loom.jpg
    caption: An automated loom at the Toyota Commemorative Museum, where Toyota began as a loom maker
    alt: A modern automated loom with many colored threads
  - file: japan-shibuya.jpg
    caption: Shibuya, Tokyo
    alt: Crowds crossing the street in Shibuya
  - file: japan-dotonbori.jpg
    caption: Dotonbori, Osaka
    alt: The Dotonbori sign over a busy street in Osaka
  - file: japan-kinkakuji.jpg
    caption: Kinkaku-ji, Kyoto
    alt: The golden pavilion of Kinkaku-ji across its pond
  - file: japan-yasaka-shrine.jpg
    caption: Yasaka Shrine, Kyoto
    alt: Rows of glowing paper lanterns on a shrine stage at dusk
  - file: japan-miyajima-torii.jpg
    caption: The floating torii at Miyajima
    alt: Black-and-white photo of the large torii gate standing in the water at Miyajima
---
{% include relbase.html %}

Maymesters are faculty-led summer courses abroad. The computer science department runs two,
in different years, both with no prerequisites and open to students in any major: COMP 106
in Japan, new for summer 2027, and COMP 105 in the United Kingdom.

<!-- TODO: COMP 106 return date. COMP 105: when it next runs. -->

## COMP 106: Robotics in Japan {#japan}

*Robotics in Japan* follows the development of robots from the mechanical automata of the
Edo period to today's humanoid robots. Students learn the fundamentals of mobile robotics
(sensors, obstacle avoidance, planning and navigation) and program small educational robots
in Scratch or Python. No programming experience is needed.

COMP 106 is part of the four-week Japan Maymester, *Rhodes Summer: Japanese Technology &
Media*. Students take two courses back to back: MST 288, a media studies course taught by
Dr. Ricardo Martins, then COMP 106, taught by Dr. Brian Larkins. The program is based in Tokyo, with excursions to Kyoto, Nagoya and Osaka. Planned visits
include the National Museum of Nature and Science, the Toyota Commemorative Museum of
Industry and Technology, the Chiba Institute of Technology's robotics exhibit at Tokyo
Skytree, and Miraikan.

- **When:** summer 2027. Students arrive in Tokyo on May 20.
- **Credit:** COMP 106 is 4 credits, satisfies the F6 Foundations requirement, and has no prerequisites.
- **Program cost:** $6,425.
- **February 12, 2027:** apply by this date to be considered for a need-based scholarship.
- **March 5, 2027:** final deadline to apply for all 2027 Rhodes Summer Programs.

<p><a class="btn-accent" href="https://rhodes.via-trm.com/program_brochure/38677">Program details and application <i class="bi bi-box-arrow-up-right"></i></a></p>

<div class="photo-grid">
{% for p in page.japan_photos %}
  <figure>
    <a href="{{ relBase }}assets/img/photos/{{ p.file }}" class="portfolio-lightbox" data-gallery="japan" title="{{ p.caption }}"><img src="{{ relBase }}assets/img/photos/thumbs/{{ p.file }}" alt="{{ p.alt }}"></a>
    <figcaption>{{ p.caption }}</figcaption>
  </figure>
{% endfor %}
</div>

## COMP 105: Transformational Ideas in Computing from the United Kingdom {#uk}

COMP 105 introduces the foundations of computing, both in theory and in the earliest
machines. Lectures cover the theory of computation, Turing machines, and how computers are
built from digital logic, along with the work of Alan Turing and John von Neumann. Over 21
days based at Harlaxton Manor, students visit sites in Milton Keynes, Cambridge, London and
Edinburgh to see early programmable machines: Babbage's Difference Engine, the Jacquard
loom, and the Bombe and Colossus at Bletchley Park and The National Museum of Computing.

- **Last offered:** summer 2024.
- **Credit:** no prerequisites; satisfies the F6 Foundations requirement.

<div class="photo-grid">
{% for p in page.uk_photos %}
  <figure>
    <a href="{{ relBase }}assets/img/photos/{{ p.file }}" class="portfolio-lightbox" data-gallery="uk" title="{{ p.caption }}"><img src="{{ relBase }}assets/img/photos/thumbs/{{ p.file }}" alt="{{ p.alt }}"></a>
    <figcaption>{{ p.caption }}</figcaption>
  </figure>
{% endfor %}
</div>
