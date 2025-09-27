## Links

- Shout out Wills prev coworker for this code example [DeepSeekRL-Extended](https://github.com/brendanhogan/DeepSeekRL-Extended)
- My from scratch example of GSPO, although barely can credit me since was few line changes of a - GRPO from scratch example [GSPO From Scratch](https://github.com/cdreetz/gspo-from-scratch)
- For nice, single file implementation of GRPO [GRPO From Scratch](https://github.com/mingyin0312/RLFromScratch)
- Blog post of GRPO and its variations [Group Policy Optimization: GRPO, DrGRPO, GSPO](https://www.creetz.com/grpo.html)

## Early Premise

1. You want models to get better at solving math
2. You know that if they do this reasoning thing they do math better
3. So getting them to do the reasoning thing more equals doing math better
4. Use system prompt that days use this format
5. Reward model when it uses the format
6. Now it follows format better and does math better

SYSTEM_PROMPT = """
Respond in the following format:
<reasoning>
...
</reasoning>
<answer>
...
</answer>
"""

Notice make model do math better does not happen by telling it to do math better, telling it to use some thing we know helps it makes it better. We call this a harness. (I think, tbh I still dont know concretely what a harness is)
