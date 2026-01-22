You can set up advanced identifiers for sorting your database. Calibre Web has a few standardized identifiers, which will be turned into links when viewing the metadata of a book.

<img width="715" height="208" alt="image" src="https://github.com/user-attachments/assets/806438ab-7943-491a-b57e-d6b505118b0b" />

<img width="433" height="271" alt="image" src="https://github.com/user-attachments/assets/c98666e8-b404-454e-bf81-7af76c05fead" />


| Identifier Name                                      | Formatted Name   | Final URL                                     | Example Value           | Notes                                                                         |
| ---------------------------------------------------- | ---------------- | --------------------------------------------- | ----------------------- | ----------------------------------------------------------------------------- |
| `amazon`                                             | `Amazon`         | https://amazon.com/dp/VALUE                   | 1785038885              | Must be an Amazon DP code, which appears to often just be the ISBN            |
| `amazon_` followed by country code (eg. `amazon_jp`) | `Amazon {CODE}`  | https://amazon.CODE/dp/VALUE                  | 1785038885              | Country code must refer to an Amazon domain, otherwise you get invalid links. |
| `isbn`                                               | `ISBN`           | https://www.worldcat.org/isbn/VALUE           | 1785038885              | ISBN10 or ISBN13 seem to be OK. You get redirected to a search.               |
| `doi`                                                | `DOI`            | https://dx.doi.org/VALUE                      | 10.3897/rio.7.e67379    | Scientific papers                                                             |
| `goodreads`                                          | `Goodreads`      | https://www.goodreads.com/book/show/VALUE     | 40718386-the-passengers | Use the URL path and not the name of the book                                 |
| `babelio`                                            | `Babelio`        | https://www.babelio.com/livres/titre/VALUE    |                         |                                                                               |
| `douban`                                             | `Douban`         | https://book.douban.com/subject/VALUE         |                         |                                                                               |
| `google`                                             | `Google Books`   | https://books.google.com/books?id=VALUE       |                         |                                                                               |
| `kobo`                                               | `Kobo`           | https://www.kobo.com/ebook/VALUE              |                         |                                                                               |
| `barnesnoble`                                        | `Barnes & Noble` | https://www.barnesandnoble.com/w/VALUE        |                         |                                                                               |
| `litres`                                             | `ЛитРес`         | https://www.litres.ru/VALUE                   |                         |                                                                               |
| `issn`                                               | `ISSN`           | https://portal.issn.org/resource/ISSN/VALUE   |                         |                                                                               |
| `isfdb`                                              | `ISFDB`          | https://www.isfdb.org/cgi-bin/pl.cgi?VALUE    |                         |                                                                               |
| `storygraph`                                         | `StoryGraph`     | https://app.thestorygraph.com/books/VALUE     |                         |                                                                               |
| `ebooks`                                             | `eBooks.com`     | https://www.ebooks.com/en-us/book/VALUE       |                         |                                                                               |
| `smashwords`                                         | `Smashwords`     | https://www.smashwords.com/books/view/VALUE   |                         |                                                                               |
| `lubimyczytac`                                       | `Lubimyczytac`   | https://lubimyczytac.pl/ksiazka/VALUE/ksiazka |                         |                                                                               |
| `databazeknih`                                       | `Databáze knih`  | https://www.databazeknih.cz/knihy/VALUE       |                         |                                                                               |