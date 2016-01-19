
Part 1: Setting up a simple test

* get sources from https://github.com/vermegi/2015_xmasChapter.git
* explain application which is pretty empty, do a show all files, so people can see all files
* ga naar https://github.com/jasmine/jasmine 
* explain a bit
* Execute the following

npm i -g jasmine

* run jasmine command

jasmine

* this will give an error, since there is no jasmine configuration found. To get this, run jasmine init.

jasmine init 

* show in Solution what this generates --> spec/support/jasmine.json. Now jasmine does give error-free output.

jasmine

* But there are no tests yet. So let's initialize some:

jasmine examples

* show in solution what this generates

jasmine

* show output
* explain this way of working uses CommonJS modules
* change something in Player.js, eg.   this.isPlaying = true; -->   this.isPlaying = false;
* run tests again, explain result
* Extend SpecHelper.js:

          return {
              pass: player.currentlyPlayingSong === expected && player.isPlaying,
              message: "expected " + JSON.stringify(player.currentlyPlayingSong) + " to be " + JSON.stringify(expected) + " and expected isPlaying to be true but got " + player.isPlaying 
          }

* run tests again, show extended message.
		  

* have these tests run with ReSharper:
	* include all files in the project
	* add references in the test file to song, player and testhelpers
	* comment out require statements
	* run tests with resharper 
	* explain that there are runtime errors because of the module exports
	* explain squiglies from Resharper because of missing jasmine.js file. 
	--> so not the preferred way of working if you want to use Resharper
	* btw, cmd runner not working anymore now

* Now, when running with resharper --> very annoying that there is a new browser window each time
* put phantomjs.exe in c:\temp
* set phantomjs runner in resharper options
	
* undo all changes in git
* go back to VS, reload and rebuild

* include all files from jasmine standalone zipfile in jasmine directory in project
* explain running with resharper (add references)
* explain testrunner.html and debugging tests (add debugger; keyword, F12 in browser, rerun tests)

// after_adding_jasmine

--> run the tests with gulp

npm install --save-dev gulp-jasmine

jasmine = require('gulp-jasmine')

gulp.task('test', function() {
    return gulp
            .src(['./jasmine/src/*.js', './jasmine/spec/*.js'])
            .pipe(jasmine());
});

execute:

gulp test

This will fail, because we're testing client side code --> need to add require (which we're not going to do)

npm install --save-dev gulp-jasmine-browser

jasmine = require('gulp-jasmine-browser')

gulp.task('test', function() {
    var filesfortest = ['./jasmine/src/**/*.js', './jasmine/spec/**/*.js'];
    return gulp
            .src(filesfortest)
            .pipe(jasmine.specRunner())
            .pipe(jasmine.server({port:8888}));
});

execute 

gulp test

start browser window and go to localhost:8888}

... this is not really automatic, though, so let's add some extra stuff ...

npm install --save-dev gulp-watch
npm install phantomjs

watch = require('gulp-watch')

var filesfortest = ['jasmine/src/**/*.js', 'jasmine/spec/**/*.js'];

gulp.task('test', function() {
    return gulp
        .src(filesfortest)
        .pipe(jasmine.specRunner({console:true}))
        .pipe(jasmine.headless());
});

gulp.task('watch', function() {
    gulp.watch(filesfortest, ['test']);
});

execute

gulp watch

but we can do better with karma

npm install karma karma-jasmine karma-phantomjs-launcher karma-spec-reporter --save-dev

Server = require('karma').Server

gulp.task('ktest', function (done) {
  return new Server({
    configFile: __dirname + '/karma.conf.js',
    singleRun: true
  }, done).start();
});

add karma.conf.js

module.exports = function (config) {
    config.set({
        frameworks: ['jasmine'],
        reporters: ['spec'],
        browsers: ['PhantomJS'],
        files: [
          'Scripts/lib/jquery/dist/jquery.js',
          'jasmine/src/**/*.js',
          'jasmine/spec/**/*.js'
        ]
    });
};

execute gulp ktest

But this doesn't pick up changes

gulp.task('ktest', function (done) {
  return new Server({
    configFile: __dirname + '/karma.conf.js'
  }, done).start();
});

And we can do even better:

npm install karma-chrome-launcher --save-dev

        browsers: [
            'PhantomJS',
            'Chrome'
        ],

run again

npm install karma-ie-launcher --save-dev
npm install karma-firefox-launcher --save-dev

        browsers: [
            'PhantomJS',
            'Chrome',
            'IE8',
            'IE9',
            'IE10',
            'IE',
            'Firefox'
        ],

		
        customLaunchers: {
            IE10: {
                base: 'IE',
                'x-ua-compatible': 'IE=EmulateIE10'
            },
            IE9: {
                base: 'IE',
                'x-ua-compatible': 'IE=EmulateIE9'
            },
            IE8: {
                base: 'IE',
                'x-ua-compatible': 'IE=EmulateIE8'
            }
        }

see it fail on IE8, because we're using jquery 2.something

And now for some TDD:

