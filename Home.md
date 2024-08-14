# @kickops/cc | docs

### Exposed Types

#### Flag

> All supported flags.
> 
> The definition order also mirrors how cards are parsed, since some minor issuers have ranges that might overlap with other flags.

```ts
type Flag =
  | 'amex'
  | 'diners'
  | 'discover'
  | 'elo'
  | 'aura'
  | 'mastercard'
  | 'visa'
  | 'jcb'
  | 'hipercard'
  | 'banescard'
  | 'maxxvan'
  | 'cabal'
  | 'goodcard'
  | 'credz'
  | 'sorocred'
  | 'personal'
  | 'valecard';
```

-----


### Non-exposed Types

#### ValidationConfig

> Configuration options for the validation functions.

```ts
type ValidationConfig = {
  cards: Array<Flag>
};
```

##### Properties

|Name|Type|Description|
|:----:|:----:|:-----------:|
|`cards`|`Flag[]`|When defined, restricts the flags supported by the current application.|

-----

### Functions

#### getFlag

> Returns the credit card issuer flag, in lowercase.

```ts
getFlag(number: string): Flag | false;
```

#### getFlagName

> Returns the credit card issuer flag name.

```ts
getFlagName(number: string): Flag | false;
```

#### getFlagNameFromSlug

> Returns the credit card name related to the given slug, an empty string is returned if the slug doesn't have a matching name.

```ts
getFlagNameFromSlug(flag: Flag | string): string;
```

#### isValid

> Validates the credit card using Luhn's algorithm.
> 
> Most of the times, this one's perfectly fine to use.

```ts
isValid(number: string, options: ValidationConfig): boolean;
```

#### isDigitValid

> Validates the credit card number's checksum digit.
> 
> If you require the validation of the checksum, this one method should be used together with `isValid`.

```ts
isValid(number: string, options: ValidationConfig): boolean;
```

#### isCvvValid

> Checks if the provided Card Verification Value is valid for the card flag.

```ts
isCvvValid(number: string, cvv: string): boolean;
```

#### isExpDateValid

> Validates expiration dates.

```ts
isExpDateValid(month: string, year: string): boolean;
```

---

_&copy; 2024 Kickops_
