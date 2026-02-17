# Python-program-108
EXERCISE FOR IMPLEMENTING FILES CONCEPT
file = "sample.txt"with open(file, "w") as f:f.write("Python is easy to learn.\n")
f.write("File handling is important.\n")with open(file, "a") as f:
f.write("Practice makes perfect.\n")with open(file, "r") as f:text = f.read()
print("File Content:\n", text)
print("Lines:", text.count("\n"))
print("Words:", len(text.split()))
print("Characters:", len(text))
print("Python count:", text.count("Python"))

Output:File Content:Python is easy to learn.File handling is important.Practice makes perfect.Lines: 3Words: 12Characters: 77Python count: 19. EXERCISE USING STRINGS AND THEIR BUILT-IN FUNCTIONStext = " Hello Python World! "print("Length:", len(text))print("Uppercase:", text.upper())print("Lowercase:", text.lower())print("Trimmed:", text.strip())print("Replace 'Python' with 'Programming':", text.replace("Python", "Programming"))print("Count of 'o':", text.count("o"))print("Starts with 'Hello':", text.strip().startswith("Hello"))print("Ends with 'World!':", text.strip().endswith("World!"))words = text.strip().split()print("Words:", words)print("Joined with '-':", "-".join(words))Output:Length: 23Uppercase: HELLO PYTHON WORLD!Lowercase: hello python world!Trimmed: Hello Python World!Replace 'Python' with 'Programming': Hello Programming World!Count of 'o': 3Starts with 'Hello': TrueEnds with 'World!': TrueWords: ['Hello', 'Python', 'World!']Joined with '-': Hello-Python-World!
