### Attendees

- [Gaurav Mishra ](https://github.com/GMishx)
- [Anupam Ghosh ](https://github.com/ag4ums)
- [Michael C. Jaeger](https://github.com/mcjaeger)
- [Shaheem Azmal ](https://github.com/shaheemazmalmmd)
- [Ayush Bhardwaj ](https://github.com/hastagAB)
- [Vasudev Maduri ](https://github.com/vasudevmaduri)
- [Omar Mohamed ](https://github.com/OmarAbdelSamea)
- [Kaushlendra Pratap ](https://github.com/Kaushl2208)
- [Shreya Singh ](https://github.com/SinghShreya05)

## Discussions
1. Using Nomos for baseline validation of generated text files of licenses and compare results.
2. To improve regex expansion, different algorithms were discussed. 
3. Results from Markov were discussed and how to improve it so that coherent statements can be generated. 

## Outcomes and Implementation
1. Generated Motosoto files using the Markov approach was validated using Nomos.
2. Implementation of the "n-gram" approach on regex of different licenses so as to generate coherent regex statements.
3. Extracted License header and regex from the STRINGS.in file and stored them in separate CSV files for SPDX and LT.

## Worksamples
1. [License-Regex](https://drive.google.com/drive/u/2/folders/1ObmkfCON3VK6CCq3yovTn7xe1hIL2zaZ)
2. [GeneratedMotosotoLicense](https://drive.google.com/drive/u/2/folders/1q6F-kXVEJdfjHzUppGQIloK_qEeRZflF)
3. [FileGenerationUsingMarkov](https://colab.research.google.com/drive/1bR3O98q3k2oMq-cOg_-1F8QcJe3gpmDG?usp=sharing)

## Conclusion and Further Plans
Implement n-gram approach to Motosoto licenses, so that the performance of Markov and Ngram algorithms can be compared.