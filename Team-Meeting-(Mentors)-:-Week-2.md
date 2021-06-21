### Organizer
Gaurav Mishra
### Attendees
Anupam Ghosh
</br>

Klaus Gmeinwieser
</br>

Vasudev Maduri
</br>

Kaushlendra Pratap Singh
</br>

Shreya Singh
</br>

Omar AbdelSamea
</br>
### Outcomes and Implementation
1. Extracted License header and regex from STRINGS.in file using [extractregex()](https://colab.research.google.com/drive/1I0LGz_yrhPeKzc8NBWv_2OMmo5A-wSvm?usp=sharing)
2. 935 dataset of Motosoto licenses saved in drive in which regex expansion isn't considered : [Drive link](https://drive.google.com/drive/u/2/folders/1zvConH7W2oyQozwfPa-ZUHr2aWJcSPaU)
3. Regex Expansion - here are the expansions for the special macros in STRINGS.in file: [regex_expansion](https://github.com/fossology/fossology/blob/9053f619aaab5e59ed37bdbf86f2a2969f8c76de/src/nomos/agent/GENSEARCHDATA#L82-L83)

`sed -e 's/ =FEW= /.{0,30}/g' -e 's/ =SOME= /.{0,60}/g' -e 's/ =ANY= /.*/g' \
    -e 's/=YEAR=/(19|20)[0-9][0-9][ ,-]+/g'`

4. To handle regex expansion 3 approaches were discussed which can be found in this [colab](https://colab.research.google.com/drive/1SBO6rC5kAx07X5-XgnH67y6NXHxnfhMN?authuser=2#scrollTo=O3P2KIWNGX0a)

### Workbooks - All the rough and fair notebooks this week
1. [ExtractRegex](https://colab.research.google.com/drive/1I0LGz_yrhPeKzc8NBWv_2OMmo5A-wSvm?authuser=2)
2. [ExtractRough](https://colab.research.google.com/drive/1wLmO6D4o5BPL1cT2UxSeFqk0HNa4S8PM?usp=sharing)
3. [GeneratingLicenses](https://colab.research.google.com/drive/1SBO6rC5kAx07X5-XgnH67y6NXHxnfhMN?authuser=2#scrollTo=O3P2KIWNGX0a)