```
FUNCTION is_palindrome(word)
    reverse_word ← reverse of word

    IF word == reverse_word
        RETURN True
    ELSE
        RETURN False
END FUNCTION
``` python 
def is_palindrome(word):
#checks if a word is a palindrome or not
    reverse_word = word[::-1]
    #pythonic way to reverse a sequence
    
    if word == reverse_word:
    #confirm if the word is a palindrome 
        return True
    else:
        return False
print(is_palindrome("racecar"))  # True
print(is_palindrome("hello"))    # False
print(is_palindrome("A man a plan a canal Panama"))
```
```console
output
   True
   False
   False
```
summary of the review AI gave to me on 
What's the time complexity?
Time complexity

For a string of length n:

word[::-1] creates a reversed copy → O(n)

word == reverse_word compares two strings → O(n) in the worst case

So overall:

Time complexity: O(n)
Space complexity: O(n) (because you create a new reversed string)

That is already optimal in terms of time — you cannot do better than linear for checking a palindrome.
What edge cases might I miss?
1. Case sensitivity
"Aba"  # False with your code


Should this be considered a palindrome? Often, yes.

2. Spaces and punctuation
"A man a plan a canal Panama"


This prints False with your current code because of:

spaces

capitalization

3. Non-alphabetic characters
"Madam, I'm Adam"


Commas, apostrophes, etc. usually need to be ignored.

4. Empty string
""


Technically a palindrome — your function returns True, which is fine, but it’s worth being aware of.

5. Single-character strings
"a"


Also a palindrome (your code handles this correctly).
Are there better approaches?"
1. Normalize the string first (most practical upgrade)

If you want to handle phrases like Panama correctly:

def is_palindrome(word):
    cleaned = ''.join(
        char.lower() for char in word if char.isalnum()
    )
    return cleaned == cleaned[::-1]


Why this is better:

Ignores case

Ignores spaces and punctuation

Still O(n) time

2. Two-pointer approach (less memory)

This avoids creating a reversed copy:

def is_palindrome(word):
    left, right = 0, len(word) - 1

    while left < right:
        if word[left] != word[right]:
            return False
        left += 1
        right -= 1

    return True


Trade-offs:

Time: O(n)

Space: O(1)

Slightly more code, but more memory-efficient

You can combine this with normalization logic if needed.

3. Pythonic micro-optimization

Your original function can be simplified:

def is_palindrome(word):
    return word == word[::-1]


Same behavior, same complexity, just cleaner.


What I learned from solving a palindrome before asking AI
I learned that I can break a problem down and arrive at a correct solution on my own by using tools I already know, like string slicing and comparisons.

How my understanding is different now
Now I understand the problem more deeply, beyond just making the code work. I am more aware of time and space complexity, edge cases like capitalization and spaces, and how problem requirements affect the solution.

Could I now write similar functions without help?
Yes. I feel confident writing similar functions, like reversing a string or checking other patterns, because I understand the underlying logic.