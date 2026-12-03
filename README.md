# Googol

A simple Google-inspired search interface built with **HTML and CSS** as
part of **Harvard's CS50 Web Programming with Python and JavaScript ---
Project 0**.

## Overview

Googol recreates the basic look and functionality of Google's search
pages. It provides three interfaces:

-   **Google Search** --- enter a query and submit a standard Google
    search.
-   **Image Search** --- search Google Images.
-   **Advanced Search** --- narrow a search using fields for all words,
    an exact phrase, any of the words, and excluded words.

The main page also includes an **I'm Feeling Lucky** button.

## Built With

-   HTML5
-   CSS3

## Project Structure

``` text
Googol/
├── index.html              # Main search page
├── images.html             # Image search page
├── advanced.html           # Advanced search page
├── styles.css              # Shared styling
├── google_logo.png         # Google logo asset
└── google_images_logo.png  # Google Images logo asset
```

## Run Locally

1.  Clone this repository:

    ``` bash
    git clone https://github.com/Ayaan-Ashfaque/Googol.git
    ```

2.  Open the project folder:

    ``` bash
    cd Googol
    ```

3.  Open `index.html` in your browser.

No dependencies or build tools are required.

## How It Works

The forms submit search requests to Google's search endpoint using URL
query parameters. Search results are provided by Google; this project
implements the front-end interface only.

## Course

Created for **CS50's Web Programming with Python and JavaScript**,
Project 0.

------------------------------------------------------------------------

*An educational front-end project inspired by Google's search interface.
Not affiliated with or endorsed by Google.*
