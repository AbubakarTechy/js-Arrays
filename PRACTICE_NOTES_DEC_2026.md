# JavaScript Array Methods Practice

```js
const prices = [120, 80, 250, 60];

const discounted = prices.map(price => price * 0.9);
const affordable = prices.filter(price => price < 150);
const total = prices.reduce((sum, price) => sum + price, 0);
const hasPremium = prices.some(price => price > 200);

console.log({ discounted, affordable, total, hasPremium });
```

## Choose the right method
- `map`: transform every item.
- `filter`: keep items that pass a condition.
- `find`: return the first matching item.
- `some`: check whether at least one item matches.
- `every`: check whether all items match.
- `reduce`: combine items into one result.

Try these methods with an array of student records.