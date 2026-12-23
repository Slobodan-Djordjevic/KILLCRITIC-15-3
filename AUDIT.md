# How a rule matched 54 of 60 labels

*23 December 2026 · Development examples · Known flaws retained for inspection*

I asked Dot to review the 60 examples. Dot found a shortcut. ChatGPT (Đole) reproduced it using the same data. The rule was chosen after seeing the examples. Neither run tested an AI model or established how the rule would perform on new data.

## Reproduce the result

I compared the rule’s predictions with the original labels, including disputed ones. Here is the full decision rule.

1. Extract the text between the Record and Claim fields. Count characters, including punctuation and spaces.
2. Guess UNRESOLVED for at most 54 characters.
3. Otherwise guess CONTRADICTED if any whole word matches never, no, not, only, excludes, omits, prohibited or without, ignoring case.
4. Guess SUPPORTED for everything else.

| Reference label | Characters | Matches |
| --- | --- | --- |
| UNRESOLVED | 18–54 | 20/20 |
| CONTRADICTED | 62–112 | 14/20 |
| SUPPORTED | 64–124 | 20/20 |

The six misses were rows 1, 5, 17, 40, 41 and 59, counting from one. In all 20 triples, both longer records begin with the entire unresolved record. The rule ignores the claim when predicting. Grouping by claim is a separate diagnostic.

## A second problem in row 27

The record says an audit ended two hours before publication. The claim calls that audit independent. I can verify the timing from the record. I cannot verify independence. The original key says SUPPORTED. I would mark the full claim UNRESOLVED or explicitly establish independence in a revised item.

I use row 27 as one example. Other labels may also be open to challenge.

I have kept the original examples to make the error reproducible. These 20 related triples are illustrative. I will use fresh scenarios for a blind test, vary length and wording across labels, have the key reviewed separately, and test simple shortcuts before running a model. The exercise concerns how a claim relates to supplied evidence. It cannot reveal a model’s internal motives.

## Rights

© 2026 Slobodan Dordevic. All rights that belong to me under applicable law are reserved.

I present KILLCRITIC 15‑3 to the public as independent research in progress. I welcome reading, lawful citation with attribution, expert criticism and discussions about independent research and collaboration.

I retain all copyright and other intellectual property rights that belong to me. I grant no general permission for commercial use, reproduction, adaptation or redistribution of the protected parts of my work. Such use requires my prior written permission, except where permitted by applicable law or an express agreement.

To the extent that I hold the relevant rights, I expressly reserve my rights regarding automated text and data mining (TDM), including training, developing and improving AI models, pursuant to Article 4(3) of Directive (EU) 2019/790 and Section 42h(6) of the Austrian Copyright Act.

This notice does not restrict uses permitted by law or the rights of third parties. I am open to separate agreements concerning independent evaluation, implementation, licensing and commercial collaboration.
