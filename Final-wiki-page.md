# Main goal
Make software problem bank that user make problem database large by user tit for tat system.  
# Information of member
201533671 조경호 rjsj1995@naver.com  
201533636 김승호 klatmdgh841@naver.com  
201533674 최한빈 wkghskak@naver.com  
201533672 차재욱 ckwodnr115@naver.com  

# Role of each member
조경호  
*management of code  
*make TopicModeling class  
*design program structure and protocol  
*implement frame of server and client class  
*socket programming and multi-thread  
*support to each part that have difficult to implement  
->implement some server function and client connecting  
*error detect and fix the code  

차재욱  
*responsible of client side connecting with server  
*implement part's of client side class's that analyze server's message  
*implement part's of client side class's that send proper message to server by action of user  

김승호  
*responsible of gui class  
*implements gui of mypage  
*implements gui of each board(problem,question,answer...)
*implements gui of game and implement other all of gui  

최한빈  
*responsible of server part's connecting with client  
*implement many function that correspond to many protocol  
*->msgmypage(), msgreportcomplete(), Msgproblemsearch() etc...  

# Content
## Sign up and Sign in
user that want to use this program must sign up and sign in.
![login](https://user-images.githubusercontent.com/44523148/49699932-f2f08b80-fc1a-11e8-947d-46fe68f497d4.png) 

## Mypage
mypage is a page that user confirm own information and also page that showed to other user  
it contain point's of user, count of answer, count of answer selected by questioner, etc... 
user can edit user's introduce text.  
![mypage](https://user-images.githubusercontent.com/44523148/49700416-a8264200-fc21-11e8-8758-6d56f4aadbbd.png)  

## Myproblem, Myquestion, Myanswer
if user want to show own upload problem or question or answer they should click mypage's button.
when they click proper button, program change page that have information about data that user want.
![myproblem](https://user-images.githubusercontent.com/44523148/49700463-3e5a6800-fc22-11e8-8024-e577d1fbedf3.png)

## Problem-select category
when user want to show problem, click '문제게시판' and they first select category of problem that they want to show.  
![select category](https://user-images.githubusercontent.com/44523148/49722523-54ab0700-fca8-11e8-9041-bcdd0df87682.png)  

## Problem board
After user select category, program show related category's problem list  
this list show various information of problem(level, evaluation...)  
![problemboard](https://user-images.githubusercontent.com/44523148/49700521-069ff000-fc23-11e8-8ff1-b037aa082551.png)

## Show problem
if user decide to show certain problem in list, program show that problem.  
it consume user's point  
related point system is writed in last part's of content.  
if user want to show answer, click '정답보기'
if problem has error or problem has inproper contents, user can send report to manager.  
![problemview](https://user-images.githubusercontent.com/44523148/49700618-8a0e1100-fc24-11e8-857a-f2c4b53b7bbe.png)

## Problem evaluate
user can evaluate the problem. evaluated element are level of difficult and level of satisfaction.
![evaluate](https://user-images.githubusercontent.com/44523148/49700651-f426b600-fc24-11e8-9cbd-d21ff773b19e.png)

## Problem upload
user can upload their problem to program. when they upload problem, they acquire point.
![upload](https://user-images.githubusercontent.com/44523148/49700708-c5f5a600-fc25-11e8-8459-fc460fc7d49c.png)

## Category recommend  
after user send problem's content, answer, img's filepath to program, program recommend list of category.  
then user select category and form of problem.
![recommend](https://user-images.githubusercontent.com/44523148/49700739-153bd680-fc26-11e8-852d-81b0fbbbebf7.png)

## Question board
when user want to show problem, click '질문게시판'. then program show list of questions.  
![questionboard](https://user-images.githubusercontent.com/44523148/49700774-7bc0f480-fc26-11e8-8f2c-750c7230cef1.png)

## Show question
when user choose the question, program show question to user.
![show question](https://user-images.githubusercontent.com/44523148/49700912-7664a980-fc28-11e8-925c-9227af6a4a0a.png)  

## Write answer
when user want to write answer, click '정답쓰기'.
then program show page that user can write answer.
![writeanswer](https://user-images.githubusercontent.com/44523148/49700932-b330a080-fc28-11e8-88f0-07a14fb2f547.png)

## Answer board
when user want to show other user's answer, click '정답보기'.  
then program show user list of other user's answer and data related with answer(answer person...)
![answerboard](https://user-images.githubusercontent.com/44523148/49701015-cdb74980-fc29-11e8-8775-9631d3dd4da2.png)  

## Show Answer
when user click certain answer, program show answer.  
this page user also recommend or derecommend that answer.  
if user is questioner, user can select that answer to best answer.  
![answerview](https://user-images.githubusercontent.com/44523148/49701016-cee87680-fc29-11e8-94b9-830f7da5bce1.png) 

## Minigame
user can join minigame every hour on the hour.  
this game is speed game. if user send correct answer to server than other person, user get points.  
this game is opened only 5 minutes  
![minigame](https://user-images.githubusercontent.com/44523148/49701215-cf364100-fc2c-11e8-83ba-4d6a9cd337f2.png)   

## Manage board
if manager login to program, manager show manage board that have list of report that contain user's complain  
![manage](https://user-images.githubusercontent.com/44523148/49701146-e3c60980-fc2b-11e8-9f2a-79abe030ef0c.png)  

## Show report
if manager click the report, program show report's content.  
manager can delete the report or delete report,reported problem or delete report,reported problem, reported problem's uploader.  
![report](https://user-images.githubusercontent.com/44523148/49701147-e45ea000-fc2b-11e8-8b25-778e6e7ecf4b.png)  

## Point system
user need point to access problem that they want.  
user can get point when they answer the question, and that answer is selected good answer by questioner.  
user can also get point they upload problem to program.  
it is based on tit-for-tat  

# Protocol
## Server
[mgslogin] confirm login information is proper and send result  
[msgjoin] confirm abundancy of id and store sign up information  
[Msgadmin] send information of manager page with proper header  
[Msgreport] send report's information with proper header  
[Msgreportcomplete] delete report.
[Msgreportdelte] delete report, reported problem  
[Msgiddelete] delete report, reported problem, reported problem's uploader  
[msgmypage] send information of mypage with proper header  
[msgyourpage] send information of receive id's mypage with proper header  
[Msgmyproblem] send information of problem list that user upload with proper header  
[Msgmyquestion] send information of problem list that user's question with proper header  
[Msgplaygame] send information of game's problem with proper header  
[Msgplaysubmit] confirm submitted answer is correct and compare and count a rank  
[Msgchangeintroduce] change introduce file  
[Msgproblemsearch] send selected category's problem list with proper header  
[Msgproblemupload] store file temporary and make recommend list. send it with proper header  
[problemwindow] send <problemwindow> protocol  
[Msgcategory] store temporary file to real store place  
[Msggetproblem] send problem's content with proper header  
[Msgevaluate] update problem's information by received evaluation data  
[Msgquestionboard] send list of question with proper header  
[Msgrecommendplus] update question's recommend +1  
[Msgrecommendminus] update question's derecommend +1  
[Msggoodanswer] update answer to goodanswer
[Msggetanswerlist] send list of answer with proper header  
[Msggetanswer/] send answer's content with proper header  
[Msgputanswer]  store answer's content  

## Client  
[msgmypage] show mypage page  
[msgyourpage] show mypage page using other user's information  
[Msggetreport] show report page  
[Msgplaygame] show minigame page  
[Msggameclose] show message that game is closed  
[Msgproblemboard] show problemboard page  
[problemwindow] show category select page  
[Msgrecommend] show category decition page(upload)  
[Msgevaluation] show evaluation page  
[Msgquestionboard] show questionboard page  
[Msgproblem] show problem's contents page  
[Msganswerlist] show answerlist page  
[Msggetanswer] show answer's contents page  

### Key feature
* user can ask difficult problem to other user.  
* Points are consumed when users see problems.  
* user can get point by answer the question or upload the problem.
* when user upload problem, program recommend category  
* program open speed game that user can get points every hour on the hour.  
* manager can delete report, problem, id  

# Technology
* JDBC  
-use all data in mysql database(include txt,img's filepath)    

* Machine learning(Mallet Topic-Modeling)  
classify topic by stored problem  

* Socket programming and multi-thread  
use socket programming to user network.  
use multithread to provide multi-user and timer of game,machine learning  

* Java swing  
user java swing to make gui  

# Demo Video link
https://youtu.be/CoiGLBRhwKQ