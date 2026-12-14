# Smart Allergy Food Recommender

An OWL ontology, built in Protégé, that models people, foods and allergens. A reasoner uses it to infer which foods each person cannot eat and which foods are safe for them.

## Repository Contents

```
├── SmartAllergyFoodRecomender.owl
├── README.md
└── screenshots/
    ├── ontology-diagram.png
    └── individuals-and-inference.png
```

## Ontology Structure

### Classes

| Class | Description |
|-------|-------------|
| `Person` | People who may have allergies |
| `Food` | Dishes and food items |
| `Allergen` | Substances that cause allergic reactions |
| `DairyAllergen`, `EggAllergen`, `PeanutAllergen` | Subclasses of `Allergen` |

`Person`, `Food` and `Allergen` are disjoint, and so are the three allergen subclasses.

### Object Properties

| Property | Domain | Range | Inverse |
|----------|--------|-------|---------|
| `hasAllergy` | Person | Allergen | `isAllergyOf` |
| `containsAllergen` | Food | Allergen | `isAllergenIn` |
| `cannotEat` | Person | Food | `isCannotEatBy` |

### Inference Rule

`cannotEat` is derived through a property chain:

```
hasAllergy ∘ inverse(containsAllergen) ⊑ cannotEat
```

If a person is allergic to an allergen and a food contains that allergen, the reasoner infers that the person cannot eat that food.

### Defined Classes

| Group | Classes |
|-------|---------|
| People | `PersonWithAllergy`, `EggAllergicPerson`, `DairyAllergicPerson`, `PeanutAllergicPerson` |
| Foods | `FoodWithAllergen`, `AllergenFreeFood`, `EggContainingFood`, `DairyContainingFood`, `PeanutContainingFood`, `UnsafeFood` |
| Per person | `SafeFoodForEman` / `UnsafeFoodForEman`, `SafeFoodForMenna` / `UnsafeFoodForMenna`, `SafeFoodForRola` / `UnsafeFoodForRola` |

### Individuals

| Type | Individuals |
|------|-------------|
| Persons | `Eman` (allergic to eggs), `Menna` (allergic to milk), `Rola` (allergic to peanuts) |
| Foods | `Cake` (milk), `Omllette` (eggs), `peanutsandwitch` (peanuts), `Salad` (no allergens) |
| Allergens | `Eggs`, `Milk`, `Peanuts` |

### Expected Inference Results

| Person | Cannot eat |
|--------|-----------|
| Eman | Omllette |
| Menna | Cake |
| Rola | peanutsandwitch |

`Salad` contains no allergens, so it is safe for everyone.

## Diagrams

### Classes and properties

![Ontology structure](screenshots/ontology-diagram.png)

### Individuals and inferred relations

Solid lines are asserted facts. Dashed purple lines are inferred by the reasoner.

![Individuals and inference](screenshots/individuals-and-inference.png)

## How to Use

1. Open `SmartAllergyFoodRecomender.owl` in [Protégé](https://protege.stanford.edu/) using **File → Open**.
2. Start the reasoner from **Reasoner → HermiT → Start reasoner**.
3. Go to the **Individuals** tab and select a person such as `Eman` to see the inferred `cannotEat` foods.
4. Go to the **Classes** tab and select a class such as `UnsafeFoodForEman` to see its inferred members.
