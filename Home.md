## NBB RTX 3080 FE Grabber

### About this project:

This script allows you to automatically buy the RTX 3080 FE for the MSRP of 719,00€ from [notebooksbilliger](https://notebooksbilliger.de) (NBB), the official german distributor and partner of NVIDIA.

The script will notify you, when the RTX 3080 FE is in stock on NBB and will automatically buy it for you, while being completely undetected.

It's free. Made from gamer for gamers. Don't be evil and don't use it to buy the entire stock. If you do, imma beat yo ass. 
***
### Requirements:

01. Python 3.10.2
02. Selenium
03. Selenium Web Driver
04. Auto Log In account on NBB & pre saved payment method
***
### Preperation Guide:

Follow this guide, if you are **not** registered to NBB. If you are, skip to the **Stel 05**.

01. Open [Notebooksbilliger](https://www.notebooksbilliger.de/kundenkonto/anmelden/regis/register) `https://www.notebooksbilliger.de/kundenkonto/anmelden/regis/register`in Google Chrome. This link will lead you straight to the registration page.
02. Fill out everything.
03. Register by clicking `Weiter`.
04. Google Chrome will ask you to save your e-mail and passwort. Click `OK`.
05. Login to NBB and make sure to check `Angemeldet bleiben`.
06. You will now need to make a test purchase. Chose any cheap item and click `In den Warenkorb`.
07. A pop up will appear, click `Direkt zur Kasse gehen`.
08. You will be redirected to the login page, click `Anmelden` and ensure, that you checked `Angemeldet bleiben`.
09. You will be redirected to the shipping details page, click `Adresse wählen`.
10. Now chose any payment method down below. The scripts default payment method is `Kauf auf Rechnung [Klarna]`. If you wish to chose another payment method, you will need to follow the steps as given on the page.
11. If you wish to keep the default payment method, download Klarna from the [Google Play Store](https://play.google.com/store/apps/details?id=com.myklarnamobile) `https://play.google.com/store/apps/details?id=com.myklarnamobile` or the the [App Store](https://apps.apple.com/de/app/klarna-shop-now-pay-later/id1115120118) `https://apps.apple.com/de/app/klarna-shop-now-pay-later/id1115120118`.
12. Setup the App as the instructions tell you to.
***
### Installation Guide:

This installation guide is very detailed.
If you are being asked to continue, always make sure to type in `y`.

01. Download [Python 3.10.2](https://www.python.org/downloads/) `https://www.python.org/downloads/`. Follow Pythons Installation Guide to complete the installation.
02. Press the `Windows Key`.
03. Type in `cmd`and hit enter.
04. Type in `pip install selenium` and hit enter.
05. Type in `pip install webdriver_manager` and hit enter.
06. On Github: Go to `<> Code`. 
07. Locate the green button that says `Code`.
08. Click on `Download ZIP`.
09. Once the download has finished, unzip the folder.