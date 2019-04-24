https://app.pluralsight.com/player?course=angularjs-directive-fundamentals
Course website -  http://github.com/joeeames/angularjsdirectivesfundamentals/wiki

# Your First Directive
## User Info Card Directive
- 4 ways to specify a directive - attribute, element, class, comment
- attributes - modify an existing element, element - adding a new object to the page
- define directive using `angular.module('myModule').directive('userInfoCard', function(){ return { } })`. The directive name is used in camel-case in the html file and can be prefixed with 'data' to form valid html `<div user-info-card></div>`
- template property: `template: "User Info Card"`
- restrict property: `restrict: "E"`. Other options are `A`, `C` and `M`.  They can be concatenated to support multiple directive types are required.
