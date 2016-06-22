To add a new component:

1. Add a new directory in src/components. Use hyphens, e.g. new-comp.
2. Create two files in this directory, new-comp.js and new-comp.html.
3. Add the following line to src/app/startup.js
`ko.components.register('new-comp', {require: 'components/new-comp/new-comp'});`
4. Fill the new-comp.js file with the following template

    define(['knockout', 'text!./new-comp.html', 'knockout-postbox'], function(ko, template) {
        function ViewModel() {
            var self = this;
            self.globalVar = null;
        };
        
        return {
            viewModel: ViewModel,
            template: template
        };
    });

All code goes in ViewModel.