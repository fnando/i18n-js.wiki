Sometimes you might want to split your translations in different ways e.g. one for each locale.

## Configuration

You can configure this in `config/i18n-js.yml`. For example:

	translations:
    		- file: "public/javascripts/i18n/%{locale}.js"
      		only: '*' 
      		
This tells i18n-js to create a translation file for each locale. If you do this you probably don't want to have `//= require i18n/translations` in your application manifest (as this includes all the translations).

## Include them in your page

In you page you need to include the particular translations you want to use by doing something like:

	<%= javascript_include_tag "/javascripts/i18n/#{I18n.locale}.js" %>
	
## Generate the translation

Now that `//= require i18n/translations` is not in the application manifest anymore the translations won't be generated automatically. You have two options to generate them:

- Run `rake i18n:js:export`, you will need to run this on every change of the locale files.
- Include `config.middleware.use I18n::JS::Middleware` in your `config/application.rb`, this will auto generate the translations.