describe('an AJAX form', function () {

    var $el, subject;
    beforeEach(function() {
        $el = $('<form action="/foo" method="post" />');
        subject = new AjaxForm($el);
    });

    describe('when the form is submitted', function() {

        var submitEvent;
        beforeEach(function () {
            spyOn($, 'ajax');
            submitEvent = $.Event('submit');
            subject.$form.trigger(submitEvent);
        });

        it('should prevent the default form submitted action', function() {
            expect(submitEvent.isDefaultPrevented()).toBeTruthy();
        });

        describe('the AJAX request', function() {
            it('should make a post', function() {
                expect($.ajax.calls.mostRecent().args[0].type).toEqual('post');
            });
            it('should go to /foo', function() {
                expect($.ajax.calls.mostRecent().args[0].url.indexOf('/foo')).not.toBe(-1);
            });
        });
    });
});

function AjaxForm($el) {
    this.$form = $el;
    this.form = $el[0];
    this.$form.on('submit', $.proxy(this.submit, this));
};

AjaxForm.prototype = {
    submit: function (e) {
        e.preventDefault();

        var _this = this;
        $.ajax({
            url: _this.form.action,
            type: _this.form.method
        });
    }
};

And now test that successcallback gets called:

describe('an AJAX form', function () {

    var $el, subject, successfunc; //hier
    beforeEach(function() {
        $el = $('<form action="/foo" method="post" />');
        successfunc = jasmine.createSpy('successfunc'); //hier
        subject = new AjaxForm($el, successfunc); //hier
    });

    describe('when the form is submitted', function() {

        var submitEvent, dataFromService; //hier
        beforeEach(function () {
            dataFromService = { yada: 'dada' }; //hier
            spyOn($, 'ajax').and.callFake(function (req) { //hier
                var d = $.Deferred(); //hier
                d.resolve(dataFromService); //hier
                return d.promise(); //hier
            }); //hier
            submitEvent = $.Event('submit');
            subject.$form.trigger(submitEvent);
        });

        it('should prevent the default form submitted action', function() {
            expect(submitEvent.isDefaultPrevented()).toBeTruthy();
        });

        describe('the AJAX request', function() {
            it('should make a post', function() {
                expect($.ajax.calls.mostRecent().args[0].type).toEqual('post');
            });
            it('should go to /foo', function() {
                expect($.ajax.calls.mostRecent().args[0].url.indexOf('/foo')).not.toBe(-1);
            });
        });

        it('triggers a success event', function() { //hier
            expect(successfunc).toHaveBeenCalledWith(dataFromService);
        });
    });
});

And some more TDD:

add StarRatingSpec.js:

describe('star rating', function () {

    var starRating;
    beforeEach(function() {
        starRating = new StarRating('<div>');
        starRating.render();
    });

    it('initially sets all stars as empty', function() {
        expect(starRating.el.find('.star').length).toBe(3);
        expect(starRating.el.find('.filled').length).toBe(0);
    });
});

and implementation:

var StarRating = function(el) {
    this.el = $(el);
};

StarRating.prototype.render = function () {
    var template = '<span class="star"></span>' +
        '<span class="star"></span>' +
        '<span class="star"></span>';
    this.el.append($(template));
};

a second and third test case:

describe('star rating', function () {

    var starRating, ratingServiceSpy;
    beforeEach(function() {
        ratingServiceSpy = {
            addRating: function () { }
        };
        spyOn(ratingServiceSpy, 'addRating');

        starRating = new StarRating('<div>', ratingServiceSpy);
        starRating.render();
    });

    it('initially sets all stars as empty', function() {
        expect(starRating.el.find('.star').length).toBe(3);
        expect(starRating.el.find('.filled').length).toBe(0);
    });

    describe('clicking on the first star', function () {

        beforeEach(function () {
            starRating.el.find('.star').eq(0).trigger('click');
        });

        it('will make a call to the rating service', function() {
            expect(ratingServiceSpy.addRating).toHaveBeenCalledWith(1);
        });
    });

    describe('clicking on the second star', function () {

        beforeEach(function () {
            starRating.el.find('.star').eq(1).trigger('click');
        });

        it('will make a call to the rating service', function() {
            expect(ratingServiceSpy.addRating).toHaveBeenCalledWith(2);
        });
    });
});

and implementation:

var StarRating = function(el, service) {
    this.el = $(el);
    this.service = service;
};

StarRating.prototype.render = function () {
    var _this = this;
    var template = '<span class="star" data-rating="1"></span>' +
        '<span class="star" data-rating="2"></span>' +
        '<span class="star" data-rating="3"></span>';
    this.el.append($(template));

    this.el.children().each(function() {
        $(this).on('click', $.proxy(_this.starIt, _this));
    });
};

StarRating.prototype.starIt = function (event) {
    this.service.addRating(
        parseInt($(event.currentTarget).data('rating'), 10))
};

And now expect the right amaount of stars to be filled:

