# Course Project Ideas for Murray State Students

## CSC-445

For the algorithms course, I think there are probably quite a few possibilities.

### Test Dependencies

We would like to be able to create a graph representing test dependencies so that
we can determine when it is possible to ignore certain tests due to previous results.
The part that is more related to the course would be that we don't necessarily want a
user to have to explicitly define this graph. What would be interesting for this
course, I think, is that once the graph is defined, we must generate an execution
order for the tests that respects all dependencies.

## CSC-410

Looking at the parallel aspect of this, I think there are a couple of options.
One idea we could do is parallelize the testing of data by concurrently 
executing tests on a sample, the other idea would be to parallelize the process
by dividing the data and testing the subsets concurrently. In reality, it would
be good if we did both.

### Concurrent Tests

On the concurrent testing side, we would want to build up a graph of dependencies
for our tests, then determine which tests can be executed simultaneously based
on that graph. 

Another idea that might be interesting is to simply divide the graph into 
"equal sized" subgraphs (for some definition of equal sized) that may potentially
have some overlap, and execute the subgraphs independently. We would waste
resources because some work would be repeated and we would need to make sure
that executing the same tests multiple times doesn't affect the final result,
but it still might be easier to do (though it might not be interesting enough 
for a class project).

#### Where does concurrency occur?

In either case, we have concurrent tests that can be executed, but executed
where? I think we could simply do this locally on the processor by having
a thread for each subgraph, or we could distribute to different machines.

If we use a framework like Akka, we could even make this choice configurable
by simply distributing to an actor system that may or may not be distributed
across machines.

### Distributed Data

On the data side, we would simply be sending subsets of the data to different
threads, processors, or machines which each execute all of the tests (or
execute a subgraph if combined with the concurrent tests). 

This would be problematic, though, for stateful tests like the enumeration test.

#### How would this be done?

I think there are a few interesting options here. One thing we could do
is use Akka. Another option would be to make the library easier to use
in a distributed processing system like Spark or Hadoop. 

In the context of the projects, though, we would have to make sure there
is enough meat to this for it to be accepted. It may be that you don't
need to do much other than drop the library in and write two or three
lines of code, which may or may not be enough. 

I think you would need to talk to Dr. Jointer and see where he draws
the line between *using* distributed systems and *developing* distributed
algorithms, etc. 

## CSC-530