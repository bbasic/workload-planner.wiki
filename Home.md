
#Workload Planner
Project for creating timetables aka schedules for persons executing the work where the workload is distributed equally over a period of time. 
Default period will be one month, and the distribution of workload will be considering time deviations concerning individual person’s workload from last month.

First implementation should provide these features:
  
  * Handling persons. Firstname and lastname are sufficient for now.

## Technologies
  * [AngularJS](https://angularjs.org)
  * [generator-gulp-angular](https://github.com/Swiip/generator-gulp-angular)
  * [CoffeeScript](http://coffeescript.org/)
  * [UI Bootstrap](http://angular-ui.github.io/bootstrap/) Bootstrap components written in pure AngularJS by the AngularUI Team
  * [AngularUI Router](https://github.com/angular-ui/ui-router) The de-facto solution to flexible routing with nested views

## GitHub Pages
[Deploying to GitHub Pages](https://github.com/yeoman/generator-gulp-webapp/blob/master/docs/recipes/gh-pages.md). 

Don't forget to add `var $ = require('gulp-load-plugins')({lazy: true});` to `gulpfile.js`

You will also need to install `npm install --save-dev gulp-clean`.


##To consider

### Technologies
  * [Angular Material](https://material.angularjs.org/latest/)
  * [Angular Material Kitchen Sink](http://mattspaulding.github.io/angular-material-kitchen-sink)
  * [Angular Material Kitchen Sink (Another)](http://flowersinthesand.github.io/material/#/kitchen-sink)
  * [Angular Material Icons ng-md-icons](https://klarsys.github.io/angular-material-icons/)
    * Use [SVG-Morpheus](https://github.com/alexk111/SVG-Morpheus). JavaScript library enabling SVG icons to 
morph from one to the other. It implements Material Design's Delightful Details transitions. 

### How-To
  * [Creating Angular Material Navigation Menu](http://brilliantbritz.com/2015/06/17/creating-your-own-angular-material-right-navigation-menu/)
  * [Angular new router](https://angular.github.io/router/)