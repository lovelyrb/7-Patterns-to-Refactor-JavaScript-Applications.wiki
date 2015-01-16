h1. Query Objects
Database queries, even simple ones, can be both repetitive and hard to read and comprehend. With more complex queries, especially ones that embed data from multiple collections or tables, this process can get messy to write and even messier to maintain.

Query objects provide a nice tool for extracting query logic and associated operations into a contained module, pulling the logic out into a more maintainable and readable structure, while also providing a very readable API where the query object is used.

Example
Let’s imagine an API endpoint that returns a JSON representation of all students that are currently passing. Without using Query Objects, we might have a function in an API controller method or a Service Object that could look like this (note the user of DetermineStudentPassingStatus, the example from the Service Objects post):

<pre><code>
// expecting all collection variables to be defined 
 
var _ = require('underscore');
var Q = require('q');
var DetermineStudentPassingStatus = require('./determineStudentPassingStatus');
 
var getCurrentlyPassingStudents = function() {
  var token = Q.defer();
  
  // find all current students
  studentCollection.findAll({ isCurrent: true }, function( students ) {
    var studentIds = _( students ).pluck('_id');
    
    // find all assignments for those current students
    assignmentsCollection.findAll({ studentId: { $in: studentIds }}, function( assignments ) {
      var passingStudentIds = [];
      
      // group the assignments by studentId and then assess passing status
      // adding the studentId to the array of passing students if passing
      _( assignments ).chain()
        .groupBy('studentId')
        .each( function( assignments, studentId ) {
          var passingStatus = new DetermineStudentPassingStatus( studentId ).run( assignments );
          if ( passingStatus === true )
            passingStudentIds.push( studentId );
        })
        .value();
 
      // filter all current students down to those that are passing
      // and resolve the deferred
      var passingStudents = _( students ).filter( function( student ) {
        return passingStudentIds.indexOf( student._id ) !== -1;
      });
      token.resolve( passingStudents );
    })
  })
 
  return token.promise;
};
</code></pre>
Not only are we entering into some deep layers of callback hell, we’ve also written some code that is very difficult to read. We can create a much more expressive module if we use a Query Object.


<pre><code>
var _ = require('underscore');
var async = require('async');
var Q = require('q');
 
var CurrentlyPassingStudentsQuery = function() {};
 
CurrentlyPassingStudentsQuery.prototype = _.extend( CurrentlyPassingStudentsQuery.prototype, {
  
  run: function() {
    this.deferred = Q.defer();
 
    _.bindAll( this, 'fetchCurrentStudents', 'fetchAssignmentsForCurrentStudents', 'compilePassingStudentIds', 'filterAllPassingStudents', 'result' );
    async.waterfall([
      this.fetchCurrentStudents,
      this.fetchAssignmentsForCurrentStudents,
      this.filterAllPassingStudents
    ], this.result );
 
    return this.deferred.promise;
  },
 
  fetchCurrentStudents: function( next ) {
    studentCollection.findAll({ isCurrent: true }, function( currentStudents ) {
      next( null, currentStudents );
    });
  },
 
  fetchAssignmentsForCurrentStudents: function( currentStudents, next ) {
    var currentStudentIds = _( currentStudents ).pluck('_id');
    
    assignmentsCollection.findAll({ studentId: { $in: studentIds }}, function( assignments ) {
      next( null, currentStudents, assignments );
    });
  },
 
  compilePassingStudentIds: function( currentStudents, assignments, next ) {
    var passingStudentIds = [];
      
    _( assignments ).chain()
      .groupBy('studentId')
      .each( function( assignments, studentId ) {
        var passingStatus = new DetermineStudentPassingStatus( studentId ).run( assignments );
        if ( passingStatus === true )
          passingStudentIds.push( studentId );
      })
      .value();
 
    next( null, passingStudentIds );
  },
 
  filterAllPassingStudents: function( passingStudentIds, next ) {
    var currentlyPassingStudents = _( students ).filter( function( student ) {
      return passingStudentIds.indexOf( student._id ) !== -1;
    });
    next( null, currentlyPassingStudents );
  },
 
  result: function( err, currentlyPassingStudents ) {
    if ( err ) {
      this.deferred.reject( err );
    } else {
      this.deferred.resolve( currentlyPassingStudents );
    }
  }
 
});
</code></pre>


Encapsulating all associated operations for this query feels more organized and gives you an expressive API to integrate into your application. For example, in an Express controller method:


<pre><code>
var CurrentlyPassingStudentsQuery = require('./currentlyPassingStudentsQuery');
 
// for route GET /api/students/passing
var currentlyPassingStudents = function( req, res ) {
  new CurrentlyPassingStudentsQuery().run()
    .then(function( currentlyPassingStudents ) {
      res.send( 200, currentlyPassingStudents );
    })
    .fail(function( err ) {
      res.send( 422, err );
    });
};
</code></pre>


The data being returned to this API call will be raw, unformatted data directly from the data store, which is almost never what you want. For this example, the Query Object can be paired well with a View Object (covered next in this series), which provides a place for data transformations to prepare the data for presentation.

Another thing worth mentioning is that this pattern opens up some very interesting opportunities for composition. For example, there may be many places where you want to find all assignments for a given set of students, so we could extract that process into a separate Query Object and use it in the #fetchAssignmentsForCurrentStudents method.

Testing
Constructing Query Objects outside of the context in which they are used makes testing supremely simple. If you’re using a testing database, it’s all a matter of populating the necessary data to provide meaningful query results, running the Query Object, and then making sure the results are accurate.

<pre><code>
var expect = require('chai').expect;
var CurrentlyPassingStudentsQuery = require('./currentlyPassingStudentsQuery');
 
describe('CurrentlyPassingStudentsQuery', function(){
  var currentlyPassingStudents;
  var err;
 
  before(function( done ){
    // first build all records in the necessary 
    // tables for testing (steps not shown)
    // then run the Query Object
    new CurrentlyPassingStudentsQuery().run()
      .then( function( _currentlyPassingStudents ) {
        currentlyPassingStudents = _currentlyPassingStudents;
        done();
      });
      .fail( function( _err ) {
        err = _err;
        done();
      });
  });
 
  it('returns the correct set of records', function(){
    expect( currentlyPassingStudents ).to.have.length( expectedLength ); //however many you are expecting
  });
 
});
</code></pre>

In the next post, we’ll take a look at View Objects, which are great tools for isolating view-specific model transformations.