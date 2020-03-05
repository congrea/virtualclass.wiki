* Download virtualclass (Congrea Virtual Classroom) repository from https://github.com/congrea/virtualclass and after that paste into your local server.

* If you are using xampp as a local server, you are required to place a virtualclass folder in the htdocs folder. If you are using apache in linux OS, you are required to place virtualclass folder in your html folder. 

* Go to (virtualclass/example/index1.php , line no :- 60), change path (replace this https://live.congrea.net/virtualclass/  to  https://localhost/virtualclass/). If the name of your server is localhost, write  https://localhost/virtualclass/ or if server name is xyz write  https://xyz/virtualclass/

* Url for teacher :-

            https://localhost/virtualclass/example/index1.php?id=148&role=t&name=teacher
            &room=10&play=false&themecolor=gray&pushtotalk=1&anyonepresenter=0&wnr=0#

* Url for student :-

            https://localhost/virtualclass/example/index1.php?id=123&role=s&name=student
            &room=10&play=false&themecolor=gray&pushtotalk=1&anyonepresenter=0&wnr=0#