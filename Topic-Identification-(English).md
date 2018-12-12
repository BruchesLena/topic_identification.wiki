Topic identification is a task of labeling a text with its categories (or topics).

Here we present a model, which can distinguish between 5 categories:
* politics;
* business;
* technics;
* entertainment;
* sport.

This model uses LSTM model on [Elmo embeddings](https://allennlp.org/elmo).

The model was trained on the corpus of [BBC news texts](http://mlg.ucd.ie/files/datasets/bbc-fulltext.zip).

Try out these examples:
> A "gold-plated" visa scheme allowing foreign investors a fast-track to settling in Britain remains open, the Home Office has clarified.

> A growing number of companies across China have announced new policies requiring the exclusive use of Huawei products, and in some cases penalizing employees who purchase iPhones, in what appears to be a growing domestic movement to support the Chinese tech giant after the arrest of one of its top executives in Canada.

> Google CEO Sundar Pichai appeared before lawmakers on Capitol Hill on Tuesday, where he faced a barrage of questions about data privacy and security.

> German luxury car maker Daimler, parent company of Mercedes-Benz, on Tuesday said it would buy battery cells worth more than 20 billion euros ($22.75 billion) by 2030 as it readies mass production of hybrid and electric vehicles.

> Amazon has sacked workers it believes had been misusing internal data on high-selling products, the Wall Street Journal (WSJ) reports.

> British band Queen’s most well-known tune, “Bohemian Rhapsody,” has become the 20th century’s most streamed song.

> Meghan Markle made a surprise appearance at the British Fashion Awards on Monday wearing a sleek one-shoulder black Givenchy dress — but it was her nail color that made headlines.

> Manchester City midfielder David Silva will be out for "a few weeks" with injury, says manager Pep Guardiola.

> India clinched a dramatic 31-run victory in the first Test against Australia to claim only their sixth Test win down under.