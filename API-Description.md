## Remarks

You can also pass phrases instead of words. To do that, you need to replace spaces with underscores. For instance, look up => look_up. 

If the word has apostrophes, use the simple ASCII version (no graves, accent etc.)

In responses, **time** is expressed in seconds. If the response is rapid, this value may be expressed in [engineering notation](https://en.wikipedia.org/wiki/Engineering_notation).

## Definition (Dictionary)
Finds words and their definitions in the WordNet database which **match exactly** the searched phrase.

    GET /definition/{string:word}[/{string:part_of_speech}]

If the *part_of_speech* is omitted, the endpoint returns all phrase types.

*part_of_speech* can be one of the following: 
* noun, 
* verb, 
* adjective, 
* adverb.

### Definition - Example Request

```bash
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
Finds words and their definitions in the WordNet database which **match the meaning or are related** to the searched phrase.
```bash
GET /similar/{string:word}[/{string:part_of_speech}]
```
If the *part_of_speech* is omitted, the endpoint returns all phrase types.

*part_of_speech* can be one of the following: 
* noun, 
* verb, 
* adjective, 
* adverb.

### Similar - Example Request

```bash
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