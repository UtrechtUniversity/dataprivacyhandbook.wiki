There are a couple of files that contain specific settings for the Data Privacy Handbook, that are worth mentioning here: `index.Rmd`, `_bookdown.yml` and `_output.yml`. For future maintainers of the Data Privacy Handbook, it is important to understand what these files do. Hence, this page is an attempt to explain them.

### First things first: R markdown vs. Bookdown

R markdown (Rmd) is a very useful tool (package) that allows to create dynamic documents that include text, code and the code's output. Bookdown is an *extension* to R markdown which is more suitable for longer and more structured content, with some additional features.

The differences most relevant to the Data Privacy Handbook are:

- Bookdown allows structuring several Rmd files into chapters and sections, with a table of contents, an index, and cross-references between Rmd files.
- Bookdown supports rendering to more or slightly different output formats than Rmd - the Handbook uses HTML, PDF, and EPUB outputs. 
- There are many (additional) styling and theming options for bookdown.
- While the settings for an Rmd document are located in the yaml of the specific Rmd file, the settings for a bookdown book can also be specified in a separate `_bookdown.yml` and `_output.yml`. This is a lot more practical than having to add yaml frontmatter (settings) in every single Rmd file.

For support about R markdown, please consult the R markdown documentation: https://bookdown.org/yihui/rmarkdown/.
Importantly, the documentation on bookdown is a *complement* on the R markdown documentation: https://bookdown.org/yihui/bookdown/. Sometimes, a solution for the Handbook can come from the R markdown documentation. And in some cases, you'll notice that not all of the R markdown documentation applies to bookdown, and you'll need to look at the bookdown documentation instead.

### `index.Rmd`
The `index.Rmd` file contains some settings in the form of yaml front matter (at the top of the file) and a setup R chunk. The yaml front matter specifies top-level yaml:

- Basic information about the Data Privacy Handbook such as the title, author, date, description, url, github repository and path to the cover image. 
- Information needed for the PDF output format: documentclass, linkcolor, urlcolor, citecolor
- Information needed for the HTML output format: site, favicon, apple-touch-icon, apple-touch-icon-size (see also the [gitbook documentation](https://bookdown.org/yihui/bookdown/html.html#gitbook-style))

You'll notice that the `author` field also specifies the date at the moment. This is because I wanted to include the `date` of last rendering in the Handbook footer (`assets/footer.html`), but I could not find a way to grab the date field in the footer code (this was possible for the author field, hence this workaround).

The `setup` R chunk specifies default options for each chunk. In the Data Privacy Handbook, we generally do not show code, output messages, and warnings (hence they are all set to `FALSE`), and want to align figures centrally. For the correct date notation, we set the timezone and locale to English. Finally, we set a CRAN mirror explicitly.

### `_bookdown.yml`

This file contains some basic settings for the entire book. Among others, it specifies that the rendered files should be put in the `docs` folder, and the chapters are located in the `chapters` folder. You can find more information about this configuration file here: https://bookdown.org/yihui/bookdown/configuration.html

### `_output.yml`

This file specifies settings for each type of output: gitbook, pdf_book and epub_book. Some generic information about yaml options in bookdown can be found here: https://bookdown.org/yihui/bookdown/yaml-options.html

#### gitbook

The settings under `bookdown::gitbook:` create the most important output format: the html that is hosted on https://utrechtuniversity.github.io/dataprivacyhandbook. Important settings are:

- `split_by: section`: for every second-level `##` header in a Rmd file, a new html page is generated. This makes it easier to create bite-sized bits of information. The section identifiers specified between `{}` in `## section name {#section-identifier}` will determine the title of the html page - these section identifiers act like "semi-persistent" identifiers for each webpage and should preferably not be changed to prevent 404s from happening in the future.
- `css: assets/style.css`: refers to the styling that is applied on every html page.
- `fig_caption: false`: although the bookdown documentation recommends to set this to `true`, we set it to false, because the alt text of some of the images is very long and would take up too much space and text in the Handbook. Please note that the alt-text is still there and readable for screen readers, just not for sighted readers.
- `toc: collapse: section`: because the Handbook chapters have multiple header levels, the table of contents that is displayed on the left side of the Handbook is collapsed to display only the level-1 headers. Once you select a specific chapter, the table of contents expands to display also the level-2 headers.
- `download`: add download button for the pdf and epub formats in the toolbar.

Here is the bookdown documentation on these settings: https://bookdown.org/yihui/bookdown/html.html#gitbook-style. And here is the R markdown documentation on some of the relevant settings: https://bookdown.org/yihui/rmarkdown/html-document.html (note that some functions presented on this page, such as tabbed sections, do not work for bookdown).

#### pdf_book

I put a lot less effort in specifying settings for the pdf output and left most settings at the defaults, because I suspect that most readers will use the html output anyways. Some important settings:

- `includes: in_header: assets/preamble.tex`: the preamble is used on each page and contains among others the UU logo and some basic packages that are needed to create the pdf.
- `fig_caption: false`: as with the html output, we for now to suppress the alt text from being printed directly in the pdf document, because the alt-text is quite long for some images (as opposed to the titles, which are short). As this may hinder the accessibility for screen readers in the pdf output (pdf images do not have alt text), we may reconsider setting this option to `true` in the future.

Here is the bookdown documentation about LaTeX/pdf output: https://bookdown.org/yihui/bookdown/latexpdf.html. And here is the R markdown documentation: https://bookdown.org/yihui/rmarkdown/pdf-document.html.

#### epub_book
As little effort as I did for the pdf_book, I did even less for the epub output, namely: setting everything to default. Here is the bookdown documentation on epub outputs in case you'd like to customize more settings: https://bookdown.org/yihui/bookdown/e-books.html#epub.