---
_schema: default
title: Contact
seo:
  page_description:
  canonical_url:
  featured_image:
  author_twitter_handle:
  open_graph_type:
  no_index: false
sections:
  - _bookshop_name: cloudcannon/structural/spacer
    style:
      height: 66
  - _bookshop_name: cloudcannon/sections/contact-form
    content:
      logo:
        path: /uploads/logo-black.svg
        alt:
      blocks:
        - _bookshop_name: cloudcannon/simple/headline
          content:
            text: Contact me
          style:
            heading_level: h1
            text_color: Primary
            font_type: Secondary
        - _bookshop_name: cloudcannon/simple/paragraph
          content:
            text: I'd love to hear from you! Whether you have questions about classes, retreats, or simply want to connect, please fill out the form below. I'll get back to you as soon as possible.
          style:
            content_alignment: Center
      form_action: "#"
      submit_text: "Send message"
    style:
      content_width: Small
      content_alignment: Left
      vertical_alignment: Middle
      include_background_color: true
      background_color: "#E3D9CA"
  - _bookshop_name: cloudcannon/sections/moon-block
    content:
      logo:
        path:
        alt:
      blocks:
        - _bookshop_name: cloudcannon/simple/quote
          content:
            text: Like the moon, come out from behind the clouds! Shine.
          style:
            heading_level: h4
            text_color: Secondary
            font_type: Secondary
            font_size: Small
            italic: true
        - _bookshop_name: cloudcannon/simple/quote
          content:
            text: '- Gautama Buddha'
          style:
            heading_level: h5
            text_color: Secondary
            font_type: Primary
            font_size: Small
            italic: false
    style:
      content_width: Medium
      content_alignment: Center
      include_background_color: true
      background_color: '#000000'
      include_background_image: true
      background_image_path: /uploads/night-sky.png
      include_background_overlay: false
      background_overlay:
        gradient_type: Radial
        color: rgba(0, 0, 0, 0.65)
      vertical_alignment: Middle
      curved_edges: false
      overlap_previous: false
---
