`xliffmerge` has some tooling for [ngx-translate](https://github.com/ngx-translate/core) (starting with version 0.2.0).

It supports extraction of translation files for `ngx-translate` (`json`-files) from the translated `xlf` or `xmb`-files.

# How to use it
The general idea is
* put the texts, that you want to use with `ngx-translate`, into a template of a component of your app.
* translate it together with all other messages in the normal way.
* let `xliffmerge` generate a translation file to be used with `ngx-translate`

## Create a component containing the `ngx-translate` relevant texts
This component will never be shown in your application.
It is only used to get the messages extracted.

```
# create a component using angular-cli
cd myapp/src/app
ng g c NgxTranslateData
```

Mark the messages with `i18n="my.app.key|ngx-translate"`.
```html
<!-- ngx-translate-data.component.html -->
<h1>Data used with ngx-translate</h1>
<p>This component will never be shown in the app</p>
<ul>
  <li i18n="appTitle|ngx-translate">Sample App Title</li>
  <li i18n="messages.example|ngx-translate">{{priority}}: A message from a service</li>
</ul>
```

## Extract the data

# Comparison ng i18n and ngx-translate

TODO work in progress