# Building Data

The plans, areas, prices, the drawing of the house and the hours of sun are not typed in. They are counted from one description of the building in [`src/lib/building.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/building.ts), so they cannot disagree with each other. The building is invented; the rules below are too, and they describe no market.

## What is described

A floor is 30 by 14 metres and there are seven floors, from 0 to 6. `x` runs east and `y` runs north. Three things are written by hand:

| Data | Content |
| --- | --- |
| `TYPES` | Four types of flats: rooms, doors, windows and furniture in metres |
| `TYPICAL`, `PENTHOUSE` | Where flats stand on a floor, on which side, and whether the plan is mirrored |
| `OFFERS` | One letter for each flat: `S` for sale, `R` to rent, `s` and `r` reserved, `x` sold, `o` let |

| Type | Width | Area | Flats |
| --- | --- | --- | --- |
| Studio | 5.2 m | 30.0 m² | 5 |
| 2 rooms | 8 m | 45.8 m² | 11 |
| 3 rooms | 11 m | 62.4 m² | 14 |
| 4 rooms | 12 m | 67.8 m² | 6 |

All flats are 6.2 m deep. Together there are 36.

## Areas

The area of a room is the area of its shape less 6 cm along its whole outline, which is half of a partition wall. The area of a flat is the sum of its rooms.

## Plans

[`FlatPlan.vue`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/components/FlatPlan.vue) draws the same rooms, openings and furniture as SVG. North is up. In the comparison the plans get one common width in metres, so a larger room looks larger. [`label.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/label.ts) looks for a place for each room name where it covers the least furniture and no swinging door.

![The plan of flat 1.03 with sizes in metres](https://raw.githubusercontent.com/dawidolko/Rent-App-Vue/main/docs/screenshots/flat.webp)

## Prices

For a flat for sale the price of a metre is a sum, in zloty:

| Part | Amount |
| --- | --- |
| Base | 11,900 |
| Each floor above the ground floor | 190 |
| South side | 450 |
| Corner flat | 250 |
| Type | studio 1,500, 2 rooms 700, 3 rooms 0, 4 rooms -300 |

The price is the area times this amount, plus outdoor space at 900 a metre for a garden, 2,500 for a balcony and 3,200 for a terrace, rounded to a thousand.

Example, flat 3.02: 11,900 + 3 × 190 + 450 + 700 = 13,620 for a metre. 45.8 × 13,620 + 5.0 × 2,500 = 636,296, shown as PLN 636,000.

A monthly rent is the area times (43 + 0.8 for each floor + the type amount divided by 110), plus 350, rounded to 50. The building fee is 9.5 for a metre, rounded to 10.

## Drawing of the house

[`view.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/view.ts) turns a point in metres into a point of the picture with a fixed parallel projection. The house is seen from the south-east; turning it shows the opposite corner. When a floor is chosen, the floors above are left out and its walls are cut at 1.15 m, so the rooms can be seen.

![The building with lit windows of free flats](https://raw.githubusercontent.com/dawidolko/Rent-App-Vue/main/docs/screenshots/home.webp)

## Sun

[`sun.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/sun.ts) counts the height and direction of the sun for a latitude of 52 degrees, on the longest day, at the equinox and on the shortest day. Hours are solar, so the sun is highest at 12. The day is checked in steps of five minutes.

| Windows | June | March | December |
| --- | --- | --- | --- |
| South | 9.1 h | 11.8 h | 7.6 h |
| East | 8.2 h | 6.0 h | 3.8 h |
| West | 8.2 h | 6.0 h | 3.8 h |
| North | 6.8 h | 0 h | 0 h |

The same position sets the light on the walls and the shadow of the house. Trees, clouds and other buildings are not counted.

![The guide to sunlight with hours for each side](https://raw.githubusercontent.com/dawidolko/Rent-App-Vue/main/docs/screenshots/sunlight.webp)

## Changing the building

Change the data in `building.ts` and run `npm test`. [`tests/building.test.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/tests/building.test.ts) fails when the rooms do not add up to the whole flat, flats overlap or stand outside the house, furniture stands past the side walls, or a flat has no front door. Some tests name the present number of flats, so a different building needs a change there too. After a visible change run `npm run build` and `npm run images`.
