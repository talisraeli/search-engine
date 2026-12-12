# Web Search Engine

A full-text web search engine built from scratch in C#: a concurrent web crawler, an inverted index in SQL Server and an ASP.NET Core search website.

I built it on my own as the final project of my external high-school diploma in Computer Science at the Davidson Institute of Science Education (the educational arm of the Weizmann Institute of Science), and submitted it in June 2020. In 2023 I updated it to .NET 7.

More about the project, with diagrams and screenshots: [talisrae.li/projects/search-engine](https://talisrae.li/projects/search-engine)

## How it works

The solution has three projects:

| Project                      | What it does                                                                                        |
| ---------------------------- | --------------------------------------------------------------------------------------------------- |
| `SearchEngine.Data`          | The shared data layer: the Entity Framework Core model, the database access and the Porter stemmer. |
| `SearchEngine.WebCrawler`    | A console app that runs many crawler workers at once and builds the index.                          |
| `SearchEngine.SearchWebsite` | An ASP.NET Core Razor Pages site that searches the index.                                           |

The crawler and the website run as separate processes and only share the database, so each one can run and be deployed on its own.

### Crawling and indexing

Each crawler worker repeats this loop:

1. **Pick a URL.** The queue groups URLs by domain. The worker picks a high-priority domain or a regular one with equal odds, so trusted domains get crawled more often. When the queue is empty, it starts from a list of the top 500 websites.
2. **Fetch and parse** the page with Html Agility Pack.
3. **Save the metadata:** the title and the meta description, or the first paragraph when there is no description.
4. **Queue new links.** Relative links become absolute, URLs are normalized (`https://google.com` and `https://google.com/` are the same page) and anything already indexed or queued is skipped.
5. **Weight the words.** In the background, while the worker moves on, every word is reduced to its root with the Porter stemmer ("engines" becomes "engin") and scored by where it appears and how often.

Where a word appears decides how much it counts:

| Where                           | Weight       |
| ------------------------------- | ------------ |
| Domain name                     | 48           |
| Page title                      | 24           |
| URL path                        | 20           |
| `<h1>` / `<h2>` / `<h3>`        | 14 / 12 / 10 |
| Meta description                | 8            |
| `<strong>`, `<mark>`, `<h4>`    | 4 to 6       |
| Paragraphs, bold and other text | 1 to 3       |

The scores go into an inverted index: a table that maps each word root to the pages it appears on and its score on each page. A search looks words up in that table instead of scanning every page.

### Searching

The website stems the query with the same stemmer, finds the matching pages in the inverted index and sorts them by score. Results come 15 to a page, with the total number of matches and how long the search took.

## Tech stack

C#, .NET 7, ASP.NET Core Razor Pages, Entity Framework Core (code first), LINQ, SQL Server, Html Agility Pack, Sass.

The original version ran on .NET Core 3.1 and SQL Server 2019, deployed on AWS (EC2 for the crawler and the website, RDS for the database).

## Running it locally

You need the [.NET 7 SDK](https://dotnet.microsoft.com/download/dotnet/7.0) and a SQL Server instance.

1. **Configure the crawler.** Edit `SearchEngine.WebCrawler/ProgramConfig.json` and put your SQL Server in `Crawler_ConnectionString`:

   ```json
   {
     "NumberOfCrawlers": 200,
     "Crawler_UserAgent": "SearchEngineBot/1.0",
     "Crawler_ConnectionString": "Data Source=localhost;Initial Catalog=searchEngine;Integrated Security=True;TrustServerCertificate=True",
     "Crawler_MaxWaitForWebpages": 15,
     "Crawler_TimeoutInSeconds": 30,
     "Crawler_TimeoutForKeywordsParsingInMinutes": 5
   }
   ```

2. **Run the crawler.** It creates the database on the first run.

   ```sh
   dotnet run --project SearchEngine.WebCrawler
   ```

   While it runs, type `stop 10` to stop the first 10 workers, `stop all` to stop them all, or `exit` to quit.

3. **Run the website.** Put the same connection string under `ConnectionStrings:default` in `SearchEngine.SearchWebsite/appsettings.json`, then:

   ```sh
   dotnet run --project SearchEngine.SearchWebsite
   ```

   Open the site and search, or go straight to `/Search?q=engine`.

## Limitations

- Search uses the first word of the query only.
- The crawler doesn't read `robots.txt`, so run it gently and only against sites you're allowed to crawl.
- Only HTML text is indexed. Images, videos, PDF files and spam filtering are out of scope.

## License

[MIT](LICENSE)
