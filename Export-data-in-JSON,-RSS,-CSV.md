Our application uses structured data from many sources, and we also offer our content in structured data formats.

This page is mainly intended for team members who want to learn about ways to work with our content, although it could also be of interest to anyone reusing the codebase for a new project.

## JSON API

Go to `/api/swagger/` to see our API documentation. This tells you the API endpoints that our developers use to pull information into our frontend website. The endpoints provide data in JSON format.

## RSS

Go to `/latest/feed/` to get an RSS feed with all of our supplemental content and Federal Register document links. We use this feed to tell Search.gov about the public content we want them to automatically index.

(Our user audience generally doesn't use RSS feeds, so we haven't included the RSS feed link in our headers to enable auto-discovery. We could, it just hasn't been important to add.)

## Export to CSV

On `/resources/`, there's a **Download CSV** button, and it's a handy way to search URLs and do other kinds of advanced searching, sorting, and filtering.

### Instructions

If you go to the page and click that button (no searches or filters), it downloads metadata about all supplemental content and Federal Register documents into a CSV. Should only take a few seconds to download information about all 2600+ items as rows. Then you can open that simple file in Excel or Google Sheets.

Note that special characters, such as em dashes and curly quotes, get displayed in a corrupted way in the CSV. We haven't fixed that because it's not very important, just noting this so that you know it's a known issue.

### Examples of things you can do

* Go to "advanced search" and search for a file extension, like .doc (which catches both .doc and .docx), to find out how many Word doc links we have.
* Sort the URL column A-Z, then scroll up and down to get a quick sense of how many items we have from websites other than Medicaid.gov.
* Turn on filters, select the Name field, and uncheck "null". Click the column header and look at the count (in the bottom status bar) to find out how many items we have with names.