# Find restaurant & Translate Text using angular
### Name: Bala Vignan Reddy Kandula
### Student No: 9

## YouTube link
https://www.youtube.com/watch?v=Gw2iziUo5yU

Step-1: I create an angular project using the terminal and opened in the webstorm, in the src:app: header level and  we write the HTML code in the restaurant.component.html and typescript code in restaurant.component.ts.

![](https://github.com/balavignan/Web-ICP-1/blob/master/source%20code/web-ICP1/img/icp53.png)

![](https://github.com/balavignan/Web-ICP-1/blob/master/source%20code/web-ICP1/img/icp54.png)

Step-2: Next, update the code in the home folder and  we write the HTML code in the translate.component.html and typescript code in translate.component.ts.
![](https://github.com/balavignan/Web-ICP-1/blob/master/source%20code/web-ICP1/img/icp55.png)

 step-3: Then, we pass the query i.e restaurant and place using recipe and place and pass that values to API key i.e "https://api.foursquare.com/v2/venues/search" + "?client_id=3PPNMTIKJJNDVYPFOBGSHHV2PR5A2P05PYHXDN2MKSKTTBSX" +"&client_secret=0QPHT0F5RS043F4TB4KKPQSHKSAXKE5ZNOYGB5KL2MBDYAG4" +"&v=20160215&limit=5, we get the response "name","id","location" and then in terminal we run ng serve. In translate we pass from_lang ,to_lang and text and we get to_lang text to https://translate.yandex.net/api/v1.5/tr.json/translate?key.

![](https://github.com/balavignan/Web-ICP-1/blob/master/source%20code/web-ICP1/img/icp56.png)

## Final Output:
![](https://github.com/balavignan/Web-ICP-1/blob/master/source%20code/web-ICP1/img/icp51.png)

![](https://github.com/balavignan/Web-ICP-1/blob/master/source%20code/web-ICP1/img/icp52.png)