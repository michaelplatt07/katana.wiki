# The Lexer
The first thing to do in any programming language is to read the source code for the program and transform it into some form that is easier to work with. You don't want to read through the source file each time every time you apply a rule or do some piece of work in your compiler. To that end, we can use a `Token` class to represent the code in an easily accessible manner.

# The Token Class
The way I've laid out this particular token class is to store key pieces of information for displaying debug and error information, as well as to easily apply rules for applying the appropriate syntax. The token class has the following fields on it:
* ttype: The `ttype` is used to represent the type of token. This can be a number, string, comparator, plus, minus, etc.
* col: The column in the program from which the token was generated.
* row: The row in the program from which the token was generate.
* value: The actual value of the token itself. This might be `+` in the case of a plus type token or `3` in the case of a number type token.
* priority: This is a little tricky to understand without first talking through how the syntax tree will lay things out but for now just know that a higher priority on the token means it will be placed higher up the tree.

With these pieces of information, we have the ability to track our program, display error data, and apply rules to the program.

# A real example
Theory is good and fine but let's look at a real example of a list of token we will generate from a real program that could run. Below is a simple program that will add two numbers:
```
main() {
   1 + 2;
}
```
This is probably one of the most basic programs we can implement. We could try to print the sum to the screen as well but we aren't running this program at this point in time so let's keep an extra key word out of the problem for now.

# Generating the token list
Any compiler is going to need to read through the program's source code. I'm not going to lay out how to open a file and read it in this document but let's assume that the file has been opened and we are now reading character by character. Why character by character parsing you ask? Suppose you are a Python developer and decide you are going to do something kind of clever like:
```python
data = []
for line in lines:
    data.extend(line.split(" "))
```
This would save a lot in terms of already having the list of words ready to be processed by the lexer, but imagine the second line in the program is `1+2` and you split on blank space. Now the split falls apart. We could easily fix this by splitting on a blank space or a plus sign but then when someone writes code that looks like `2-1`, we need to include the minus sign and so forth. The complexity of the rules could grow pretty quickly on how we are splitting the words up. The other reason we are reading character by character is because basics. This language will likely never be the next big language developers use for building enterprise applications so why not take the chance to learn?

So getting back to character by character reading, this is a good chance for us to define our rules (in pseudo code) that we will implement. The first character we receive is going to be the letter `m`. What do we do with this? Well it could be a few things couldn't it? It could be referencing the variable called `m`, it could be part of a function definition called `moveMe`, it could be declaring a new variable like `int16 m = 8`, and the list goes on for a while. If this is a bit overwhelming don't worry, we are going to make some assumptions for the time being to simplify our logic. Basics are key here remember? For now, let's say that anything that is an alphabet character is going to be a keyword. This is intentionally very broad and we will focus the scope of the data as we get more rules. But the rule isn't fully complete yet. If we go based off our rule of anything from the alphabet is a keyword, we would have four keyword tokens, one for each letter in `main`. So let's refine that rule a little bit here. What if we assume that series of alphabet characters followed by something not alphabet makes up a keyword. Now we are starting to get somewhere. Now we are saying that `main`, which is followed by an opening parenthesis(`(`) which is not an alphabet is a token by itself. There are of course some pitfalls we are going to hit like in the event we have `main12`. This may be a single keyword but with our rule we don't see it as such. This is a problem for another section. We are also glossing over the row and column values on the actual token class for the time being so we can focus on the rules of our language.

If you are keeping track of the tokens and rules, this is how it looks:
* Rule 1: Any series of alphabet characters followed by non-alphabet characters is a keyword token.
* Final Rule: We fail to understand the program and we error.
* Token List: One token that is a keyword type with a value of `main`.

There's a "final rule" that sneaked in to our rule list that is our sort of catch all case. Basically if the data we are looking at doesn't match any of our rules, we are going to throw up a big red error that indicates we don't understand the program. This would be akin to a compiler error.

For the sake of brevity in this page, all tokens in the future will be represented with pseudo program syntax. For the main token we just parse for instance, we will display it as `Token(KEYWORD, "main")`. The three parts are the class (this will always be a `Token`), followed by the type and value in the parenthesis.

We have our first token and two rules but the next character we are reading will fall into our Final Rule. Remember, we have handled `main` and are now onto `(`. The rules we have so far indicate that anything that is in the alphabet followed by anything not is a keyword and the parenthesis doesn't fall into that. This is easily remedied by simply making another rule. The easy rule would be to say "any character that is not alphabet is a special character" but we can do a bit better than that, especially knowing that we have a closing parenthesis coming up right after. Our rule could instead be "if there is an opening parenthesis we say it's a token".

Back to our list of rules, we now have:
* Rule 1: Any series of alphabet characters followed by non-alphabet characters is a keyword token.
* Rule 2: Any opening parenthesis is considered it's own token with it's own type.
* Final Rule: We fail to understand the program and we error.
* Token List: Token(KEYWORD, "main"), Token(OPEN_PAREN, "(")

Two tokens created and we have some good rules that seem to be handling the characters we've encountered by now.