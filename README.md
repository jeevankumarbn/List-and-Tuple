books = ["Harry Potter", "Data Structure and Algorithm", "Marvel", "Sunny Day"]
due_date = ("25/8/2027", "29/7/2026", "26/8/2026", "13/1/2027")

books_in_sets = set(books)
print("First Book: ",books[0]  , "Due Date is: ", due_date[0])

print(books_in_sets) 

books_in_sets.add("Sailor")
print("updated books: ",books_in_sets)

due_date_set = set(due_date)
due_date_set.add("1/1/2027")
print("Revised Due Dates: ",due_date_set)

print("Python Basics" in books_in_sets)

