# Sounds change

## prerequisite
 - you can login with ssh on your vacuum
 - VLC [Vlc download](https://www.videolan.org/vlc/index.html)
 - Filezilla [Filezilla download](https://filezilla-project.org/)

**Step 1:** Find your sound with the help of google, there are many free sound. Or you can record sounds yourself.

(https://www.google.com/search?q=free+sounds+download&oq=free+sounds+do&aqs=chrome.0.69i59j69i57j0l6.2577j0j4&sourceid=chrome&ie=UTF-8)

**Step 2:** Convert your sound with the help of vlc or another sound converter of your choice. (crtl+R in vlc)

**Step 3:** Select the audio file you wan't to convert

![](https://i.ibb.co/HV95H6k/Screenshot-from-2020-02-23-13-40-20.png)


**Step 4:** Click on convert and select audio codec, then click on the small tool next to it.

![](https://i.ibb.co/2n1YCtX/Screenshot-from-2020-02-23-13-44-03.png)

**Step 5:** Change the sample rate to 44100khz, i got this information from a german source ([German sounds change information ](https://translate.google.com/translate?sl=de&tl=en&u=https%3A%2F%2Fkaeni.de%2Fdeutsche-sprachpakete-fuer-den-roborock-sweep-one%2F)) There is also a nice list with all the filenames on this german page.

![](https://i.ibb.co/2n1YCtX/Screenshot-from-2020-02-23-13-44-03.png)

**Step 6:** Select a destination and hit start 

![](https://i.ibb.co/xzyzQMP/Screenshot-from-2020-02-23-13-43-10.png)

**Step 7:** Open Filezilla and open up the site manager (crtl+s). Fill in your vacuum credentials and click on connect.

![](https://i.ibb.co/BPMFs7S/Screenshot-from-2020-02-23-14-24-57.png)

**Step 8:** Open the folder '/mnt/data/rockrobo/sounds'. Download the files, to make an backup.
![](https://i.ibb.co/0FnVftb/Screenshot-from-2020-02-23-14-09-38.png)

**Step 9:** Upload your converted files with the correct filename ( ([German sounds change information ](https://translate.google.com/translate?sl=de&tl=en&u=https%3A%2F%2Fkaeni.de%2Fdeutsche-sprachpakete-fuer-den-roborock-sweep-one%2F))

**Step 10:** Change file permissions to 777 ( right mouse button on the file, select 'file permissions...', fill in the box 777 and hit 'ok'

![](https://i.ibb.co/3YcgxPD/Screenshot-from-2020-02-23-14-26-43.png)

**Step 11:** Click on 'server' in the top bar of filezilla, 'enter custom command', type 'reboot', finally click on 'ok'.

If everything went right, your vacuum plays your new files.

