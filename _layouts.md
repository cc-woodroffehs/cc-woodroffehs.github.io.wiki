## "/_layouts/" is where the layouts that jekyll reads are placed.
The "/_layouts/default.html" is the default layout for all pages on the website.

It contains the html HEAD, top navbar, side pop out navbar, the share button on the bottom right, and the javascript footer.

When jekyll reads the file "/_layouts/default.html" the "{{ content }}" is replaced with the content of the page.

The "{% include head.html %}" is replaced with "/_includes/head.html" and {% include footer.html %} is replaced with "/_includes/footer.html"

The "{% for item in site.data.navbarLeft %}" and similar pulls data from "/_data/navbarLeft.yml". It works similar for loop to other programming languages such as python. It makes item temporarily equal to the values of each item found in "/_data/navbarLeft.yml". The values are accessible by using "{{ item.link }}" changing the link value to the name of the yaml one.