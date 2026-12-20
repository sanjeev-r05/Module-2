<img width="811" height="151" alt="Screenshot 2026-12-20 193846" src="https://github.com/user-attachments/assets/47d13920-60bb-4aef-866a-9a42e5418959" />## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
```
num=int(input()) 
rev=0 temp=num 
while temp>0: 
   rev=(10*rev)+temp%10 
   temp//=10 
   if rev==num: 
      print(f"The given number {num} is a Palindrome.") 
   else: 
      print(f"The given number {num} is not a palindrome.")
```
## Output

<img width="811" height="151" alt="Screenshot 2026-12-20 193846" src="https://github.com/user-attachments/assets/a411c730-84f1-41f8-974f-1846f3fefeba" />

## Result
Thus the python program to check palindrome is done and the output is verified
