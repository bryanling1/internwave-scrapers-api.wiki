The Scraper API allows developers to easily create web scrapers to be used with [InternWave Desktop](https://uwwave.ca).

The desktop app runs the scraper and stores the scraped jobs locally to the user's computer.

# Prerequisites
Install the latest version of InternWave Desktop [here.](https://uwwave.ca)

# Setup

We highly recommend forking our [Test Scraper's GitHub repo](https://github.com/bryanling1/internwave-test-scraper) and following the ["Development"](https://github.com/bryanling1/internwave-test-scraper) instructions in the `README.md`

Once you have the scraper loaded in the desktop app, you're all set to start developing!

# General overview

Each web scraper runs in its own [`childProcess`](https://www.electronjs.org/docs/latest/api/utility-process). 

Let's take a look at the Test Scraper's code in `src/index.ts`

```ts
import { getRandomJob, IScrapedJob, API } from '@internwave/scrapers-api';

API.onStartScraping(1)(async (args, progressReporter)=>{
    const out: IScrapedJob[] = [];
    //...
    return out;
})

```
- `API.onStartScraping`
  - Establishes communication with the desktop app
  - This is the main method that all Scrapers are required to implement
  - Returns a list of all scraped job listings
  - More details about all parameters and types can be found here


# Puppeteer

It is not required, but [Puppeteer](https://pptr.dev/) is recommended for web scraping.

InternWave desktop supports `Puppeteer` out of the box and bundles a version of the ["Google Chrome for Testing"](https://developer.chrome.com/blog/chrome-for-testing) web browser

> [!TIP]
> Using puppeteer in `headful` mode allows users to interact with the webpage being scraped (Example: user login).

## Installation

1. Run `yarn add puppeteer` in your scraper's root directory.

2. Now you can start using puppeteer in your scraper: 

`src/index.ts`: 
```ts
API.onStartScraping(1)(async (args, progressReporter)=>{
    const out: IScrapedJob[] = [];
    const browser = await puppeteer.launch({ 
        headless: false,
        defaultViewport: null,
    });
    const page = await browser.newPage();
    ...
    return out;
})

```

> [!NOTE]
> `puppeteer` is used instead of `puppeteer-core` as the desktop app sets necessary environment variables, which `puppeteer-core` does not support at time of writing

> [!NOTE]
> You may have to downgrade your version of `puppeteer` so it is supported by the bundled Google Chrome for Testing browser. You can find the supported version in the `package.json` of any Scrapers bundled with InternWave Desktop (like [here](https://github.com/bryanling1/waterlooworks-scraper/blob/main/package.json)).

