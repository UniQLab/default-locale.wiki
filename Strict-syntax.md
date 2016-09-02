## Strict syntax

There are two ways to use our util. 

If you want to protect yourself from the use of locales that do not exist yet, then this type of syntax is for you :cupid:.

The peculiarity of this syntax is that if the requested locale exists, it is returned :house_with_garden:, but if not, an error :boom: is generated.

_This can be prevented by using the try-catch design._

### Examples
### With _catch..._
```javascript
	try {
		const resource = DefaultLocale.getString('catName', 'de');
	} catch (e) {
		// Error was thrown
	}
```

### ...or without
```javascript
    const resource = DefaultLocale.getString('catName', 'de'); // if field is missing it is fails
```