describe('star rating', function () {

    var starRating, ratingServiceSpy;
    beforeEach(function() {
        ratingServiceSpy = {
            addRating: function () { }
        };

        starRating = new StarRating('<div>', ratingServiceSpy);
        starRating.render();
    });

    it('initially sets all stars as empty', function() {
        expect(starRating.el.find('.star').length).toBe(3);
        expect(starRating.el.find('.filled').length).toBe(0);
    });

    describe('clicking on the first star', function () {

        beforeEach(function () {
            spyOn(ratingServiceSpy, 'addRating')
                .and.callFake(function(req) {
                    var d = $.Deferred();
                    d.resolve(1);
                    return d.promise();
                });
            starRating.el.find('.star').eq(0).trigger('click');
        });

        it('will make a call to the rating service', function() {
            expect(ratingServiceSpy.addRating).toHaveBeenCalledWith(1);
        });

        it('fills one star', function () {
            expect(starRating.el.find('.star').length).toBe(3);
            expect(starRating.el.find('.filled').length).toBe(1);
        });
    });

    describe('clicking on the second star', function () {

        beforeEach(function () {
            spyOn(ratingServiceSpy, 'addRating')
                .and.callFake(function (req) {
                    var d = $.Deferred();
                    d.resolve(2);
                    return d.promise();
                });
            starRating.el.find('.star').eq(1).trigger('click');
        });

        it('will make a call to the rating service', function() {
            expect(ratingServiceSpy.addRating).toHaveBeenCalledWith(2);
        });
    });
});

and implementation:

var StarRating = function(el, service) {
    this.el = $(el);
    this.service = service;
};

StarRating.prototype.render = function () {
    var _this = this;
    var template = '<span class="star" data-rating="1"></span>' +
        '<span class="star" data-rating="2"></span>' +
        '<span class="star" data-rating="3"></span>';
    this.el.append($(template));

    this.el.children().each(function() {
        $(this).on('click', $.proxy(_this.starIt, _this));
    });
};

StarRating.prototype.starIt = function (event) {
    var _this = this;
    var data = parseInt($(event.currentTarget).data('rating'), 10);
    this.service.addRating(data)
        .done($.proxy(_this.updateStars, _this));
};

StarRating.prototype.updateStars = function(data) {
    for (var i = 0; i < data; i++) {
        this.el.children().eq(i).addClass('filled');
    }
}; 

after_second_tdd

And now for some KO testing.

add knockout bower component: 

  "dependencies": {
    "bootstrap": "^3.3.5",
    "knockout": "^3.4.0"
  }

run gulp task

add in karma.conf.js:

        files: [
          'Scripts/lib/jquery/dist/jquery.js',
          'Scripts/lib/knockout.js',
          'jasmine/src/**/*.js',
          'jasmine/spec/**/*.js'
        ],

run 

gulp ktest

add TodoSpec

describe('TodoViewModel', function () {
    var vm;

    beforeEach(function() {
        vm = new TodoVM();
    });

    it('has an empty list of todos', function() {
        expect(vm.todos().length).toBe(0);
//        expect(ko.isObservable(vm.todos)).toBeTruthy(); //niet echt nodig
    });

});

and implementation:

function TodoVM() {
    this.todos = ko.observableArray();
};

an extra test for adding a todo:

    describe('adding a todo item', function() {

        beforeEach(function() {
            vm.currentTodo("do something");
            vm.addTodo();
        });

        it('adds the current todo to the list of todos', function() {
            expect(vm.todos().length).toBe(1);
        });
    });
	
and implementation:

function TodoVM() {
    this.todos = ko.observableArray();
    this.currentTodo = ko.observable();
};

TodoVM.prototype.addTodo = function() {
    this.todos.push(this.currentTodo());
};

after_knockout_tdd

testing angular:

add angular in the bower file:

bower install angular --save
--> "angular": "~1.4.8"
bower install angular-mocks --save
--> "angular-mocks": "~1.4.8"

run

gulp

edit karma.conf.js:

        files: [
          'Scripts/lib/jquery/dist/jquery.js',
          'Scripts/lib/knockout.js',
          'Scripts/lib/angular.js',
          'Scripts/lib/angular-mocks.js',
          'jasmine/src/**/*.js',
          'jasmine/spec/**/*.js'
        ],
	
run 

gulp ktest

add test:

describe('PasswordController', function () {
    beforeEach(module('app'));

    var $controller;

    beforeEach(inject(function (_$controller_) {
        $controller = _$controller_;
    }));

    describe('$scope.checkStrength', function () {
        it('sets the strength to "strong" if the password length is >8 chars', function () {
            var $scope = {};
            var controller = $controller('PasswordController', { $scope: $scope });
            $scope.password = '123456789';
            $scope.checkStrength();
            expect($scope.strength).toEqual('strong');
        });
    });
});

and implementation:

var app = angular.module('app', []);
app.controller('PasswordController', function PasswordController($scope) {
    $scope.password = '';
    $scope.checkStrength = function () {
        if ($scope.password.length > 8)
            $scope.strength = 'strong';
    };
});
