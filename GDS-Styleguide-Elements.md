# GDS Style Guide CSS Elements
Government Digital Service style guide CSS elements. The CSS files are on the Github and can be included within the project.

## Elements Github
https://github.com/alphagov/govuk_elements/tree/master/public/sass/elements

## Preview Elements
http://govuk-elements.herokuapp.com/

http://govuk-elements.herokuapp.com/form-elements/

http://govuk-elements.herokuapp.com/data/

http://govuk-elements.herokuapp.com/colour/

## Copied from ODP:

All public facing digital services must use GOV.UK styles in order to pass the [digital service standard](https://www.gov.uk/service-manual/service-standard/make-the-user-experience-consistent-with-govuk) and go live. The styles are a living design and are being continually updated to improve user experience.

GDS has provided a number of repositories/tools to help designers and developers use the GOV.UK styles and assets in their projects. Using these will allow you to include the CSS, fonts, images, Javascript and layout templates in a way that will make updating them easier and allow you to bring design elements created for other projects into your own.

## Developers

**To bring GOV.UK styles into your project you need to include two things:**

* [govuk_template](https://github.com/alphagov/govuk_template) for versioned compiled styles and assets with layout html
* [govuk_frontend_toolkit](https://github.com/alphagov/govuk_frontend_toolkit) for versioned raw SASS to reference in your own styles

If you are making a Ruby, PHP or Node application these are available via [gem](https://rubygems.org/gems/govuk_frontend_toolkit), [composer](https://github.com/PurpleBooth/govuk_frontend_toolkit_composer) or [npm](https://www.npmjs.com/~alphagov), with instructions and examples of how to use the packages in your application in the [toolkit readme](https://github.com/alphagov/govuk_frontend_toolkit).

If not you can use one of the dependency management tools above (e.g. [npm](https://www.npmjs.com/)) or create a script to download and extract a zip of the latest [release](https://github.com/alphagov/govuk_frontend_toolkit/releases).

Once you have the govuk_template and govuk_frontend_toolkit dependencies you will need to include them in your solution via a build task to copy the assets to your static assets folder, copy the template to your templates folder and compile your application scss file referencing govuk_frontend_toolkit SASS. An example shell script doing this can be found [here](https://github.com/UKForeignOffice/fco-services-node/blob/8ebc00ac8db0dc30c6f1401233ffad18db6c0d0d/build.sh).

There are [releases](https://github.com/alphagov/govuk_template/releases) of govuk_template for the following template languages:
* html
* django
* ejs
* jinja (nunjunks)
* liquid
* mustache
* play

By bringing GOV.UK styles into your application this way you can easily update your solution to the latest version, share design elements from other projects and avoid messy manual hacks in HTML/CSS.

## Designers

GDS has provided an easy to use [node application](https://github.com/alphagov/govuk_prototype_kit) to prototype your service. There are instructions on how to use it and deploy to Heroku so it can be shared.

**Service prototypes:**

* [Defra](http://rural-payments-styleguide.herokuapp.com/)
* [MoJ NOMS APVS](https://apvs-alpha-ux.herokuapp.com/) (kainos/apvskainos16)
* [Land registry](http://land-registry-elements.herokuapp.com/)
* [Digital marketplace](http://alphagov.github.io/digitalmarketplace-frontend-toolkit/)

There is also a [GOV.UK elements page](http://govuk-elements.herokuapp.com/) and [repository](https://github.com/alphagov/govuk_elements) which has helpful examples of complex web controls.

## Links

* [alphagov frontend toolkit](https://github.com/alphagov/govuk_frontend_toolkit)
* [alphagov template page](http://alphagov.github.io/govuk_template/)
  * [Release page with downloads](https://github.com/alphagov/govuk_template/releases)
* [alphagov npm](https://www.npmjs.com/~alphagov)
  * [npm nunjunks template dependency used in govuk_prototype_kit](https://www.npmjs.com/package/govuk_template_jinja)
* [alphagov elements](https://github.com/alphagov/govuk_elements)
  * [Hosted example site](http://govuk-elements.herokuapp.com/)
* [GOV.UK Prototype kit](https://github.com/alphagov/govuk_prototype_kit)





