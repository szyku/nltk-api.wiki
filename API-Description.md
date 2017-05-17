## Remarks

The very first request to the API will take around 3 seconds depending on the machine where the application is hosted. This is because NLTK needs to load [WordNet](https://wordnet.princeton.edu/) resources. Other request should take significantly less time.

You can also pass phrases instead of words. To do that, you need to replace spaces with underscores. For instance, look up => look_up. 

If the word has apostrophes, use the simple ASCII version (no graves, accent etc.)

In responses, **time** is expressed in seconds. If the response is rapid, this value may be expressed in [engineering notation](https://en.wikipedia.org/wiki/Engineering_notation).

## Definition (Dictionary)
Finds words and their definitions in the [WordNet database](https://wordnet.princeton.edu/) which **match exactly** the searched phrase.

    GET /definition/{string:word}[/{string:part_of_speech}]

If the *part_of_speech* is provided, the endpoint will filter the results returning only phrases that match to that part of speech.

*part_of_speech* can be one of the following: 
* noun, 
* verb, 
* adjective, 
* adverb.

### Definition - Example Request

```
GET /definition/cat-o'-nine-tails
```
### Definition - Example Result

```json
{
  "results": [
    {
      "definition": "A whip with nine knotted cords",
      "partOfSpeech": "noun",
      "word": "cat-o'-nine-tails"
    }
  ],
  "time": 0.0006010532379150391,
  "word": "cat-o'-nine-tails"
}
```

## Similar
Finds words and their definitions in the [WordNet database](https://wordnet.princeton.edu/) which **match the meaning or are related** to the searched phrase.
```
GET /similar/{string:word}[/{string:part_of_speech}]
```
If the *part_of_speech* is provided, the endpoint will filter the results returning only phrases that match to that part of speech.

*part_of_speech* can be one of the following: 
* noun, 
* verb, 
* adjective, 
* adverb.

### Similar - Example Request

```
GET /similar/savage
```

### Similar - Example Response
```json
{
  "results": [
    {
      "definition": "A member of an uncivilized people",
      "partOfSpeech": "noun",
      "word": "savage"
    },
    {
      "definition": "A cruelly rapacious person",
      "partOfSpeech": "noun",
      "word": "beast"
    },
    {
      "definition": "Attack brutally and fiercely",
      "partOfSpeech": "verb",
      "word": "savage"
    },
    {
      "definition": "Criticize harshly or violently",
      "partOfSpeech": "verb",
      "word": "savage"
    },
    {
      "definition": "(of persons or their actions) able or disposed to inflict pain or suffering",
      "partOfSpeech": "adjective",
      "word": "barbarous"
    },
    {
      "definition": "Wild and menacing",
      "partOfSpeech": "adjective",
      "word": "feral"
    },
    {
      "definition": "Without civilizing influences",
      "partOfSpeech": "adjective",
      "word": "barbarian"
    },
    {
      "definition": "Marked by extreme and violent energy",
      "partOfSpeech": "adjective",
      "word": "ferocious"
    }
  ],
  "time": 0.00021505355834960938,
  "word": "savage"
}
```

## Lemma (Lemmatization)

What is lemmatization and lemmas [describes Wiki](https://en.wikipedia.org/wiki/Lemmatisation) as:

> Lemmatisation (or lemmatization) in linguistics, is the process of grouping together the different inflected forms of a word so they can be analysed as a single item.

To put it more simply (and probably not accurately), it tries to transform words to their most basic form. As an example: _jogging_ (verb) => jog; however, _jogging_ (noun) => _jogging_

```
POST /lemma
```

### Expected Request Payload
```json
[
  {"word":"word1", "partOfSpeech":"noun"},
  {"word":"word2", "partOfSpeech":"verb"},
  {"word":"word3", "partOfSpeech":"adjective"},
  {"word":"word4", "partOfSpeech":"adverb"},
  {"word":"word5", "partOfSpeech":"all"}
]
```
**Notice:** The count of entries to find their lemma is up to you. The above is a depiction of all available options.

**Important:** Remember to set Content-Type to application/json.

The part of speech here also accepts _all_ which tells the endpoint to test the word against every part of speech.

### Lemma - Example Request

```json
[
    { "partOfSpeech": "noun", "word": "cupcakes" },
    { "partOfSpeech": "verb", "word": "jogging" },
    { "partOfSpeech": "all", "word": "working" }
]
```

**Notice:** For this endpoint, every entry needs to have a part of speech provided or 'all'.

### Lemma - Example Response

```json
{
    "query": [
        {
            "partOfSpeech": "noun",
            "word": "cupcakes"
        },
        {
            "partOfSpeech": "verb",
            "word": "jogging"
        },
        {
            "partOfSpeech": "all",
            "word": "working"
        }
    ],
    "results": [
        {
            "result": {
                "lemma": "cupcake",
                "partOfSpeech": "noun"
            },
            "word": "cupcakes"
        },
        {
            "result": {
                "lemma": "jog",
                "partOfSpeech": "verb"
            },
            "word": "jogging"
        },
        {
            "result": [
                {
                    "lemma": "working",
                    "partOfSpeech": "adjective"
                },
                {
                    "lemma": "work",
                    "partOfSpeech": "verb"
                },
                {
                    "lemma": "working",
                    "partOfSpeech": "noun"
                },
                {
                    "lemma": "working",
                    "partOfSpeech": "adverb"
                }
            ],
            "word": "working"
        }
    ],
    "time": 0.00021886825561523438
}
```

## Tagging

Tags elements in sentences with part of speech using the University of Pennsylvania's Treebank P.O.S. tagger.

```
POST /tagger
```

### Expected request payload

```json
[
    "Sentence one",
    "Sentence two",
    "Sentence three"
]
```

**Important:** Remember to set Content-Type to application/json.

**Remark:** If you append `symbols` in the query string, the API will return U Penn tag symbols instead of the tag descriptive token.

### Example request

```json
[
    "She hates her parents.",
    "I'm an only child!"
]
```

### Example response - default

```json
{
  "input": [
    "She hates her parents.",
    "I'm an only child!"
  ],
  "results": [
    [
      {
        "item": "She",
        "partOfSpeech": "pronoun_personal"
      },
      {
        "item": "hates",
        "partOfSpeech": "verb_present_3rd_person"
      },
      {
        "item": "her",
        "partOfSpeech": "pronoun_possessive"
      },
      {
        "item": "parents",
        "partOfSpeech": "noun_comm_pl"
      },
      {
        "item": ".",
        "partOfSpeech": "terminator"
      }
    ],
    [
      {
        "item": "I",
        "partOfSpeech": "pronoun_personal"
      },
      {
        "item": "'m",
        "partOfSpeech": "verb_present_not_3rd_person"
      },
      {
        "item": "an",
        "partOfSpeech": "determiner"
      },
      {
        "item": "only",
        "partOfSpeech": "adj_or_numeral_ordinal"
      },
      {
        "item": "child",
        "partOfSpeech": "noun_comm_sing_or_mass"
      },
      {
        "item": "!",
        "partOfSpeech": "terminator"
      }
    ]
  ],
  "time": 0.0012907981872558594
}
```

### Example response - return symbols

` POST /tagger?symbols `

```json
{
  "input": [
    "She hates her parents.",
    "I'm an only child!"
  ],
  "results": [
    [
      {
        "item": "She",
        "partOfSpeech": "PRP"
      },
      {
        "item": "hates",
        "partOfSpeech": "VBZ"
      },
      {
        "item": "her",
        "partOfSpeech": "PRP$"
      },
      {
        "item": "parents",
        "partOfSpeech": "NNS"
      },
      {
        "item": ".",
        "partOfSpeech": "."
      }
    ],
    [
      {
        "item": "I",
        "partOfSpeech": "PRP"
      },
      {
        "item": "'m",
        "partOfSpeech": "VBP"
      },
      {
        "item": "an",
        "partOfSpeech": "DT"
      },
      {
        "item": "only",
        "partOfSpeech": "JJ"
      },
      {
        "item": "child",
        "partOfSpeech": "NN"
      },
      {
        "item": "!",
        "partOfSpeech": "."
      }
    ]
  ],
  "time": 0.0031812191009521484
}
```