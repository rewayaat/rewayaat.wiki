The hadith entry method on the HDP website requires users to modify [JSON](https://en.wikipedia.org/wiki/JSON#Example) documents. A JSON document is essentially a list of **key-value pairs**. We use such a list to store the hadith in our database. Please refer to the documentation below to get an understanding of how this structure works before modifying hadith.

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
  "gradings": [],
  "related": []
}

```
## Explanation of the Key Value Pairs

- ```book``` : The name of the book in which the hadith is found.
- ```number``` : The number of the hadith.
- ```source``` : The primary source of the hadith.
- ```part```: The part of the book in which this hadith is found.
- ```edition``` : The edition of the book used to capture this hadith.
- ```chapter``` : The chapter of the book in which this hadith is found.
- ```publisher``` : This corresponds to the publish of the book in which this hadith was found.
- ```section``` : This corresponds to the section of the book in which this hadith was found.
- ```volume``` : If applicable, this corresponds to the volume of the book in which this hadith was found.
- ```tags``` : A list of tags

