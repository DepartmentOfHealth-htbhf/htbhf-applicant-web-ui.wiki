The application uses [`i18next`](https://github.com/i18next/i18next) for translating content. Visit the website for more information and documentation [https://www.i18next.com](https://www.i18next.com).

## Enabling locales

The configuration for internationalisation is located in [`server/internationalisation.js`](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/blob/master/src/web/server/internationalisation.js).

To enable translations for a locale, add the ISO language code to the `whitelist` property e.g. to enable Welsh:
```
i18next
  .init({
    whitelist: ['en', 'cy'],
      ...
  })
```

## Rendering static text

Instead of declaring static text directly in the view templates, translated strings are passed to the view at render. These translations are stored as JSON objects in the [`server/locales` directory](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/tree/master/src/web/server/locales).