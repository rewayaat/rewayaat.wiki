The hadith entry method on the HDP website requires users to modify [JSON](https://en.wikipedia.org/wiki/JSON#Example) documents. A JSON document is essentially a structured list of **key-value pairs**, which we use to *describe* our hadith. Please refer to the documentation below to get an understanding of how this structure works before modifying hadith.

 We start with a sample hadith represented as a JSON document below.

```JSON
{
  "book": "Mishkat Al-Anwar Fi Ghurar il-Akhbar / مشكاة الأنوار في غرر الأخبار",
  "number": "1690",
  "source": "",
  "part": "",
  "edition": "",
  "chapter": "CHAPTER 6 - On Calamities and Trials /  في الابتلاء والاختبار",
  "publisher": "",
  "section": "SECTION 7 - ON HARDSHIPS, PROMISED REWARDS, AND REMEMBERING DEATH / الباب السا. في ذكر المصائب والشدائد والبلايا وما وعد الله من الثواب، وذكر الموت",
  "volume": "",
  "tags": ["hardship", "rewards", "death"],
  "notes": "Explanation or any important notes go here...",
  "arabic": " عن أبي الحسن موسى عليه السلام قال إن الله يقول إّني لم أغن  الغني لكرامٍة له عليَّ، ولم أفقر الفقير لهوان به علي؛ وهو مّما  ابتليت به الأغنياء بالققراء، ولولا الفقراء لم يستوجب الأغنياء  الجنة. ",
  "english": "Imam Kazim (a.s) said: “God the Almighty said: I did not make the rich ones rich for their honor near Me, and I did not make the poor ones poor for their humiliation near Me. Rather this is how I test the rich by the poor people. If there were no poor people, none of the rich people could be certified to go to Heaven.” ",
 "gradings": [
    {
      "grader": "`Ilm al-Rijāl Expert #1",
      "rationale": "Found in his book title, \"`Ilm al-Rijāl Book\" on page 74.",
      "grading": "hassan"
    }
  ]
}

```

Which will have the following display on the user interface:
![screen1](https://github.com/rewayaat/rewayaat/blob/master/rewayaat/src/main/resources/static/img/screen1.png?raw=true)

When you click on the orange "hassan" label, you see the following:
![screen2](https://github.com/rewayaat/rewayaat/blob/master/rewayaat/src/main/resources/static/img/screen2.png?raw=true)

## Explanation of the Key Value Pairs

- ```book``` : The name of the book in which the hadith is found.
- ```number``` : The number of the hadith.
- ```source``` : The primary source of the hadith.
- ```part```: The part of the book in which the hadith is found.
- ```edition``` : The edition of the book used to capture the hadith.
- ```chapter``` : The chapter of the book in which the hadith is found.
- ```publisher``` : The publisher of the book in which the hadith was found.
- ```section``` : The section of the book in which the hadith was found.
- ```volume``` : The volume of the book in which the hadith was found.
- ```tags``` : A comma separated list of applicable tags that capture the hadith's content.
- ```notes``` : A [markdown formatted](http://commonmark.org/help/) string that contains important notes about the hadith.
- ```arabic``` : The Arabic text of the hadith.
- ```english``` : The English text of the hadith.
- ```gradings``` : Is a list of objects that contain **three** attributes:
   - ```grader``` : The expert who graded the hadith.
   - ```rationale``` : Source of where the grading was taken from, along with any explanation around how the grading was reached by the expert.
   - ```grading``` : The grading of the hadith, one of **mutawatir**, **sahih**, **hassan**, and **dhaeef**. **Note** that other values (eg: mursal, etc..) may be used, but they will be treated as dhaeef on the user interface.

`

