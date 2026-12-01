+++
path = "/book/"
aliases = [
  "writing.html",
  "writing",
]
title = "My books"
description = "Desconstruindo a Web and Rust: programming books in Brazilian Portuguese by PotHix, plus the books he reviewed."
template = "book.html"

[taxonomies]
tags = [
  "english",
]

[[extra.books]]
title = "Desconstruindo a Web"
subtitle = "As tecnologias por trás de uma requisição"
label = "Author"
image = "/images/writing/desconstruindoaweb_book.jpg"
facts = [
  "pt-BR",
  "255 pages",
  "E-book & print",
  "2,000+ copies sold",
  "[★ 4.55 from 89 ratings on Goodreads](https://www.goodreads.com/book/show/31686001-desconstruindo-a-web)",
]
links = [
  { name = "Buy the book", url = "https://www.casadocodigo.com.br/products/livro-desconstruindo-web" },
  { name = "Book website", url = "https://desconstruindoaweb.com.br" },
  { name = "Watch the talk", url = "https://www.youtube.com/watch?v=WSDHHPVSU7o" },
]
description = """
What happens between pressing Enter and seeing the page? This book follows a
single web request from the keystroke to the painted page, through every layer
it crosses. Once you know the whole path, you know where to look when something
breaks.

- How the browser reads the URL, checks its cache and resolves the name
- DNS over UDP, sockets, and how the operating system builds the packets
- TCP's three-way handshake, HTTP and HTTP/2
- The TLS handshake step by step: certificates, ciphers and key exchange
- Wi-Fi, routers and the way out to the internet
- NGINX's event loop, Phusion Passenger, Rack and Rails
- How the browser parses HTML and CSS, then lays out and paints the page

It's for web developers, sysadmins and network engineers who know their own
layer and want to understand the rest. Experts can skim their own chapters.

I spent 315 hours on it, drawings included, and [wrote about the
process](/desconstruindoaweb) (in pt-BR).
"""

[[extra.books]]
title = "Rust"
subtitle = "Concorrência e alta performance com segurança"
label = "Co-author"
image = "/images/writing/rust_book.jpg"
facts = [
  "pt-BR",
  "268 pages",
  "2nd edition, 2022",
  "E-book & print",
]
links = [
  { name = "Buy the book", url = "https://www.casadocodigo.com.br/products/livro-rust" },
]
description = """
Rust lets you write fast, concurrent software without trading away safety. This
book takes you from installing the toolchain to threads and async code, with
practical examples along the way.

- Cargo, crates and the everyday tooling
- Traits, generics, iterators, strings and slices
- Ownership, borrowing and memory management without a garbage collector
- Threads, channels and async/await
- Declarative and procedural macros
- Tests, and where to go next: the web, WebAssembly and embedded

I was the main tech reviewer of the first edition and became a co-author of the
second, which my friend Marcelo Castellani and I rewrote for the Rust 2021
edition. I've also organized [Rust-SP](/rustlang) since 2017 and co-organized
Rust LATAM 2019.
"""

[[extra.reviewed]]
title = "Ruby on Rails"
author = "[Vinícius Baggio Fuentes](https://twitter.com/vinibaggio)"
image = "/images/writing/rubyonrails_book.jpg"
note = "Tech reviewer, 2012. Out of print since around 2018."

[[extra.reviewed]]
title = "Introdução à Web Semântica"
author = "[Diego Eis](https://diegoeis.com)"
image = "/images/writing/websemantica_book.jpg"
url = "https://www.casadocodigo.com.br/products/livro-web-semantica"
note = "Reviewer. I helped with the writing and didactics rather than the topic itself."

[[extra.reviewed]]
title = "HTML5 Game Development Hotshot"
author = "[Makzan](https://www.makzan.net/)"
image = "/images/writing/html5_book.jpg"
url = "https://web.archive.org/web/20150918173331/https://www.packtpub.com/game-development/html5-game-development-hotshot"
note = "Tech reviewer. Packt invited me while I was building my own HTML5 games."
+++

I wrote one book and co-wrote another, both in Brazilian Portuguese 🇧🇷 and
published by [Casa do Código](https://www.casadocodigo.com.br) as e-book and
print.
