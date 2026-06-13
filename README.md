# GEE252-Assignment
# =====================================
# Problem 1: Variables and Data Types
# =====================================

print("\n----- PROBLEM 1 -----\n")

market_name = "Balogun Market"
num_traders = 5000
location_coords = (6.4541, 3.3947)
is_open_sundays = False

print("Market:", market_name)
print("Type:", type(market_name))

print("Number of Traders:", num_traders)
print("Type:", type(num_traders))

print("Location Coordinates:", location_coords)
print("Type:", type(location_coords))

print("Open on Sundays:", is_open_sundays)
print("Type:", type(is_open_sundays))

total_revenue = 25000000

average_revenue = total_revenue / num_traders

print("Average Revenue Per Trader =", average_revenue)

# =====================================
# Problem 2: Lists and Basic Operations
# =====================================

print("\n----- PROBLEM 2 -----\n")

african_countries = [
    "Nigeria",
    "Ghana",
    "Kenya",
    "South Africa",
    "Egypt",
    "Senegal"
]

print("Original List:")
print(african_countries)

african_countries.append("Ivory Coast")

print("After Adding Ivory Coast:")
print(african_countries)

african_countries.insert(1, "Morocco")

print("After Inserting Morocco:")
print(african_countries)

african_countries.remove("Senegal")

print("After Removing Senegal:")
print(african_countries)

african_countries.sort()

print("Sorted List:")
print(african_countries)

print("Every Second Country:")
print(african_countries[::2])

print("Total Number of Countries:")
print(len(african_countries))

# =====================================
# Problem 3: Dictionaries
# =====================================

print("\n----- PROBLEM 3 -----\n")

african_capitals = {
    "Nigeria": "Abuja",
    "Ghana": "Accra",
    "Kenya": "Nairobi",
    "Egypt": "Cairo",
    "South Africa": "Pretoria"
}

print("Original Dictionary:")
print(african_capitals)

african_capitals["Ethiopia"] = "Addis Ababa"

print("After Adding Ethiopia:")
print(african_capitals)

african_capitals["South Africa"] = "Cape Town"

print("After Updating South Africa:")
print(african_capitals)

print("Countries:")
print(african_capitals.keys())

print("Capitals:")
print(african_capitals.values())

print("Capital of Nigeria:")
print(african_capitals["Nigeria"])

# =====================================
# Problem 4: Loops
# =====================================

print("\n----- PROBLEM 4 -----\n")

print("Population Growth Over 5 Years")

population = 1000000

for year in range(1, 6):
    population = population + 50000
    print("Year", year, "Population:", population)

print("\nMultiplication Table of 7")

for i in range(1, 11):
    print("7 x", i, "=", 7 * i)

print("\nLetters in AFRICA")

for letter in "AFRICA":
    print(letter)

print("\nCountdown")

count = 10

while count >= 1:
    print(count)
    count -= 1

print("Blast Off!")

# =====================================
# Problem 5: Conditional Statements
# =====================================

print("\n----- PROBLEM 5 -----\n")

rainfall = float(input("Enter rainfall amount in mm: "))

if rainfall > 300:
    print("Flood Risk")

elif rainfall >= 200:
    print("Heavy Rain")

elif rainfall >= 100:
    print("Moderate Rain")

elif rainfall >= 1:
    print("Light Rain")

else:
    print("Dry")
    
    # =====================================
# Problem 6: Functions
# =====================================

print("\n----- PROBLEM 6 -----\n")

def calculate_crop_yield(area, yield_per_hectare):
    total_yield = area * yield_per_hectare
    return total_yield

result = calculate_crop_yield(50, 3)

print("Total Crop Yield:", result, "tons")
