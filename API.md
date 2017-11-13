## Prajna.init(Object)

Initailize a prajna instance

### Arguments
### Returns
### Example

```javascript
var prajna = Prajna.init({
    pageId: 'you-name-it',               // Unique page id
    pageUrl: 'http://localhost:8080/'    // [OPTIONAL] Page initail url
    channel: 'qrcode'                    // [OPTIONAL] channel info
    whitelist: [/bundle.js/]             // [OPTIONAL] regex match the reource or request
});
```

## prajna.start()

Start prajna service, after Initailizing the prajna instance

### Arguments
### Returns
### Example

```javascript
prajna.start();
```

## prajna.set(Object)

Set new prajna options

### Arguments
### Returns
### Example

```javascript
prajna.set({
    pageId: 'new-page',    // [OPTIONAL] Unique page id
    pageUrl: 'http://localhost:8080/#/new'    // [OPTIONAL] Page initail url
    channel: 'browser'    // [OPTIONAL] channel info
    whitelist: [/new-bundle.js/]    // [OPTIONAL] regex match the reource or request
});
```

## prajna.use(async Function)

Use a prajna middleware function

### Arguments
### Returns
### Example

```javascript
prajna.use(async (ctx, next) => {
    // ...
    next();
});
```

## prajna.pageView(Object)

Request a page view message for current page

### Arguments
### Returns
### Example

```javascript
prajna.pageView({
    key-first: 'padding info',
    key-second: 'padding info'
    // ...
});
```

## prajna.report(Object)

Report a prajna log message

### Arguments
### Returns
### Example

```javascript
prajna.report({
    level: 'ERROR',
    name: 'sample-error',
    padding: {
        key-first: 'padding info',
        key-second: 'padding info'
        // ...
    },
    content: 'Reporting a prajna log message'
});
```

## prajna.moduleClick()

Report after a page module being viewed

### Arguments
### Returns
### Example

```javascript
prajna.moduleClick({
    name: 'sample-click',
    padding: {
        key-first: 'padding info',
        key-second: 'padding info'
        // ...
    }
});
```

## prajna.moduleView()

Report after a page module being viewed

### Arguments
### Returns
### Example

```javascript
prajna.moduleView({
    name: 'sample-view',
    padding: {
        key-first: 'padding info',
        key-second: 'padding info'
        // ...
    }
});
```

## prajna.moduleEdit()

Report edit event on page

### Arguments
### Returns
### Example

```javascript
prajna.moduleEdit({
    name: 'sample-edit',
    padding: {
        key-first: 'padding info',
        key-second: 'padding info'
        // ...
    }
});
```
