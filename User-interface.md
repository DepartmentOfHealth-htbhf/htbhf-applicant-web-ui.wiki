## Design patterns

The application implements the GOV.UK design system. Visit the project website [https://design-system.service.gov.uk](https://design-system.service.gov.uk) for more information and documentation.

## Templating

All templates for rendering the user interface are located in the [`views` directory](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/tree/master/src/web/views).

### Components

#### Nunjucks

The application uses the Nunjucks templating language to implement the GOV.UK design system. Visit the website [https://mozilla.github.io/nunjucks](https://mozilla.github.io/nunjucks) for more information and documentation.

#### GOV.UK design system components

GOV.UK provide Nunjucks implementations for all of the design system components. When developing templates it is advisable to always implement the Nunjucks version of a component i.e. avoid using the plain HTML implementation where possible. This abstracts component implementation detail away from the application (where possible) and facilitates upgrading the GOV.UK design system.

#### Custom components

Custom components should be created as macros inside the [`/views/macros` directory](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/tree/master/src/web/views/macros). The convention is to namespace a custom macro with `htbhf-` allowing easy distinction between GOV.UK and custom components. e.g:
```
// views/macros/htbhf-my-component.njk

{% macro htbhfMyComponent(params) %}
  <div class="c-htbhf-my-component">
    ...
  </div>
{% endmacro %}
```