## Integrating PureMetrics on your website
Add the following code snippet in the `head` section of your website
```javascript
<script>
    var _pmq = _pmq || [];
    _pmq.push(['setAccount', '<---PROJECT_ID GOES HERE--->']);
    _pmq.push(['sessionStart', 'plugin']);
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
