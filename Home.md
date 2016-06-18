## Integrating PureMetrics on your website
Add the following code snippet in the `head` section of your website
```javascript
<script>
    var _pmq = _pmq || [];
    _pmq.push(['setAccount', '<---PROJECT_ID GOES HERE--->']);
    _pmq.push(['sessionStart']);
    (function(d, t) {
    var g = d.createElement(t),
        s = d.getElementsByTagName(t)[0];
    g.src = 'https://cdn.puremetrics.io/lib/puremetrics-latest.min.js';
    g.async = true;
    s.parentNode.insertBefore(g, s);
}(document, 'script'));
</script>
```

Replace `<---ACCOUNT_ID GOES HERE--->` with your project id

## Integrating PureMetrics to your Chrome Plugin
The starting steps are same as above only instead of 
```javascript
_pmq.push(['sessionStart']);
```
call
```javascript
_pmq.push(['sessionStart', 'plugin']);
```
This allows us to tag the source of the session.

You'll also need to ensure that your extension has access to load the resource by relaxing the default content security policy. The policy definition in your `manifest.json` might look like:

```json
{

  "content_security_policy": "script-src 'self' https://cdn.puremetrics.io; object-src 'self'",

}
```

_This is an alpha release for the PureMetrics Javascript SDK. APIs might change in future._