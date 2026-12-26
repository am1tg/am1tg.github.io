let's do a ctf together<br>
## Table of contents
- [Level 0](#level-0)
- [Level 1](#level-1)
- [Level 2](#level-2)
- [Level 3](#level-3)
- [Level 4](#level-4)
- [Level 5](#level-5)
- [Level 6](#level-6)
- [Level 7](#level-7)
- [Level 8](#level-8)
- [Level 9](#level-9)
- [Level 10](#level-10)
- [Level 11](#level-11)
- [Level 12](#level-12)
- [Level 13](#level-13)
- [Level 14](#level-14)
- [Level 15](#level-15)
- [Level 16](#level-16)
- [Level 17](#level-17)
- [Level 18](#level-18)
- [Level 19](#level-19)
- [Level 20](#level-20)
- [Level 21](#level-21)
- [Level 22](#level-22)
- [Level 23](#level-23)
- [Level 24](#level-24)
- [Level 25](#level-25)
- [Level 26](#level-26)
- [Level 27](#level-27)
- [Level 28](#level-28)

### Level 0:<br>{: #level-0 }
"we are all starting somewhere"<br>
username: natas0<br>
password: natas0<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/4094b0c6-e6b8-4373-a82b-62869c28de71" /><br>
let's right click and choose:<br>
<img width="338" height="39" alt="image" src="https://github.com/user-attachments/assets/82878a7c-b71e-4db1-be5a-f40ff08d11b4" /><br>
and BOOM!!!<br>
<img width="1084" height="366" alt="image" src="https://github.com/user-attachments/assets/45b2dc20-7aef-44f1-8182-93f4461c594f" /><br>
We found the password!<br>
### Level 1:<br>{: #level-1 }
"moving on"<br>
username: natas1<br>
password: scfWG6qNEIdzqVyfRwEGXyNUfFZkZeQ7<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/a3922bcb-c7be-4818-8b13-f5a74c48baf7" /><br>
looks like we cand right click this time...<br>
but we can press ctrl+U to get to the source page:<br>
<img width="1089" height="389" alt="image" src="https://github.com/user-attachments/assets/e4df494f-f0bf-4e34-a0b3-a5bc4be45947" /><br>
### Level 2:<br>{: #level-2 }
"This is easy"<br>
username: natas2<br>
password: vsDOxoXyq3wckCP1ZmTZ71ngIA606odB<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/20b2e262-609c-4f37-b706-0ed8bfc77654" /><br>
We will see about that!<br>
there is actually nothing in the source of the page:<br>
<img width="1075" height="314" alt="image" src="https://github.com/user-attachments/assets/169803fe-15f8-4ba7-8abc-e7218507cdb9" /><br>
except for that pixel.png that reveals a "files" directory that is probably accessible<br>
let's try:<br>
<img width="556" height="330" alt="image" src="https://github.com/user-attachments/assets/5fd47b24-9ce2-416a-bcd9-ade9c91c9c9c" /><br>
nice! what is in this users.txt file?<br>
<img width="365" height="152" alt="image" src="https://github.com/user-attachments/assets/16df0ec1-fb01-43e3-9688-ed1e51d78f22" /><br>
### Level 3:<br>{: #level-3 }
"To the next level"<br>
username: natas3<br>
password: K30JrSRHzjxq3paUQuwozY4MNvmNFyhI<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/09025669-e216-40cf-830e-747470089353" /><br>
looks the same...<br>
you know the drill...<br>
<img width="1083" height="314" alt="image" src="https://github.com/user-attachments/assets/04051063-46fc-468d-91d3-1be9e170df2e" /><br>
after researching long and hard about this "not even google will find it this time" i stumbled across this website:<br>
<https://developers.google.com/crawling/docs/robots-txt/create-robots-txt><br>
which says that google has a web crawler that scans sites and sites can config a robots.txt files to control what it accesses<br>
so i tried accessing it myself:<br>
<img width="515" height="121" alt="image" src="https://github.com/user-attachments/assets/e520ab79-46f3-478b-b164-27bad511c81d" /><br>
looks good! let's try this /s3cr3t/ path:<br>
<img width="579" height="311" alt="image" src="https://github.com/user-attachments/assets/5656bb5d-3853-4e4c-b5d4-faa070a60e6e" /><br>
yesss<br>
<img width="589" height="95" alt="image" src="https://github.com/user-attachments/assets/59d18d22-1133-4385-98d7-233e0262ecda" /><br>
### Level 4:<br>{: #level-4 }
"This is only getting easier"<br>
username: natas4<br>
password: JDrPnuZAKyl6MkiqQGFIddrqpvgOASth<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/67674bd4-0e54-46f8-923c-c4c08ab0c1b0" /><br>
looks like it is time to open burp suite!<br>
this is what our request looks like:<br>
<img width="1211" height="206" alt="image" src="https://github.com/user-attachments/assets/4b4a3333-037d-4db4-9849-e7c391a79962" /><br>
I believe that if i change this 4 in the referer field to 5 I will be granted access:<br>
<img width="627" height="174" alt="image" src="https://github.com/user-attachments/assets/91c5c2a5-2266-43c9-8089-4f3704e7c812" /><br>
I was right!<br>
### Level 5:<br>{: #level-5 }
"Give me a real challenge"<br>
username: natas5<br>
password: e4z2Noy3oqwPJUWzJH0dseN67Cn1sy2M<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/0e59913b-4cf7-44ee-bec2-c2151e06b4d1" /><br>
thankfully I'm already in burp suite lets look at the request:<br>
<img width="1195" height="192" alt="image" src="https://github.com/user-attachments/assets/a6934ae9-15ba-4f7f-9f46-970088395d13" /><br>
This is lying!<br>
let's change it to 1:<br>
<img width="692" height="179" alt="image" src="https://github.com/user-attachments/assets/13e4f2cf-2de5-4339-88db-43d220e91213" /><br>
done!<br>
### Level 6:<br>{: #level-6 }
"You can't stop me"<br>
username: natas6<br>
password: 7mhjtShJAcld2NYbKHEadnhEwRn2P8VT<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/710609c2-4b67-466b-937d-113a6841f383" /><br>
lets look an the source code:<br>
<img width="1077" height="576" alt="image" src="https://github.com/user-attachments/assets/e1d5c84c-1245-4a1b-91eb-c0d100a09e3b" /><br>
looks like the $secret must come from -> includes/secret.inc<br>
let's see if we can access this file:<br>
<img width="582" height="125" alt="image" src="https://github.com/user-attachments/assets/34006aad-07d0-4ef4-a363-0f9a0d8c518d" /><br>
yes we can! and we got the secret -> "FOEIUWGHFEEUHOFUOIU"<br>
why don't we submit it:<br>
<img width="646" height="241" alt="image" src="https://github.com/user-attachments/assets/fe1f6c2f-ca59-4a97-88c3-db76d9a2b9fd" /><br>
### Level 7:<br>{: #level-7 }
"I'm on fire!"<br>
username: natas7<br>
password: B1szg95UcTnrzwnF3i3TzYHlyYh8iBV0<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/2771c2de-504a-4d8e-a23c-7a8e5eaad439" /><br>
This is new...<br>
look what we got from the source page:<br>
<img width="1094" height="415" alt="image" src="https://github.com/user-attachments/assets/5631dbac-0ea3-47f5-a324-017120e46216" /><br>
The hint says that the password is in this file path -> /etc/natas_webpass/natas8<br>
and looks like this hrefs gives a variable "page" to the "index.php" page to return an html file:<br>
what would happen if we give "/etc/natas_webpass/natas8" as the path we what "index.php" to return?<br>
<img width="1100" height="255" alt="image" src="https://github.com/user-attachments/assets/27bb1d4f-1cbf-4172-a933-306feb28d249" /><br>
We would get the password for natas8!<br>
### Level 8:<br>{: #level-8 }
"To infinity and beyond!"<br>
username: natas8<br>
password: ugXL95KQmUAJJj6bMezOlBNDyI9Imwkc<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/a18a80c1-18e4-4943-927c-b4f66112daed" /><br>
another secret...<br>
source code:<br>
<img width="1082" height="622" alt="image" src="https://github.com/user-attachments/assets/483e0042-a412-4630-bc44-45019957ca8d" /><br>
we can see the encoded secret and we can see the encoding function, let's reveres this so we decode the $encodedSecret to get the plain text secret:<br>
so the regular function is doing: base64 -> reveres str -> binary to hex<br>
we need to do the opposite so: from binary to hex -> reveres str -> from base64<br>
This is the recipe and the output:<br>
<img width="1106" height="592" alt="image" src="https://github.com/user-attachments/assets/eddc93a6-fa99-4930-9fea-f37702737a89" /><br>
when we submit it ("oubWYf2kBq"):<br>
<img width="621" height="225" alt="image" src="https://github.com/user-attachments/assets/5d2082b8-bf82-4746-bb1a-2c47fe977aa8" /><br>
We get the next password!!!<br>
### Level 9:<br>{: #level-9 }
"Never say never"<br>
username: natas9<br>
password: UdxmI27dTaXmnd1rxKQTfws6jihTdcQ9<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/cc1ba990-e6e0-480e-81d5-b96433a1dca8" /><br>
source code:<br>
<img width="1062" height="583" alt="image" src="https://github.com/user-attachments/assets/8191838d-b72d-4d69-87c0-bce152285001" /><br>
this is probably the most vulnerable code possible:<br>
to prove it I have entered the input:<br>
<img width="432" height="56" alt="image" src="https://github.com/user-attachments/assets/598466ef-3d74-462e-a65b-2652e53e2f70" /><br>
and got:<br>
<img width="544" height="735" alt="image" src="https://github.com/user-attachments/assets/d6bd02f6-0416-4c3e-a345-9faba2b6369e" /><br>
but I will play their game and use the grep command given to me:<br>
I will submit this string -> "-r -E '\b[0-9a-zA-Z]{32}\b' * /etc ;"<br>
this will look for any sting that contains letters and numbers in the length of 32 (like the other passwords)<br>
in the etc directory (because this was where the password was in level 7 and i didn't want to search every file on the server even though i could)<br>
this is the output:<br>
<img width="828" height="599" alt="image" src="https://github.com/user-attachments/assets/ccdd8331-52c9-4089-a180-8c24c737560a" /><br>
we got the password for natas10<br>
### Level 10:<br>{: #level-10 }
"Smells like teen spirit"<br>
username: natas10<br>
password: EgjlkzB6E8LJyf2Obt4q7q4ewt5ZWSNv<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/f2e0e104-d005-4338-899f-1a6be21ac7f1" /><br>
let's hope it is more secure this time...<br>
<img width="1070" height="669" alt="image" src="https://github.com/user-attachments/assets/57a7dbd3-fa78-4e69-9d78-dc8acf2d3b4b" /><br>
ok looks like we need to get rid of the ";" from the last injection:<br>
but it still works:<br>
<img width="860" height="627" alt="image" src="https://github.com/user-attachments/assets/77830001-a4db-480c-8384-9620e14676b9" /><br>
maybe we were over qualified for the last level ¯\\_(ツ)_/¯<br>
### Level 11:<br>{: #level-11 }
"Welcome to the jungle"<br>
username: natas11<br>
password: VUMQDmuITOEHzhviLE5V0VG9cPMQkyxd<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/1edf62af-5acb-47d5-b786-b481420903d2" /><br>
looks like we can change the background color <br>
<img width="727" height="290" alt="image" src="https://github.com/user-attachments/assets/ac9d0601-ee21-4e42-9d95-3ba9db8d330e" /><br>
we do!<br>
<details>
  <summary>source code</summary><br>
        <img width="1026" height="901" alt="image" src="https://github.com/user-attachments/assets/0bbe193e-94e1-4c0b-b5cf-d8588e419818" /><br>
</details>
by this code when i send this:<br>
<img width="1205" height="175" alt="image" src="https://github.com/user-attachments/assets/9fd8d117-88e8-480b-a488-35f97d1bb18c" /><br>
what should be given back is the cookie when the values are as the default:<br>
<img width="434" height="19" alt="image" src="https://github.com/user-attachments/assets/e385b0fa-85cf-417d-a2ac-66c86353ef45" /><br>
so i wrote this:<br>
<img width="1100" height="500" alt="image" src="https://github.com/user-attachments/assets/299bc633-59b2-486e-b3c6-9d6c5905707d" /><br>
so this -> {"showpassword":"no","bgcolor":"#ffffff"}<br>
is the value of one side of the xor encryption (the plain text)<br>
to get the other side (the encrypted text) we will look at the cookie we got back:<br>
<img width="670" height="140" alt="image" src="https://github.com/user-attachments/assets/e2c2be04-6d5f-4b5a-b0c3-0b87a117be01" /><br>
EGAgHwQ1IxYYMSQYGSZxTUksPFVHYDEQCC0%2FGBlgaVVIJDURDSQ1VRY%3D<br>
this is of course after base 64 encoding so let's decode this:<br>
<img width="1100" height="500" alt="image" src="https://github.com/user-attachments/assets/ad9334f2-9aae-4f6e-81da-ab3597e58dcf" /><br>
now that we have the values before and after the xor function all we have to do is xor them a we will be left with the xor key.<br>
So i wrote this script:<br>
<img width="1100" height="200" alt="image" src="https://github.com/user-attachments/assets/f0ecf4b4-ad24-4c2d-bbf5-d157acb51399" /><br>
yes I used IDLE for a bit of extra challenge :)<br>
and this is the output:<br>
<img width="788" height="35" alt="image" src="https://github.com/user-attachments/assets/91607645-0026-47fd-8c6d-10ce7efad7c5" /><br>
clearly the repitting key is -> "kBSw"<br>
so now I can create my own cookie:<br>
<img width="521" height="491" alt="image" src="https://github.com/user-attachments/assets/dbee12db-1947-4dea-a854-27029dcb9547" /><br>
and put it in my next request:<br>
<img width="1211" height="206" alt="image" src="https://github.com/user-attachments/assets/5b695254-a5ac-43dc-a012-1d160b622f19" /><br>
So we get this:<br>
<img width="652" height="270" alt="image" src="https://github.com/user-attachments/assets/c3e2aa91-4601-4ae3-a4ed-a87023a41c19" /><br>
We should have a cookie party<br>
### Level 12:<br>{: #level-12 }
"Don't stop me now"<br>
username: natas12<br>
password: EAGkE8uzFTxeoTT2mMst9Xy7PX6guEng<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/6be2a730-37f4-44ff-a362-f96fdca20316" /><br>
looks like we can upload jpeg files now<br>
<details>
  <summary>source code</summary><br>
        <img width="704" height="625" alt="image" src="https://github.com/user-attachments/assets/72e0ca1e-207a-4a79-8422-b3791d7a9d0e" /><br>
</details>
lets try and upload a web shell.<br>
looks like it will give us an href to access our webshell after uploading so we don't have tow worrie about finding it.<br>
I created the webshell by taking the vulnerable source code from level 9 and making it event more vulnerable:<br>
<img width="800" height="576" alt="image" src="https://github.com/user-attachments/assets/61bcaa5c-31a7-4580-b45b-8848de12dd96" /><br>
let's upload it:<br>
<img width="642" height="182" alt="image" src="https://github.com/user-attachments/assets/9d423575-f431-4dc8-a5a6-4961c2e49e9b" /><br>
and it didn't work:<br>
<img width="273" height="230" alt="image" src="https://github.com/user-attachments/assets/a0dda0a1-8178-406e-80e7-454c4b8f0b5f" /><br>
looks like i missed a part in the source code that changes the file extension to ".jpg" and this is a problem<br>
<img width="480" height="45" alt="image" src="https://github.com/user-attachments/assets/fe8b9edf-eebd-4363-983d-e59861c5db2d" /><br>
looks like it takes the file extension from the given upload name:<br>
<img width="582" height="125" alt="image" src="https://github.com/user-attachments/assets/4cd95adf-794f-4fa5-8f1d-cb42adf824f8" /><br>
let's look at the upload request:<br>
<img width="1100" height="370" alt="image" src="https://github.com/user-attachments/assets/49f90293-5b07-4686-9c8e-947388925b67" /><br>
here is the problem! let's change the ".jpg" to ".php" and send<br>
<img width="648" height="169" alt="image" src="https://github.com/user-attachments/assets/5ca918b1-fe23-4523-be0f-d47a10a3d3c4" /><br>
it worked!<br>
we now have our webshell, excuse me for not changing the txt from level 9 :)<br>
I'm going to run this command -> ` grep -r -E '\b[0-9a-zA-Z]{32}\b' * /etc ;`<br>
because if it ain't broken don't fix it<br>
<img width="456" height="49" alt="image" src="https://github.com/user-attachments/assets/d4677097-5f71-43c1-90b2-0d2e9def36a4" /><br>
and we found our next password!<br>
### Level 13:<br>{: #level-13 }
"Surf the web"<br>
username: natas13<br>
password: g8ba0olAzaSJuyS4gnmbdVVigAICLG1k<br>
<img width="1917" height="935" alt="image" src="https://github.com/user-attachments/assets/2748675d-ab0b-445e-93af-c1a717cdbd96" /><br>
<details>
  <summary>source code</summary><br>
        <img width="711" height="755" alt="image" src="https://github.com/user-attachments/assets/eaac970c-faad-4021-8d9f-5d9c99f6775f" /><br>
</details>
this looks a problem<br>
```
else if (! exif_imagetype($_FILES['uploadedfile']['tmp_name'])) {
        echo "File is not an image";
}
```
lets read about this command<br>
<https://www.php.net/manual/en/function.exif-imagetype.php><br>
this site says that:<br>
<img width="565" height="58" alt="image" src="https://github.com/user-attachments/assets/4ffa17a1-8690-4c5f-b82c-53700b4c675e" /><br>
let's read about jpg signature:<br>
in [wikipedia](https://en.wikipedia.org/wiki/List_of_file_signatures) I found this:<br>
<img width="954" height="144" alt="image" src="https://github.com/user-attachments/assets/f92d3a08-67fc-4f6a-926c-cb248025d134" /><br>
lets try and add it to my webshell file from last level<br>
<img width="637" height="203" alt="image" src="https://github.com/user-attachments/assets/3bfc82a4-9a78-4225-929a-6f558016a1ee" /><br>
it didn't work :(<br>
since you aren't supposed to open .jpg files with notepad let's try and use IDLE:<br>
<img width="678" height="586" alt="image" src="https://github.com/user-attachments/assets/e2bed258-dbf6-4d4d-9034-b80b19405121" /><br>
this gave me a file to upload:<br>
<img width="856" height="556" alt="image" src="https://github.com/user-attachments/assets/54474b84-fe0a-4224-97a3-b702b50e768b" /><br>
of course i will change the ".jpg" to ".php"<br>
<img width="638" height="217" alt="image" src="https://github.com/user-attachments/assets/96042f5d-9132-426d-a902-65bcb1dfcbee" /><br>
we have a webshell!<br>
again I will use: `grep -r -E '\b[0-9a-zA-Z]{32}\b' /etc`<br>
and we found it!<br>
<img width="432" height="45" alt="image" src="https://github.com/user-attachments/assets/e3b68734-ae83-404c-867b-53ba061e9d9e" /><br>
### Level 14:<br>{: #level-14 }
"Who lives in a pineapple under the sea?"<br>
username: natas14<br>
password: A0xXu2x9FW8rb8OSQ4ei6n5VBbLUz8h8<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/d958d829-850e-4387-832a-53adbb9f5857" /><br>
<details>
  <summary>source code</summary><br>
        <img width="1063" height="648" alt="image" src="https://github.com/user-attachments/assets/1d07d645-5430-482c-818d-20003b766a13" /><br>
</details>
A query to check if username and password exists and all we are checking is for anything to return<br>
this is mysql so "#" is the char to use to comment out the rest of the query<br>
<img width="645" height="224" alt="image" src="https://github.com/user-attachments/assets/b5253d4b-7c7d-48ea-93e0-362a458b6765" /><br>
this shuold do the job...<br>
<img width="640" height="188" alt="image" src="https://github.com/user-attachments/assets/01b3f083-55de-4fbf-ac74-80071adc1870" /><br>
nice!<br>
### Level 15:<br>{: #level-15 }
"See you later alligator!"<br>
username: natas15<br>
password: GB6USCJYJjwLyYhZUNkE1NwDueiTow6g<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/aaf341f5-b215-42bb-80c5-3a8661180ed3" /><br>
checking if user exists<br>
<details>
  <summary>source code</summary><br>
        <img width="1087" height="839" alt="image" src="https://github.com/user-attachments/assets/baffdb85-822b-4431-b3af-2821592b5c57" /><br>
</details>
all we are able to know is if the user exists or not or if there was an error with the query<br>
the request:<br>
<img width="757" height="287" alt="image" src="https://github.com/user-attachments/assets/60ad49fd-1965-47ff-ad9f-19337029ed60" /><br>
i chose to solve it using this SUBSTRING, this gives me the ability to check for specific parts in the "username" and "password" fields.<br>
So I can now figure out one char at a time the right password.<br>
but first I need to check which username has the password in the format we need (length 32 like the other passwords)<br>
i used the burp suite extension to copy the values as python request:<br>
<img width="724" height="70" alt="image" src="https://github.com/user-attachments/assets/9c2619a1-feba-426f-840d-de4293ca571e" /><br>
so I made this script<br>
<img width="1100" height="530" alt="image" src="https://github.com/user-attachments/assets/e483ae4e-3e14-4816-a194-17c6c477ab25" /><br>
and got this username:<br>
<img width="67" height="83" alt="image" src="https://github.com/user-attachments/assets/0ac8b84d-cf9a-4513-966d-3158d2dfea7e" /><br>
should have seen this one coming...<br>
so now i can use this script:<br>
<img width="1100" height="550" alt="image" src="https://github.com/user-attachments/assets/36447313-e908-400f-b51c-5aba147fd563" /><br>
and get the password!<br>
<img width="286" height="48" alt="image" src="https://github.com/user-attachments/assets/ea4c945e-315f-49ad-a35a-6ccbe16c0306" /><br>
### Level 16:<br>{: #level-16 }
"Feel the magic in the air"<br>
username: natas16<br>
password: Xm6XEeRN3zsGjRDqBPmuqAVV65k7e3Gb<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/d06045fe-b91e-4346-9952-bef3ba377f6d" /><br>
<details>
  <summary>source code</summary><br>
        <img width="1085" height="682" alt="image" src="https://github.com/user-attachments/assets/7a5d4468-6ced-4022-8e9e-ce5337ecb60e" /><br>
</details>
after researching a lot a Realized that the regex misses banning "$" and "()"<br>
so if I do something like this:<br>
<img width="644" height="272" alt="image" src="https://github.com/user-attachments/assets/25bac6d6-7f77-4b62-a8f6-8fe0bc9ac7a3" /><br>
the echo command would run and the output would be used for the grep:<br>
<img width="637" height="334" alt="image" src="https://github.com/user-attachments/assets/d78f930d-a8f7-48f6-a8bd-e1562f243147" /><br>
using this logic i chose a word I know is in the dictionary.txt -> "August"<br>
and used this as input: `$(grep -E ^{guess}.* /etc/natas_webpass/natas17)August`<br>
if the word August would return i know that grep command returned nothing so the guess i wrong<br>
and if not i know that the grep found a match in the file that would have the password and I can move on to the next letter <br>
so again I wrote a script:<br>
<img width="1100" height="500" alt="image" src="https://github.com/user-attachments/assets/8d58b0c1-b103-45ec-afaf-e63b030f2970" /><br>
and running it:<br>
<img width="429" height="531" alt="image" src="https://github.com/user-attachments/assets/83de0669-bb9c-444a-bc83-55d0676a679a" /><br>
Gave me this beautiful triangle and the password!<br>
### Level 17:<br>{: #level-17 }
"Life is like a box of chocolates"<br>
username: natas17<br>
password: KLdAM3VZux8o6TbkbhuaG5KtYjI77tfx<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/f0d6ea24-66a8-4037-ac22-3c6dc179c15e" /><br>
<details>
  <summary>source code</summary><br>
        <img width="1076" height="843" alt="image" src="https://github.com/user-attachments/assets/8f591aa0-767a-4fea-87af-aefb36547b4a" /><br>
</details>
this looks familiar from level 15...<br>
except this time the echos are commented out :(<br>
I chose to do it with SLEEP command in mysql.<br>
The logic is that i check each letter at a time with SUBSTRING like I did in level 15<br>
but this time if the letter is right i make the server sleep before answering<br>
this way i know that when the server takes longer to respond it means the letter is right<br>
so I made this script:<br>
<img width="1100" height="680" alt="image" src="https://github.com/user-attachments/assets/e80e55c7-a21a-419d-b142-19d3ed7dd9ff" /><br>
and when i ran it (it worked better in the cmd):<br>
<img width="307" height="78" alt="image" src="https://github.com/user-attachments/assets/ca414fa7-1c33-4beb-9610-2d4a0e573022" /><br>
I got the password to natas18!<br>
### Level 18:<br>{: #level-18 }
"Good things come to those who wait"<br>
username: natas18<br>
password: fDGn2A6Gsc0BUp3bZw0RNXpg0PZt40op<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/5795abf2-28e9-42d1-aa7e-74fe760c532c" /><br>
<details>
  <summary>source code</summary><br>
        <img width="551" height="790" alt="image" src="https://github.com/user-attachments/assets/fed2e07b-6d1b-42cb-93d9-80e64255c12d" /><br>
</details>
looks like no metter what i put in i get this back:<br>
<img width="628" height="185" alt="image" src="https://github.com/user-attachments/assets/12bc77a3-49a0-4c3a-ace2-36704fd46b54" /><br>
lets look at the message in burp suite:<br>
<img width="762" height="208" alt="image" src="https://github.com/user-attachments/assets/718dc970-b999-4ffd-806e-6d366f23005c" /><br>
looks like we can just change our cookie and maybe fine a working admin session!<br>
so i wrote this script:<br>
<img width="1100" height="290" alt="image" src="https://github.com/user-attachments/assets/844ea511-686a-4b6c-897d-2b179b38823a" /><br>
that will check every session id possible and more :) and try to find a session where admin is logged in.<br>
and we found it!<br>
<img width="115" height="30" alt="image" src="https://github.com/user-attachments/assets/e6621c9c-5765-47a2-863d-d37a8d53134e" /><br>
now all i have to do is send this message:<br>
<img width="1100" height="165" alt="image" src="https://github.com/user-attachments/assets/c3280584-bfde-4b70-90ee-0b224963c9dd" /><br>
and we got it!<br>
<img width="644" height="223" alt="image" src="https://github.com/user-attachments/assets/2dd4c20d-0bea-48bd-9c19-c72684e60421" /><br>
### Level 19:<br>{: #level-19 }
"Wax on, wax off"<br>
username: natas19<br>
password: qvwtMqAcVSBlf7HE3sw9pljhqqPF9MMT<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/464cce08-b6d1-4071-b977-a48660e54f32" /><br>
it tells us that this uses the same source code as the last one and doesn't give us the source code like the other level.<br>
let's guess and see what happens...<br>
<img width="631" height="318" alt="image" src="https://github.com/user-attachments/assets/5d9e68ea-9d6d-4173-9b42-20b8d6f63891" /><br>
we got this again:<br>
<img width="633" height="231" alt="image" src="https://github.com/user-attachments/assets/99f44c92-e4dc-40d2-accb-0d8ae72098b8" /><br>
let's see what cookie we got this time<br>
<img width="267" height="51" alt="image" src="https://github.com/user-attachments/assets/479ae2c1-1c10-4f75-a7d0-8edbb967cbd9" /><br>
some random value...<br>
but maybe not so random, this looks like hex value let put it in the cyber chef:<br>
<img width="771" height="572" alt="image" src="https://github.com/user-attachments/assets/58e6d989-08bf-44f9-8c71-dd03ea727237" /><br>
interesting<br>
let's write a script:<br>
<img width="1100" height="360" alt="image" src="https://github.com/user-attachments/assets/bf1ffca0-dacc-44ae-b410-653e4400f576" /><br>
it is basically the same as the last one except for the line I marked where I a changed the value to be the hex value of "<number>-admin"<br>
and when I ran it:<br>
<img width="122" height="23" alt="image" src="https://github.com/user-attachments/assets/560bf09a-210e-4f30-8bed-212da6f0d483" /><br>
all we need to do is calculate the value we need to change the cookie to be:<br>
<img width="746" height="537" alt="image" src="https://github.com/user-attachments/assets/836f8930-f3f7-4588-a929-58cb36fc7e3a" /><br>
or I could have printed it in the code if i was smarter😒<br>
and send the request:<br>
<img width="1100" height="230" alt="image" src="https://github.com/user-attachments/assets/8bd4b320-b7ad-4c45-927b-8cc4e40b7185" /><br>
and i got it!<br>
<img width="644" height="361" alt="image" src="https://github.com/user-attachments/assets/ab70edab-6e36-4b9b-9d6a-2614ab8f6d10" /><br>
### Level 20:<br>{: #level-20 }
"You’re a wizard, Harry"<br>
username: natas20<br>
password: slOKYGsjlJhaqKliGvrgWAzln0JyrWao<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/ee362d32-2e17-4884-8163-bd98580bd381" /><br>
<details>
  <summary>source code</summary><br>
        <img width="880" height="905" alt="image" src="https://github.com/user-attachments/assets/c29250f6-9ba2-48d9-a76c-299131143128" />
        <img width="886" height="908" alt="image" src="https://github.com/user-attachments/assets/4e6b5290-8270-4460-bf9e-f3ff44b25612" />
</details>
Like the previous challenges I don't see any way of altering the value in $_SESSION["admin"] to make it 1.<br>
means that I have to find an already existing admin session and using it.<br>
after many tries a never found any similarities between sids or any piece of knowledge about how the sid is being generated.<br>
so i started looking more at the source code wand found a problem in the "myread" and "mywrite" functions:<br>
<img width="862" height="373" alt="image" src="https://github.com/user-attachments/assets/2518adc1-a9a3-4545-beb3-6d16a1b1a8a0" /><br>
we can see here that the myread functions reads the session file and parses the data back to keys by:<br>
1. splitting the data to array based on new lines ("\n")<br>
2. splitting each value in the array to key and value based on space (" ")<br>

We can see in the my write function:<br>
<img width="899" height="373" alt="image" src="https://github.com/user-attachments/assets/4524fe85-c9cb-4c70-a67f-2930c98e560c" /><br>
It will basically write whatever we put in "name" key to the file<br>
So I started by typing in the text box:<br>
<img width="690" height="265" alt="image" src="https://github.com/user-attachments/assets/0c7d7604-f43c-4509-9812-76c8b550cc8b" /><br>
and the refreshing the page but it didn't work 😒.<br>
I didn't know what the problem was until i played around in the cybercheff with the url encoding and accidentally pressed the ENTER key on my keyboard.<br>
and the i noticed that is produced a different encoding then the \n encoding I send with my current strategy.<br>
so I tried sending the new url encoding:<br>
<img width="725" height="547" alt="image" src="https://github.com/user-attachments/assets/9f7c3d37-2ec4-4975-9128-a10b6044a59a" /><br>
this time I chose the  value in the burp suit of course:<br>
<img width="1050" height="230" alt="image" src="https://github.com/user-attachments/assets/92731164-c1f5-4354-9fa1-bd173c3c459f" /><br>
And yes I also chose to use the sid "admin" for this just cause I can:<br>
so course I refreshed the page and change the sid to "admin" again:<br>
<img width="1050" height="155" alt="image" src="https://github.com/user-attachments/assets/bbcf175f-674e-4d5f-a449-826d9f8eb340" /><br>
And it workedddd!!!!<br>
<img width="690" height="309" alt="image" src="https://github.com/user-attachments/assets/6fefd235-9847-4292-bf2e-c12222bf4801" /><br>
### Level 21:<br>{: #level-21 }
"With great power comes great responsibility."<br>
username: natas21<br>
password: 7meHZ1l2zPoK2v1qfTUxq4Ydfja4UlmU<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/88f8f059-b07f-4565-97b5-8df94f3daaea" /><br>
<details>
  <summary>source code</summary><br>
        <img width="794" height="271" alt="image" src="https://github.com/user-attachments/assets/9cfe39ab-4d8e-48ac-a322-fb6b86bdb37b" />
</details>
this time we have 2 sites 😎:<br>
lets see the second one:<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/4b712365-0402-4396-9888-5e8133666bed" /><br>
<details>
  <summary>source code of the second site</summary><br>
        <img width="953" height="679" alt="image" src="https://github.com/user-attachments/assets/3bf95e73-54c6-4b78-801f-42f45264fe48" />
</details>
based on the source code of the second site looks like i can pass any key in the post request and it will be added as key to the session.<br>
I want to try to pass an admin key...<br>
so this is the post request sent by the second site when I press the "update" button:<br>
<img width="1050" height="240" alt="image" src="https://github.com/user-attachments/assets/9dcce8b6-18fc-41a9-b623-c82846745a7d" /><br>
And i will add the admin key:<br>
<img width="1050" height="238" alt="image" src="https://github.com/user-attachments/assets/6710bd43-991a-4935-89cb-d0bea21060a2" /><br>
and i changed the sid to "admin" cause i can 🙃<br>
now I refreshed the first site and choose the "admin" session:<br>
<img width="1050" height="182" alt="image" src="https://github.com/user-attachments/assets/dabae117-b6df-4126-902b-d526e5429830" /><br>
yesss it worked:<br>
<img width="638" height="290" alt="image" src="https://github.com/user-attachments/assets/a957ee38-78cd-4f46-ad6a-1ca326bdb1c0" /><br>
### Level 22:<br>{: #level-22 }
"May the Force be with you"<br>
username: natas22<br>
password: 964laB0r7TuDqJj5b3HFtwsQoc0GhjBF<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/e0fae498-5524-4f2d-8772-d1505d65931a" /><br>
<details>
  <summary>source code</summary><br>
        <img width="1000" height="620" alt="image" src="https://github.com/user-attachments/assets/a82380e2-1870-4dda-bee2-b1447eb35bec" />
</details>
looks like all we have to do is add send in the GET request the key "revelio", like this:<br>
<img width="380" height="33" alt="image" src="https://github.com/user-attachments/assets/ab4ca7ab-8602-452a-9821-a84f9427a8dc" /><br>
but this looks like it doesn't do anything, the screen stays the same:<br>
<img width="650" height="149" alt="image" src="https://github.com/user-attachments/assets/6c78f879-a339-4c5f-ac2b-0be7d5561ecf" /><br>
but if we look at the first path of the source code we will se this lines:<br>
<img width="693" height="97" alt="image" src="https://github.com/user-attachments/assets/67a2c4ff-64b3-4f68-bc86-63b9f94881b4" /><br>
looks like if we are not admins it just sends an empty GET request so it will refresh the page.<br>
but luckily the burp suit saves the http responses history and if we look at it we will see:<br>
<img width="1050" height="505" alt="image" src="https://github.com/user-attachments/assets/198403e9-b6ce-4336-a837-dd077930a224" /><br>
A response with the credentials to natas23 !!!<br>
### Level 23:<br>{: #level-23 }
"Just do it"<br>
username: natas23<br>
password: CH1OBxJy8uAxMM15Nx6VXSMwcJbBbnS5<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/b6436ef2-2738-4d78-8055-34d1f4ff5dbb" /><br>
<details>
  <summary>source code</summary><br>
        <img width="654" height="190" alt="image" src="https://github.com/user-attachments/assets/639b9a97-535d-4c55-9247-ad4e1d082d2f" />
</details>
ok, first of all i need to learn what is the command "strstr":<br>
I found this site -> <https://www.php.net/manual/en/function.strstr.php><br>
and it says:<br>
<img width="871" height="167" alt="image" src="https://github.com/user-attachments/assets/85c12f0f-8de8-4880-a827-b3fd0481a14c" /><br>
so basically my password needs to contain the string "iloveyou", i can do it!<br>
and then it needs to be bigger then 10???<br>
i thought that maybe it means the length of the string so I tried "iloveyouiloveyou", but it didn't work:<br>
<img width="631" height="238" alt="image" src="https://github.com/user-attachments/assets/1284be46-a3f9-41df-8320-fe3b37485a2b" /><br>
so it was time to learn on the internet...<br>
I came across -> <https://stackoverflow.com/questions/9257685/weird-php-string-integer-comparison-and-conversion><br>
It said the this thing happened to him:<br>
<img width="737" height="264" alt="image" src="https://github.com/user-attachments/assets/a306c65a-4a97-4a59-8418-8822f8d359b8" /><br>
maybe I can use it!<br>
what if i try this:<br>
<img width="633" height="213" alt="image" src="https://github.com/user-attachments/assets/69ee63b4-a46c-4b81-a5f6-08330f59eaf3" /><br>
it worked!!!<br>
<img width="632" height="279" alt="image" src="https://github.com/user-attachments/assets/81f8f47c-aa23-4bf3-8b85-3d98095cfde2" /><br>
probably some kind of weird handling of str compared to int by php🤷‍♂️<br>
### Level 24:<br>{: #level-24 }
"Jingle bells, jingle bells, Jingle all the way!"<br>
username: natas24<br>
password: shlL4BvOtawNCd81dwdKRHFzmTEjYYQX<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/e4709c9a-b731-42f8-b152-cd5e7f6dd2a8" /><br>
<details>
  <summary>source code</summary><br>
        <img width="534" height="193" alt="image" src="https://github.com/user-attachments/assets/40176871-f66e-429d-8d5c-3bb9d0c635c4" />
</details>
ok let's find vulnerabilities in strcmp:<br>
I found this site -> <https://x7331.gitbook.io/boxes/tl-dr/web/authentication/php-strcmp><br>
with this in it:<br>
<img width="787" height="257" alt="image" src="https://github.com/user-attachments/assets/55258caa-8082-45e9-9947-b664ac5ebc14" /><br>
This sounds exactly like our scenario right now...<br>
lets try:<br>
<img width="415" height="42" alt="image" src="https://github.com/user-attachments/assets/bcfe6f2a-2d52-4ca6-aa15-3724c0d81c10" /><br>
<img width="654" height="340" alt="image" src="https://github.com/user-attachments/assets/a5e2b641-8d21-4cfb-a5f8-b470a9f52356" /><br>
fun!<br>
### Level 25:<br>{: #level-25 }
"I ain't reading all that"<br>
username: natas25<br>
password: UJEF5OAHF1eW3lqkpdCDM7ow4syzh4oo<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/d92804a0-95ee-42ee-b41e-d1f28de57852" />
<details>
  <summary>source code</summary><br>
        <img width="610" height="741" alt="image" src="https://github.com/user-attachments/assets/5d067f1b-0aa3-4411-8bc3-b935ad18d348" />
        <img width="617" height="279" alt="image" src="https://github.com/user-attachments/assets/95ca73fa-5434-4683-8719-1b81973d7f8a" />
</details>
ok so now i don't see any way of the site telling us what the password for natas26 is. we will need to dig through the files and find it ourself!<br>
looks like the most important thing in the source code is the safeinclude function:<br>
<img width="466" height="384" alt="image" src="https://github.com/user-attachments/assets/022df51c-0852-4f81-8e87-65bcb7177774" /><br>
we can see it is being called by the setLanguage and its input is the value we put in "lang".<br>
first vulnerability I see is the "pass traversal handling" at the start of the "safeinclude" function<br>
it just super easy to bypass.<br>
its just removes any "../" in the string we put, but it does it only one time.<br>
so if we input "..././" it will remove the "../" and leave "../" after it:<br>
<img width="196" height="240" alt="image" src="https://github.com/user-attachments/assets/0039440b-80e2-406d-a09f-74a475b7bf29" /><br>
here is a proof of it working:<br>
<img width="1100" height="740" alt="image" src="https://github.com/user-attachments/assets/62cb6a0d-af6c-435c-b421-14f92b10b39d" /><br>
i can even read the session logs by checking my session id in the cookies:<br>
<img width="205" height="57" alt="image" src="https://github.com/user-attachments/assets/a395622c-bfdc-45c9-9903-004f857d2fc1" /><br>
and by the path we can see in the "logRequest" function:<br>
<img width="541" height="122" alt="image" src="https://github.com/user-attachments/assets/271abdef-ff92-45e2-bf44-2604c53473cf" /><br>
path traversal our way to reading the file:<br>
<img width="1100" height="552" alt="image" src="https://github.com/user-attachments/assets/b225cf71-907a-4f5c-9806-083ada54b7d2" /><br>
now I was stuck because I could read any file i want, even the etc/passwd:<br>
<img width="1100" height="972" alt="image" src="https://github.com/user-attachments/assets/7d4c86ae-d27b-4e28-98f7-ae418cab0390" /><br>
But i can't access any file over "natas_webpass" directory because of this:<br>
<img width="442" height="87" alt="image" src="https://github.com/user-attachments/assets/5dc9917b-b434-4f0e-bcb1-58500a6282b9" /><br>
until i stambled across this site -> <https://www.vulnsy.com/cheat-sheets/lfi><br>
in which i found this:<br>
<img width="1100" height="148" alt="image" src="https://github.com/user-attachments/assets/d028544a-504a-4a69-8bc7-d03f55f7c1bb" /><br>
this gave me an idea because our site also logs the user agent I send it:<br>
<img width="595" height="128" alt="image" src="https://github.com/user-attachments/assets/bba7c008-45e8-4950-be4f-fdd9762f675f" /><br>
so i tried it, first we change the "User-Agent" field using burp suite:<br>
<img width="1100" height="190" alt="image" src="https://github.com/user-attachments/assets/86e05943-1d5c-4f99-a7ab-dc6f45fec8fc" /><br>
pay attention to the value I pass in "lang" as it needs to be something that will trigger the logging function!<br>
now we have a web shell!<br>
<img width="1100" height="684" alt="image" src="https://github.com/user-attachments/assets/37753b55-fca2-433f-8687-6d473ca64de9" /><br>
all we need to do now is read the "/etc/natas_webpass/natas26" file and find the password:<br>
<img width="1100" height="740" alt="image" src="https://github.com/user-attachments/assets/b5eddaa4-dcdc-481f-9454-9011628e255a" /><br>
yesssss!<br>
### Level 26:<br>{: #level-26 }
"veni vidi vici"<br>
username: natas26<br>
password: 3CApdpjqI4UYPxY8mHQWUdFPGH9BoUTT<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/e45685e7-aaa8-45a1-8972-e643165ebea1" />
<details>
  <summary>source code</summary><br>
        <img width="729" height="719" alt="image" src="https://github.com/user-attachments/assets/e1967773-bd54-4889-983c-38a255028475" />
        <img width="732" height="804" alt="image" src="https://github.com/user-attachments/assets/4f790891-81bb-43d0-8588-8b99447ef490" />
        <img width="726" height="338" alt="image" src="https://github.com/user-attachments/assets/16043cb5-421e-4bb5-b2e3-ad1319b65b4c" />
</details>
every time i press the "DRAW" button it sends the 2 points i input and connects them with a red line.<br>
this lines are stored in the cookie "drawing" as base64 and serialized and every request the are being sent so we can create drawings like this:<br>
<img width="631" height="510" alt="image" src="https://github.com/user-attachments/assets/5e6acb8b-7bf9-4bc8-b9b3-859083788829" /><br>
<details>
  <summary>what the cookie needs to be</summary>
  <pre><code>drawing = YToxOTp7aTowO2E6NDp7czoyOiJ4MSI7czoyOiIyNSI7czoyOiJ5MSI7czoyOiI1MCI7czoyOiJ4MiI7czoyOiIyNSI7czoyOiJ5MiI7czozOiIxNTAiO31pOjE7YTo0OntzOjI6IngxIjtzOjI6IjI1IjtzOjI6InkxIjtzOjM6IjEwMCI7czoyOiJ4MiI7czoyOiI2NSI7czoyOiJ5MiI7czozOiIxMDAiO31pOjI7YTo0OntzOjI6IngxIjtzOjI6IjY1IjtzOjI6InkxIjtzOjI6IjUwIjtzOjI6IngyIjtzOjI6IjY1IjtzOjI6InkyIjtzOjM6IjE1MCI7fWk6MzthOjQ6e3M6MjoieDEiO3M6MzoiMTAwIjtzOjI6InkxIjtzOjM6IjE1MCI7czoyOiJ4MiI7czozOiIxNDAiO3M6MjoieTIiO3M6MzoiMTUwIjt9aTo0O2E6NDp7czoyOiJ4MSI7czozOiIxMDAiO3M6MjoieTEiO3M6MzoiMTAwIjtzOjI6IngyIjtzOjM6IjE0MCI7czoyOiJ5MiI7czozOiIxMDAiO31pOjU7YTo0OntzOjI6IngxIjtzOjM6IjEwMCI7czoyOiJ5MSI7czoyOiI1MCI7czoyOiJ4MiI7czozOiIxNDAiO3M6MjoieTIiO3M6MjoiNTAiO31pOjY7YTo0OntzOjI6IngxIjtzOjM6IjEwMCI7czoyOiJ5MSI7czoyOiI1MCI7czoyOiJ4MiI7czozOiIxMDAiO3M6MjoieTIiO3M6MzoiMTUwIjt9aTo3O2E6NDp7czoyOiJ4MSI7czozOiIxNzUiO3M6MjoieTEiO3M6MjoiNTAiO3M6MjoieDIiO3M6MzoiMTc1IjtzOjI6InkyIjtzOjM6IjE1MCI7fWk6ODthOjQ6e3M6MjoieDEiO3M6MzoiMjUwIjtzOjI6InkxIjtzOjI6IjUwIjtzOjI6IngyIjtzOjM6IjI1MCI7czoyOiJ5MiI7czozOiIxNTAiO31pOjk7YTo0OntzOjI6IngxIjtzOjM6IjI1MCI7czoyOiJ5MSI7czozOiIxNTAiO3M6MjoieDIiO3M6MzoiMjkwIjtzOjI6InkyIjtzOjM6IjE1MCI7fWk6MTA7YTo0OntzOjI6IngxIjtzOjM6IjE3NSI7czoyOiJ5MSI7czozOiIxNTAiO3M6MjoieDIiO3M6MzoiMjE1IjtzOjI6InkyIjtzOjM6IjE1MCI7fWk6MTE7YTo0OntzOjI6IngxIjtzOjM6IjMzMCI7czoyOiJ5MSI7czozOiIxNTAiO3M6MjoieDIiO3M6MzoiMzU1IjtzOjI6InkyIjtzOjM6IjE1MCI7fWk6MTI7YTo0OntzOjI6IngxIjtzOjM6IjMzMCI7czoyOiJ5MSI7czoyOiI1MCI7czoyOiJ4MiI7czozOiIzNTUiO3M6MjoieTIiO3M6MjoiNTAiO31pOjEzO2E6NDp7czoyOiJ4MSI7czozOiIzMzAiO3M6MjoieTEiO3M6MjoiNTAiO3M6MjoieDIiO3M6MzoiMzIwIjtzOjI6InkyIjtzOjI6Ijc1Ijt9aToxNDthOjQ6e3M6MjoieDEiO3M6MzoiMzMwIjtzOjI6InkxIjtzOjM6IjE1MCI7czoyOiJ4MiI7czozOiIzMjAiO3M6MjoieTIiO3M6MzoiMTI1Ijt9aToxNTthOjQ6e3M6MjoieDEiO3M6MzoiMzIwIjtzOjI6InkxIjtzOjI6Ijc1IjtzOjI6IngyIjtzOjM6IjMyMCI7czoyOiJ5MiI7czozOiIxMjUiO31pOjE2O2E6NDp7czoyOiJ4MSI7czozOiIzNTUiO3M6MjoieTEiO3M6MjoiNTAiO3M6MjoieDIiO3M6MzoiMzY1IjtzOjI6InkyIjtzOjI6Ijc1Ijt9aToxNzthOjQ6e3M6MjoieDEiO3M6MzoiMzU1IjtzOjI6InkxIjtzOjM6IjE1MCI7czoyOiJ4MiI7czozOiIzNjUiO3M6MjoieTIiO3M6MzoiMTI1Ijt9aToxODthOjQ6e3M6MjoieDEiO3M6MzoiMzY1IjtzOjI6InkxIjtzOjM6IjEyNSI7czoyOiJ4MiI7czozOiIzNjUiO3M6MjoieTIiO3M6MjoiNzUiO319
</code></pre>
</details>
ok lets solve this level:<br>
the only thing I thought might be helpfull in the source code is this:<br>
<img width="448" height="461" alt="image" src="https://github.com/user-attachments/assets/6cc3066a-e6a1-41f9-b8e5-4aefeafbc318" /><br>
but nothing calls this class in the source code so I can't use it, or can I?<br>
I found this site: <https://www.sonarsource.com/blog/php-object-injection><br>
it says that using unserialize() could be unprotected because an attacker can use it to call functions using crafted payloads.<br>
This is called "object injection"<br>
We can see that our source code does use unserialize() so we are going to try object injection right now<br>
I build this recreation of the Logger class in a sandbox so i can print the serialized object i will be needed to paste as the cookie in our requests<br>
<img width="1050" height="570" alt="image" src="https://github.com/user-attachments/assets/34096b6c-6e6c-495f-ae9f-1c6d20b08b93" /><br>
* important to notice that this need to work thanks to the _destruct() in the Logger class because it runs every time the class is called<br>
now all we need to do is to run the code:<br>
<img width="1050" height="125" alt="image" src="https://github.com/user-attachments/assets/00e6f273-6483-488c-83a8-a3eee84e2458" /><br>
paste the serialized value in the drawing cookie<br>
* we need to pay attention that we take the based64 value and that it is an array so we won't have problems in the storeData() function<br>
<img width="1050" height="200" alt="image" src="https://github.com/user-attachments/assets/399ffa69-c164-43c8-85f5-b3da45d812c1" /><br>
then ask for the file we created:<br>
<img width="617" height="89" alt="image" src="https://github.com/user-attachments/assets/c8281b8a-92b2-4770-80f2-c05759669698" /><br>
now let's put in "exitMsg" something more usefull:<br>
<img width="666" height="358" alt="image" src="https://github.com/user-attachments/assets/f9cb1cb4-da12-46ae-9256-cd683ba9faea" /><br>
webshell :)<br>
<details>
  <summary>I did the steps from earlier</summary><br>
        ran the code:<br>
        <img width="1050" height="585" alt="image" src="https://github.com/user-attachments/assets/875e2f44-a4da-434e-a961-5fb706750ead" /><br>
        and put it as the cookie<br>
        <img width="1050" height="210" alt="image" src="https://github.com/user-attachments/assets/3ab80d9b-380a-4671-b79c-c38e71a753fe" /><br>
</details>
now we have webshell:<br>
<img width="878" height="305" alt="image" src="https://github.com/user-attachments/assets/64922b7e-ba51-4835-9c83-0b98fce8d220" /><br>
let's run: "cat /etc/natas_webpass/natas27"<br>
<img width="1039" height="312" alt="image" src="https://github.com/user-attachments/assets/d34f7b2f-e932-458b-8540-7fddbf3fcbfe" /><br>
### Level 27:<br>{: #level-27 }
"Livin’ la vida loca"<br>
username: natas27<br>
password: mj2mBEPWycXTTg5BXYT7UPXgXHx5hjvV<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/3e22d101-6a2d-4ef9-9352-3413ab51df62" />
<details>
  <summary>source code</summary><br>
        <img width="1007" height="928" alt="image" src="https://github.com/user-attachments/assets/dc28f2ae-d2c1-4c9b-b8e4-34f01dc05007" />
        <img width="1006" height="914" alt="image" src="https://github.com/user-attachments/assets/e8165116-f52d-44e7-ad23-bfc22ab3a532" />
</details>
First there are a couple of commands that I see being used here that I don't know:<br>
1. mysqli_real_escape_string() -> <https://www.php.net/manual/en/mysqli.real-escape-string.php><br>
  From the php site i understand that in supposed to "produce an escaped SQL string".<br>
  Basically changes the string so characters like  `\n, \r, \, ', ",NULL` won't cause problems in queries<br>
2. trim() -> <https://www.php.net/trim><br>
  Based on the php manual page it "Strip whitespace (or other characters) from the beginning and end of a string"<br>
  pretty straight forward<br>
3. htmlentities() -> <https://www.php.net/manual/en/function.htmlentities.php><br>
  This is used when the source code "echo" the username.<br>
  The manual says that it "Convert all applicable characters to HTML entities"<br>
  This supposes to block us from uploading some kind of webshell as the username and abusing it :(<br>

time to play around!<br>
so no matter what I write the user first gets created<br>
<img width="559" height="196" alt="image" src="https://github.com/user-attachments/assets/d313a921-ec6d-4e10-8f4b-7aefe726f179" /><br>
<img width="555" height="141" alt="image" src="https://github.com/user-attachments/assets/c8ec81c5-bbff-495c-afbc-d13d41a5173b" /><br>
And the second time it I try to login it prints the all the data relates to the user<br>
* we can see the query in the dumpData() function<br>
<img width="407" height="254" alt="image" src="https://github.com/user-attachments/assets/9f8262c0-e8fd-4ffe-bc85-21653f536ac8" /><br>
And also in the site:<br>
<img width="565" height="181" alt="image" src="https://github.com/user-attachments/assets/4186ce70-4307-477c-961f-27a95d8243df" /><br>
I see that user "natas28" already exists in the database:<br>
<img width="562" height="141" alt="image" src="https://github.com/user-attachments/assets/dd1c6a08-6b42-42f9-91b1-b79d35c7945b" /><br>
I need his password!<br>
I stumbled across this stackoverflow question -> <https://stackoverflow.com/questions/3668996/trailing-whitespace-in-varchar-needs-to-be-considered-in-comparison><br>
In which the guy said this:<br>
<img width="643" height="147" alt="image" src="https://github.com/user-attachments/assets/fe482f23-536a-4d56-a6da-493800731e6b" /><br>
That means that I don't know the password to the user "natas28" but if I can create a user with the username "natas28   " while dumping his credetials:<br>
<img width="488" height="247" alt="image" src="https://github.com/user-attachments/assets/cf022013-75e5-40ca-b542-856537612d05" /><br>
we will also dump the original natas28 user's credentials<br>
but there is a problem, the trim function is here to stop me from creating usernames with spaces as the trailing of the string :(<br>
<img width="296" height="92" alt="image" src="https://github.com/user-attachments/assets/adfc57c7-9610-4e72-a19e-ae320da5b270" /><br>
So while reading in the manual page of trim() I found the list of characters it removes:<br>
<img width="491" height="343" alt="image" src="https://github.com/user-attachments/assets/46d1c746-9c41-4ae3-98c1-0137e1d5a5b0" /><br>
The idea is if I would be able to find a character that is also removed while comparing the usernames and the trim() doesn't remove it<br>
We will pass the `$usr != trim($usr)` check and can continue with our plan<br>
So i found it! the perfect most useful thing on the keyboard! CTRL+Z!<br>
With a url encoding of "%1A" and "%20" being the encoding of the "space" let's cook our username:<br>
<img width="781" height="196" alt="image" src="https://github.com/user-attachments/assets/ef8e16ba-7105-48cd-a14e-4bcdafaaa70a" /><br>
now we put it in our request using burp suit:<br>
<img width="1255" height="248" alt="image" src="https://github.com/user-attachments/assets/49d12a75-e09d-47c3-a82f-b8f6eb05ba67" /><br>
and we get the message that our user was created<br>
<img width="578" height="150" alt="image" src="https://github.com/user-attachments/assets/586db3a9-f5de-4580-ade2-3a8a1d857b7f" /><br>
now we must remember that we want the regular natas28 user not the user we created so now we will send the username "natas28%20%20%20" (without the CTRL+Z encoding)<br>
That's because we need to remember that the rule of `"natas28" = "natas28   "` works when the trailing is spaces!<br>
And why does it logs me in without the CTRL+Z encoding?<br>
my best guess is that like `"natas28" = "natas28   "` then also `"natas28   " = "natas28   <CTRL+Z encoding>"`<br>
I couldn't find a reason for it online but it was a lucky guess for me to try and it worked so why not🙃 <br>
<img width="1050" height="215" alt="image" src="https://github.com/user-attachments/assets/1de4cf18-badd-4de6-a634-6d62ded9bc58" /><br>
now the dumpData() gets confused as we predicted and:<br>
<img width="562" height="191" alt="image" src="https://github.com/user-attachments/assets/05f92406-f082-4b07-abda-26998c9a77d7" /><br>
We got the password!<br>
### Level 28:<br>{: #level-28 }
"Livin’ la vida loca"<br>
username: natas28<br>
password: Hy5wZLfVml7jnGmuvfbilRTUUkk29Dv3<br>
<img width="1100" height="520" alt="image" src="https://github.com/user-attachments/assets/1971da09-0f86-4eba-b16a-6c20391bfda5" />
No source code???







I


