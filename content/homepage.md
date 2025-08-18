---
_schema: default
title: Home
seo:
  page_description:
  canonical_url:
  featured_image:
  author_twitter_handle:
  open_graph_type:
  no_index: false
sections:
  - _bookshop_name: cloudcannon/sections/hero-full-width
    content:
      logo: 
        path: 
        alt:
      heading: Embrace your essence
      paragraph: >-
        Rooted in authenticity and presence. Join me to explore mindful movement and self-discovery.
      blocks:

    style:
      content_width: Small
      content_alignment: Left
      include_background_color: false
      background_color: '#F0F0F0'
      include_background_image: true
      background_image_path: /uploads/hero-hayley.png
      include_background_overlay: false
      background_overlay:
        gradient_type: Linear
        color: rgba(0, 0, 0, 0.25)
      vertical_alignment: Middle
      curved_edges: true
      overlap_previous: false
      z_index_20: true
  - _bookshop_name: cloudcannon/sections/custom
    section_name: about
    include_background_color: true
    background_color: '#f5f5f5'
    include_background_image: false
    background_image_path:
    curved_edges: true
    overlap_previous: true
    z_index_10: true
    content_blocks:
      _bookshop_name: cloudcannon/structural/content_blocks
      content:
        blocks:
          - _bookshop_name: cloudcannon/structural/content_blocks
            content:
              blocks:
                - _bookshop_name: cloudcannon/simple/headline
                  content:
                    text: About
                  style:
                    heading_level: h3
                    text_color: Primary
                - _bookshop_name: cloudcannon/simple/paragraph
                  content:
                    text: >-
                      Hello, my name is Hayley Uberti. My journey from professional dancer to yoga and dance instructor is rooted in healing and transformation. With two decades of dance experience and training from a traditional yoga master in India, I guide you to discover your inner rhythm and find balance. Join me for transformative retreats and classes
            style:
              flow: Vertical
              vertical_alignment: Top
              custom_background_color: false
              background_color: '#ffffff'
          - _bookshop_name: cloudcannon/image-circle
            content:
              path: /uploads/profile-hayley.webp
              alt: Screenshot of payment success screen in Share app
            style:
              shadow: true
              shape: Rounded
      style:
        flow: Horizontal
        vertical_alignment: Middle
        custom_background_color: false
        background_color: '#ffffff'
  - _bookshop_name: cloudcannon/sections/custom
    section_name: My section
    include_background_color: true
    background_color: '#E3D9CA'
    include_background_image: false
    background_image_path:
    curved_edges: true
    overlap_previous: true
    content_blocks:
      _bookshop_name: cloudcannon/structural/content_blocks
      content:
        blocks:
          - _bookshop_name: cloudcannon/structural/content_blocks
            content:
              blocks:
                - _bookshop_name: cloudcannon/simple/headline
                  content:
                    text: Offerings
                  style:
                    heading_level: h3
                    text_color: Primary
                - _bookshop_name: cloudcannon/simple/paragraph
                  content:
                    text: >-
                      Discover the harmonious blend of movement and mindfulness. Hayley's offerings weave together her extensive experience in dance and yoga, creating a holistic path to well-being. Explore the transformative power of both practices.
                - _bookshop_name: cloudcannon/simple/button
                  content:
                    text: Learn more 
                    url: /offerings/
                    open_in_new_tab: false
                  style:
                    type: Secondary
                    size: Responsive
                    disabled: false
            style:
              flow: Vertical
              vertical_alignment: Top
              custom_background_color: false
              background_color: '#ffffff'
          - _bookshop_name: cloudcannon/sections/image-stack
            content:
              items:
                - image:
                    path: /uploads/hayley-yoga.png
                    alt: Hayley yoga
                  blocks:
                    - _bookshop_name: cloudcannon/simple/headline
                      content:
                        text: Yoga
                      style:
                        heading_level: h4
                        text_color: Primary
                    - _bookshop_name: cloudcannon/simple/paragraph
                      content:
                        text: >-
                          Rooted in traditional Hatha and enriched by advanced training, Hayley's yoga classes offer a journey of self-discovery and physical balance.
                - image:
                    path: /uploads/hayley-dance.png
                    alt: Hayley dance
                  blocks:
                    - _bookshop_name: cloudcannon/simple/headline
                      content:
                        text: Dance
                      style:
                        heading_level: h4
                        text_color: Primary
                    - _bookshop_name: cloudcannon/simple/paragraph
                      content:
                        text: >-
                          From a foundation in professional contemporary dance to a lifelong passion for movement, Hayley's dance sessions ignite joy and expression.
                - image:
                    path: /uploads/reiki.jpeg
                    alt: Hayley reiki
                  blocks:
                    - _bookshop_name: cloudcannon/simple/headline
                      content:
                        text: Reiki
                      style:
                        heading_level: h4
                        text_color: Primary
                    - _bookshop_name: cloudcannon/simple/paragraph
                      content:
                        text: >-
                          In the spirit of continual learning, Hayley is also a Reiki master. Sessions support nervous system regulation, emotional clarity, and a grounded sense of wellbeing.
      style:
        flow: Horizontal
        vertical_alignment: Middle
        custom_background_color: false
        background_color: '#ffffff'
  - _bookshop_name: cloudcannon/structural/spacer
    style:
      height: 120
  - _bookshop_name: cloudcannon/sections/gallery-grid
    content:
      images: 
        - _bookshop_name: cloudcannon/image
          content: 
            path: /uploads/hayley-laugh.png
            alt: Hayley profile image
            style:
              shadow: true
        - _bookshop_name: cloudcannon/image
          content:
            path: /uploads/session.png
            alt: Reiki session
            style:
              shadow: true
        - _bookshop_name: cloudcannon/image
          content:
            path: /uploads/dance-class.png
            alt: Reiki session
            style:
              shadow: true
        - _bookshop_name: cloudcannon/image
          content:
            path: /uploads/hayley-stretch.png
            alt: Reiki session
            style:
              shadow: true
        - _bookshop_name: cloudcannon/image
          content:
            path: /uploads/about-hayley.png
            alt: Reiki session
            style:
              shadow: true
        - _bookshop_name: cloudcannon/image
          content:
            path: /uploads/heart.png
            alt: Reiki session
            style:
              shadow: true
  - _bookshop_name: cloudcannon/structural/spacer
    style:
      height: 96
  - _bookshop_name: cloudcannon/sections/bg-image-content-block
    content:
      logo:
        path:
        alt:
      blocks:
        - _bookshop_name: cloudcannon/simple/headline
          content:
            text: Connect with Hayley
          style:
            heading_level: h2
            text_color: Primary
            font_type: Secondary
        - _bookshop_name: cloudcannon/simple/paragraph
          content:
            text: >-
              Ready to embark on a journey of movement and mindfulness? Hayley is here to help you find your way. 
        - _bookshop_name: cloudcannon/simple/button
          content:
            text: Frequently asked questions
            url: /contact/
            open_in_new_tab: false
          style:
            type: Secondary
            size: Responsive
            disabled: false
    style:
      content_width: Small
      content_alignment: Center
      include_background_color: false
      background_color: '#F0F0F0'
      include_background_image: true
      background_image_path: /uploads/connect-hayley.jpg
      include_background_overlay: true
      background_overlay:
        gradient_type: Radial
        color: rgba(0, 0, 0, 0.65)
      vertical_alignment: Middle
      curved_edges: false
      overlap_previous: true
---