Rather than having the same thing hard coded twice on multiple pages such as the orange school info card.
We put that section in the "/_includes" section.

One example is the orange card shown on the main page ("/index.html") and the school info page ("/resources/schoolInfo.html")

* Home page
![http://i.imgur.com/cxBmcPR.jpg](http://i.imgur.com/cxBmcPR.jpg)

* School Info Page
![http://i.imgur.com/EKhUIhS.png](http://i.imgur.com/EKhUIhS.png)

When you look at the code on "/index.html" all there is is 
```
{% include schoolInfoCard.html %}
```
This pulls from the file "/_includes/schoolInfoCard.html" and replaces the jekyll tag "{% include schoolInfoCard.html %}" with the code from the file.

We use includes when a single section is used on multiple pages.

## How to use this function
* Make a new file in the folder "/_includes/"
* Open the page that you want the section displayed on.
* Use the format below replacing "fileName" with the name of the file in "/_includes/" and put it in the page.
```
{% include fileName.html %}
```