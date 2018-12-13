Sentiment analysis is contextual mining of text which identifies and extracts subjective information in source material.

For English we created a model, which determines whether a review is positive or negative.

This model is based on LSTM with [Elmo embeddings](https://allennlp.org/elmo).

The model was trained on the corpus of [Amazon reviews](https://www.kaggle.com/bittlingmayer/amazonreviews).

Try out these examples:
> I love these earrings. The pineapples sparkle and add a beautiful touch to a outfit!

> Cute, but cheaply made. Gems are lose in the prongs.

> I was very disappointed in these earrings. As you can see from the attached pictures it came missing one of the green stones. They had fallen out already.

> This product is nicely wrapped, and is exactly as described. It has a natural smell that I think some may not like. It smells to me like a can of black olives.

> Excellent . Perfect carefully packing.Shea butter feel smooth and pure.

> I love this product. It is what they say it is. Pure, unrefined authentic shea butter. It was very easy to incorporate my essential oils into it and even easier to whip it.

> Very disappointed. If you want to see a date on a watch, don’t bother buying this version. If you are happy with your charge 2 clock faces, don’t buy this version. 

> Buggy and crashed constantly. After an update, it now only vibrates and doesn’t display anything. Cannot be restarted. Tech support has been unresponsive in escalation and will need to be returned.

> These headphones have amazing range, they really bring out the "flavor" of the music. I wear them all day at work both Bluetooth and corded, at my desk and at the gym, and I only charge them about once a week. Well worth the hefty price.

> I give it five stars. My wife hates them she would give it 1. I put them on and that’s it. I can’t hear her any more.

> I have four of these. I love them. I give them as gifts to every friend who has a new baby. 

> This film is a family favorite. We watch it once a year.

