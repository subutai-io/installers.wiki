If You can not find "Subutai Social E2E" plugin after installation, try to install it manually. Sometimes This error message can appear:
 
![E2E download error](https://github.com/subutai-io/installers/blob/win/windows/screenshots/E2E_download_interrupted.png) 

You can find some information here:
http://infonion.ru/vladislav/texnika-i-internet/oshibka-download-interrupted-pri-ustanovke-rasshirenij-v-google-chrome

We recommend to check `hosts` file: `<SystemDrive:>\Windows\System32\drivers\etc\hosts`. If You find line containing `google.com` - delete it (make backup copy of `hosts` file first!)  and it will be possible to install E2E plugin (as well as any others plugins).

For example You can find:
> 127.0.0.1       activate.adobe.com 
> 127.0.0.1       wwis-dubc1-vip60.adobe.com  
> 127.0.0.1       ood.opsource.net  
> 127.0.0.1       CRL.VERISIGN.NET  
> 127.0.0.1       adobeereg.com  
> 127.0.0.1       OCSP.SPO1.VERISIGN.COM  
> 127.0.0.1       activate-sea.adobe.com127.0.0.1 clients2.google.com 

Last line should be deleted

