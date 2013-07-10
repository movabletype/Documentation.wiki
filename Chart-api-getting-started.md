# Introduction #
Movable Type Chart API provides a library for drawing some charts.

## Features ##

* Can easily draw the various charts
* Cross-browser compatibility
* Auto scaling, Auto resizing

## Required libraries ##
* jQuery 1.9.1 or higher

    Bundled with Movable Type 6

Also, the following libraries are required. However, it already bundled with Chart API Library.

* jquery.debouncedresize.js
* Raphael
* Morris
* EaselJS


## Optional libraries ##
In order to use some features, additional libraries are required.

* jQuery UI slider

    Required to use the slider feature.

* Underscore

    Required to use the underscore template engine.

## Usage ##
Add these three lines to you page.

    <link rel="stylesheet" href="/mt-static/chart-api/mtchart.css">
    <script src="/mt-static/jquery/jquery.min.js"></script>
    <script src="/mt-static/chart-api/mtchart.min.js"></script>

You should replace ```/mt-static/``` to your mt-static url.

## Source code
[https://github.com/movabletype/mt-chart-api-sdk-js](https://github.com/movabletype/mt-chart-api-sdk-js)

## License ##

```
The MIT License (MIT)

Copyright (c) 2013 Six Apart, Ltd.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```