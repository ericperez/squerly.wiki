
#Preamble

If you have data in your Web application, then you (or somebody else) probably wants to know something about it, so you write reports to query the data and present it to users in various formats. This usually involves writing code to get data out of a database (or other data source,) processing it, then presenting it through some Web UI. The problem is that pretty much everyone has their own way of writing reports and most implementations are cumbersome, need a lot custom code for each report, and require lengthy 'release cycles' to deploy.

The main idea behind Squerly is that reports should be easy to write, easy to consume, and quick to deploy/publish. The data source (flat file, SQL database, Google Spreadsheet, etc.) is the heart of any report. Writing SQL queries against a database (or simply loading data from a flat file) is usually not the most time-consuming part of building reports (it's part of the 20% custom code.) What takes the most development time is writing all the supporting code to consume and filter input data, process the report restults, aggregate it, and return it to the user in a format thats usable and understandable. Squerly is built in such a way that it can handle data from many sources, flexible enough that you can run any PHP code to process it, and output the results of all reports you write in a plethora of output formats (CSV, XML, JSON, HTML Table, and more to come in the near future.) 



#Introduction

From a developer's perspective, writing reports generally follows a stanard pattern:
-  Gathering input from the user while validating and sanitizing it
-  Runing some initial code to set up variables, environment state, preprocessing, plug in user-input, etc.
-  Loading data from a data source (such as MySQL database or CSV file)
-  Runing post-processing code on the output to get it in a format ready for user consumption (changing column labels, aggregating data, etc.)
-  Outputing the results of the report to the user in various formats (HTML table, CSV, JSON, various types of Graphs, etc.)

From an end-user's perspective, consuming reports usually consist of:
-  Loading an HTML form that allows the user to change certain input parameters for the report (Start/End Dates, etc.,) 
-  Clicking a 'Run Report' or 'Get Results' button, 
-  And lastly, getting data back as a table, chart, spreadsheet, or other representation.

Squerly attempts to abstract out all the commonalites that most reports share into a framework that allows for quick development and deployment of reports. Because Squerly treats reports as objects with properties that can be stored in a traditional database or SQLite file, instead of blocks of code that live in PHP files you gain the advantage of being able to deploy reports as quickly as you can save them (and because they simply exist as rows in a database) creating reports becomes very 'cheap.' Instead of having to write a bunch of code to create a new report (which probably looks surprisingly similar to code that you wrote for previous reports with minor differences) at the most basicl level all you have to do is add a new report record through the Squerly 'Add Report' UI and click 'Save' and you're done.


#Requirements
-  PHP 5.3 or newer
-  MySQL, PostgreSQL, or SQLite database (for storing reports in and/or for running report queries against)
-  Apache Web Server 
-  I have only tested Squerly so far on Mac OS X and Linux, but it's very possible it could work on Windows


#Installation

-  Clone the repository from GitHub [https://github.com/ericperez/squerly.git](https://github.com/ericperez/squerly.git) and follow the Setup instructions below.


#Setup

Note: The only setup that has been tested so far is Apache/MySQL; other setups may work though.

-  Create an apache virtual host with a DocumentRoot that points to the Squerly root folder (which contains index.php):

<pre>

  <VirtualHost *:80>
    SetEnv ENVIRONMENT development
    ServerName squerly.dev
    ServerAlias www.squerly.dev
    DocumentRoot "/projects/squerly/"
    DirectoryIndex index.php
  </VirtualHost>

</pre>

NOTE: Currently the code will only work from the root of a domain/sub-domain!! e.g. subdomain.example.com/code/squerly/report will not work but subdomain.example.com/report will.

-  Rename config/squerly.config.php.default to squerly.config.php and update it to reflect your database configuration/credentials. [Currently MySQL, PostgreSQL, and SQLite are supported]
-  Run the DB/table creation script - sql/ddl_install_script.sql (Currently only works for MySQL; can easily be adapted for other DBs though) The script attempts to create a database named 'squerly.' If you are not allowed to create databases with arbitrary names you will have to change the script appropriately. The only important table currently is 'report.'
-  Load up the URI for your virtual host in your browser. You should be redirected to the report index page where you have the ability to create a new report.

-  Currently there is no authentication built in to the application (yet!) so it's recommended that you add HTTP authentication to the folder where Squerly is installed to prevent unauthorized use (you will have a big security problem if you don't do this.) See [here](http://httpd.apache.org/docs/2.2/howto/auth.html) for more information on adding HTTP authentication to Apache. It is also recommended to use Squerly on a server configured with SSL (to prevent third-party evesdropping on your report queries and/or output.)


#Creating your first report

-  Load /report/add on the virtual host where you installed Squerly
-  Currently Squerly can create reports from CSV files, XML files, and SQL databases [MySQL, PostgreSQL, and SQLite]
-  Enter a name into the 'Name' input field
-  Type 'CSV', 'XML', or 'SQL' into the 'Type' field depending on what type of report you intend to create (this is lame, I know--soon this will be a dropdown)
-  Enter a valid SQL SELECT statement into the 'Query' field if you chose type 'SQL', or enter a file path or URI to an XML or CSV file into the 'Input Data URI' field if you chose one of those formats.
-  Load /report/results/1 to see the output of your report results as a basic HTML table.
-  By adding a 'context' GET param to the URI, you can see the results of the report in various formats e.g. /report/results/1?context=json to see the results as a JSON string. Currently supported output context include:

1.  table = Basic HTML table (this is the default if no context is explicitly chosen)
2.  csv = Comma-delimited file (download) for spreadsheet import
3.  json = JSON-encoded string
4.  xml = XML representation of report results
5.  kml_points = Allows the report results to be rendered on a Google Map
6.  MORE OUTPUT FORMATS (SUCH AS VISUAL GRAPHS) COMING SOON!


##What about input parameters?

-  You can allow user input to be place into your reports by using template tags in the query.
-  Currently tags take on this format {[tag_name]}
-  Whatever you name the tag, {{article_id}} for instance, will be populated with values from $_GET on the /report/{ID}/results URI e.g. /report/1/results?article_id=5 
-  Squery will see 'article_id=5' from $_GET, create a bound parameter placeholder where the template tag was {[article_id]} and pass the value '5' into the query as a bound parameter.
-  This feature is in its infancy and will be greatly expanded in the future to allow you to build entire forms simply by placing template tags in your report query and/or input URI!


More to come shortly! Check back soon.
