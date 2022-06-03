Vanliga missuppfattningar inom olika områden för programmering.

# Nyckelord för sökningar

- [Google Scholar: "common misconceptions in intro to programming"](https://scholar.google.com/scholar?hl=en&as_sdt=0%2C5&q=common+misconceptions+in+intro+to+programming&btnG=)

# Litterära studier

## Students’ Misconceptions and Other Difficulties in Introductory Programming: A Literature Review

[Students’ Misconceptions and Other Difficulties in Introductory Programming: A Literature Review](https://dl.acm.org/doi/pdf/10.1145/3077618) av YIZHOU QIAN and JAMES LEHMAN (Purdue University):

> In this article, we first review relevant literature on general definitions of misconceptions. Second, we review studies about misconceptions and other difficulties that students have in introductory programming. Furthermore, we investigate the factors that contribute to the difficulties.
Finally, strategies and tools to address difficulties including misconceptions are discussed.

> Based on the review of literature, we found that students exhibit various misconceptions and other difficulties in syntactic knowledge, conceptual knowledge, and strategic knowledge. These difficulties experienced
by students are related to many factors including unfamiliarity of syntax, natural language, math knowledge,
inaccurate mental models, lack of strategies, programming environments, and teachers’ knowledge and instruction. However, many sources of students’ difficulties have connections with students’ prior knowledge.

### Celinas tankar:
Den här artikeln tar upp flera intressanta delar av problem (missförstånd) som dyker upp när studenter lär sig programmera. Det jag tycker är värt att tänka vidare på härifrån är:
>> Syntaktiska missförstånd. 
Syntaktiskta missförstånd är vanligt. Exempelvis skillnaden på a=b och a==b. Som tur var är ju python snällare när det kommer till syntaxen än java, men det finns ändå några vanliga fallgropar.

>> Konceptionella missförstånd.
Exempel som lyfts i artikeln är hur variabler fungerar (du skriver över dem, de kan bara hålla en sak m.m). Också att variabelnamnen egentligen inte gör något (om du döper en variabel till largest, så kommer inte programmet automatiskt att bara spara det största värdet där). Även hur if/else statements fungerar, loopar m.m. Hur klasser och objekt fungerar är också något som lyfts som ett vanligt problem (något vi alla nog kan känna igen oss i).

>> Strategiska missförstånd
Hur en ska planera, skriva och felsöka i ett program är något som är svårt för nybörjare. Att få ett problem och dela upp det i mindre problem är också svårt.

>> Lösningar som artikeln lyfter
* Färdiga exempelprogram. Ju bättre, tydligare och fler exempelprogram vi visar, desto mer kan vi påverka hur studenterna kodar. Artikeln säger "Well-chosen program examples are important, because novice programmers often construct their knowledge from them (Fleury 1991). Example programs should be clear and designed to help students build accurate understanding of programming and improve knowledge transfer.". 
* Låta eleverna beskriva, förstå och felsöka i färdiga program. Från artikeln " Furthermore, novices usually gain more benefits from worked-out examples than non-novices (Tuovinen and Sweller 1999). Requiring students to read, trace, and explain example programs is also a useful strategy (Mayer 1981; Teague and Lister 2014). Program comprehension is important for writing and debugging code (Lister et al. 2009; Lopez et al. 2008; McCauley et al. 2008). However, novice programmers usually lack program comprehension skills and simply interpret code line by line without seeing the “forest” (Lister et al. 
2006; McCauley et al. 2008). Developing learning experiences such as reading and comprehending example programs may help to uncover students’ misconceptions and other difficulties, and develop their skills of writing and debugging code (McCauley et al. 2008; Teague and Lister 2014; Vainio and Sajaniemi 2007).
* Få studenterna att använda environments som hjälper dem. Om studenterna använder sig av t.ex Pycharm så kan de få hjälp med t.ex syntaxproblem och slipper sitta fast (något artikeln lyfter).
* Hjälpprogram som hjälper studenterna att förstå hur koden exekveras. Det finns en del hemsidor som tydligt visar hur varje kodrad exekveras och det här kan hjälpa studenterna att utveckla sin "conceptional knowledge". En sida som jag använt och som även lyfts i artikeln är Online Python Tutor (https://pythontutor.com/render.html#mode=display).


>> Celinas idéer på saker vi kan göra i kursen:
* Jag tror det skulle vara intressant att i början av kursen göra något form av test som vi kan samla in data ifrån för att se vad för syntaktiska missförstånd studenterna har. Det här skulle kunna vara ett enkelt quiz (tänk Kahoot typ). Utifrån datan skulle vi kunna se över undervisningen för att se om det är något som brister och som då ökar på de här missförstånden. Det här kanske är något vi har ganska bra koll på redan (vi rättar ju ändå otroligt många labbar och sitter med på många labbtillfällen där vi ser var studenterna gör fel). 

# Experimentella studier 