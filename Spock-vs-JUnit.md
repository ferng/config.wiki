Shortly after finishing the design and development of an SDK for a client a few years ago, I decided there had to be a better way of handling high transaction volumes without resorting to the multi-threading model Java6 offers (yes it was a while back!). Although functional, few people could say it's either straightforward or foolproof, have a read of the excellent <a href="https://www.amazon.co.uk/Java-Concurrency-Practice-Brian-Goetz/dp/0321349601/ref=sr_1_1?ie=UTF8&amp;qid=1516199932&amp;sr=8-1&amp;keywords=java+concurrency+in+practice" target="_blank" rel="noopener">Java Concurrency in Practice</a> so you can see what I'm talking about, the book does a superb job guiding you towards the safest approach, but multi-threaded concurrency is still fairly tricky to get right.

The features Java8 introduced would have mitigated some of the complexities I had to introduce into the implementation of the design, but quite a few would have remained. Besides, the client wanted this written in Java6 in order to avoid alienating their clients by forcing them to upgrade their development stack. The task lasted barely two months but I had concurrency burn-out.

Around that time I came across an article by Martin Fowler on the <a href="https://martinfowler.com/articles/lmax.html">LMAX architecture</a>, I remember thinking that seemed like a much cleaner solution to the problem I had just spent a couple of months working on; so I set about building it in Java6 as I would have done for my client.

Anyway, a few weeks ago I ordered my copy of <a href="https://www.amazon.co.uk/Effective-Java-Third-Joshua-Bloch/dp/0134685997">Joshua Bloch's Effective Java</a>, having read and re-read the previous version a number of times over the last few years I was looking forward to discovering a few (new to me) Java8 gems and learning more about Java9. Updating my old LMAX seemed like a good partner project to the book.
<h4>SCOPE CREEP</h4>
Let's pull down the code... oops!! it has been a while since I last looked at it! Let's read the tests to see what it does where... OK seems straightforward enough, but I think I over-engineered it, it could be simplified quite a bit. So... I could just upgrade it to Java9 as I would do if a client asked me to, but as it's my project I might as well refactor it and get rid of as much excess weight as possible.

As I was already looking at the tests I figured I might as well start there, coverage was pretty good. I know! as I'm upgrading the app to Java8 before moving onto Java9 anyway why don't I upgrade to JUnit5 which is all new and shiny.
<h4>TEST FRAMEWORK GLUTTONY</h4>
JUnit4 is a venerable workhorse. God only knows how many hundreds if not thousands of hours of endless re-builds/re-deployments/re-tests it has saved me over the years, never mind the amount of time I would have eaten up from the poor testers I pass my code onto; I really couldn't quantify it but it has taught me that I certainly couldn't do with out a solid unit testing framework.

However, over the last few years I have been using Spock on a fairly regular basis and I must admit I do like its brevity, not only that, when it comes to peer reviews it really shines at allowing you to explain and prove that your tests really are based against the requirements on a CR ticket. Spock has a tidy little DSL -this is pretty much just groovy- it makes writing and reading tests a breeze.
<h4>BREVITY</h4>
Although I like the type safety Java gives me, and the endless red squgglies and bright red names Intellij throws up when working on a typical application, that's not something I ever relish dealing with when writing a unit test, specially as it's just going to test a single logical unit in a method or class and thats' at most a handful of lines in length. Luckily with Spock I don't have to deal with all that. As an example lets compare these two unit tests which exercise the same 'if' in a method:
<pre>package com.thecrunchycorner.lmax.msgstore;

import static org.hamcrest.core.Is.is;
import static org.junit.Assert.assertThat;

import com.thecrunchycorner.lmax.services.SystemProperties;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;

public class BufferPutWrappingTest {
    private RingBufferStore&lt;Integer&gt; buffer;
    private int bufferSize = SystemProperties.getThresholdBufferSize());

    @Before
    public void setup() {
      buffer = new RingBufferStore(bufferSize);
    }

    @Test
    public void Test() {
        Integer testInt1 = 23;

        for (int i = 0; i &lt; bufferSize; i++) {
            buffer.set(i, new Integer(i));
        }

        buffer.set(bufferSize + 1, testInt1);

        assertThat(buffer.get(bufferSize), is(testInt1));
        assertThat(buffer.get(0), is(testInt1));
    }
}</pre>
and now the same thing in Spock:
<pre>import com.thecrunchycorner.lmax.services.SystemProperties
import spock.lang.Specification

class RingBufferPutWrappingSpec extends Specification {

    def 'test'() {
        given:
        def thresholdsize = SystemProperties.getThresholdBufferSize()
        def buffer = new RingBuffer&lt;&gt;(thresholdsize)
        def testInt1 = -1

        when:
        for (int i = 0; i &lt; thresholdsize; i++) {
            buffer.set(i, i)
        }
        buffer.set(thresholdsize, testInt1)

        then:
        buffer.get(thresholdsize) == testInt1
        buffer.get(0) == testInt1
    }
}</pre>
So why is the second one shorter, well, we are missing:
<ul>
 	<li>some imports, namely the assertions and annotations</li>
 	<li>the annotations themselves</li>
 	<li>lots of extra methods</li>
</ul>
And look at the assertions:
<pre>assertThat(testUnitResult is(expectedResult))</pre>
is pretty straightforward to read, but even here Spock is more concise:
<pre>testUnitResult == expectedResult</pre>
Incidentally, the Spock test could have been made smaller by using a groovy loop construct but I'm not comparing languages just test scaffolding.
<h4>BDD - SPOCK vs CUCUMBER</h4>
But that's not the only difference, if you've ever used BDD to guide your tests you will recognise the familiar given-when-then structure. That's where the
<pre>extends Specification</pre>
comes from. BDD comes for free with Spock, you don't have to wrap all your unit tests with Cucumber, adding yet more scaffolding to the tests which simply ends up obscuring what your test does.
<h4>PARAMETERIZED TESTS</h4>
Something else that Spock makes easier is writing parameterized tests:

Let's start by seeing how we can achieve this in Junit, we start with a couple more annotations and an array:
<pre>import static org.junit.Assert.assertEquals;

import java.util.Arrays;
import java.util.Collection;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;
import org.junit.runners.Parameterized.Parameters;

@RunWith(Parameterized.class)
public class FibonacciTest {
    @Parameters
    public static Collection&lt;Object[]&gt; data() {
        return Arrays.asList(new Object[][] {
            { 0, 0 },
            { 1, 1 },
            { 2, 1 },
            { 3, 2 },
            { 4, 3 }
        });
    }

    private int fInput;
    private int fExpected;

    public FibonacciTest(int input, int expected) {
        fInput= input;
        fExpected= expected;
    }

    @Test
    public void test() {
        assertEquals(fExpected, Fibonacci.compute(fInput));
    }
}</pre>
and now with spock:
<pre>package com.thecrunchycorner.junit5

import spock.lang.Specification

class FibonacciSpec extends Specification {
    def 'test'() {

        when:
        def actualResult = Fibonacci.compute(input)

        then:
        expectedResult == actualResult

        where:
        input | expectedResult
        0 | 0
        1 | 1
        2 | 1
        3 | 2
        4 | 3
    }
}</pre>
As before, the test is shorter, easier to read as we don't have as much scaffolding hiding what we are doing and we didn't have to import anything else.
<h4>MOCKING - SPOCK vs MOCKITO</h4>
The only other bit of test support I rely on is mocking. Gone are the days of spinning up test (or real) endpoints, databases, or anything else, a test no longer needs to take over a minute to run, bish-bash-bosh less than one second all done.

Let's see how the two frameworks differ:
<pre>package com.thecrunchycorner.junit5;

import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

import org.junit.Assert;
import org.junit.jupiter.api.Test;

public class JournalServiceTest {
    private JournalService journaller = mock(JournalService.class);
    private AgreementService agreementService = mock(AgreementService.class);
    private AgreementChangeJournaller changeJournaller = new AgreementChangeJournaller(journaller, agreementService);

    Agreement current = new Agreement(432, AgreementStatus.PENDING);
    Agreement previous = new Agreement(44, AgreementStatus.CLOSE);

    @Test
    public void testJournallerUnkownAgreement() {
        when(agreementService.getPrevAgreement((eq(432)))).thenReturn(previous);
        when(journaller.write(current)).thenReturn(true);

        boolean updated = changeJournaller.journalChange(current);

        Assert.assertEquals(true, updated);
    }
}</pre>
and now Spock:
<pre>package com.thecrunchycorner.junit5

import spock.lang.Specification

class JournalServiceSpec extends Specification {
    def 'test'() {

        given:
        def current = new Agreement(432, AgreementStatus.PENDING)
        def previous = new Agreement(44, AgreementStatus.CLOSE)

        def journaller = Mock(JournalService.class)
        def agreementService = Mock(AgreementService.class)
        def changeJournaller = new AgreementChangeJournaller(journaller, agreementService)

        agreementService.getPrevAgreement(432) &gt;&gt; previous
        journaller.write(current) &gt;&gt; true

        when:
        def updated = changeJournaller.journalChange(current)

        then:
        updated == true
    }
}</pre>
well, that's not so bad, it's about the same size really. Sure the syntax is slightly different and I do prefer Junit's "when" method to Spock's "&gt;&gt;", but the Spock's matchers are way simpler.

And did you notice? We didn't have to rely on yet another library, Spock provides mocking support out of the box. To be fair, that's not really a major issue as Mockito would never make it to the deployable so it wouldn't affect it's size, but it's nice we don't have to anyway.

So that's where the name comes from: "SPecification and moCK", obviously that was contrived as Peter Niederwieser must be a star trek fan.
<h4>JUNIT5</h4>
JUnit5 has been re-engineered from the ground up to use Java8 features and it supports them when writing tests -tests can be lambdas!!.

Anyway, back to I was originally talking about at the top of this article; oh yeah!. So as part of upgrading my project to Java8, I figured I would refactor the tests too as there was a mixture of Spock and Junit tests (I had originally used this project to evaluate Spock).

So has Junit5 been streamlined? does it make tests more succinct? Unfortunately not, for brand new tests you only need a single library, just like before:
<pre>package com.thecrunchycorner.junit5;

import static org.junit.jupiter.api.Assertions.assertAll;
import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;

class AssertionsDemo2 {

    Person person = new Person("John", "Doe");

    @Test
    void groupedAssertions() {
        assertAll("person",
            () -&gt; assertEquals("John", person.getFirstName()),
            () -&gt; assertEquals("Doe", person.getLastName())
        );
    }
}</pre>
But looking at JUnit's website you'll see there are another dozen or so libraries:
<ul>
 	<li>junit-vintage-engine must be imported to run junit 4 tests (I'm, rewriting mine anyway so that doesn't apply to me)</li>
 	<li>junit-platform-launcher for IDE support, luckily intellij already does JUnit5 without this</li>
 	<li>junit-jupiter-params to run parameterized tests, what!?! this isn't part of the core?</li>
</ul>
As an aside, I don't see much value in the above "assertAll()", I know it means that all assertions will get processed even if the first one fails, but so what, the test failed so I'm gonna have to fix it, and that means changing the code. The fact that the other assertions passed is no longer of any value as I might have broken another one when I fixed the one that failed.
<h4>FINALLY</h4>
So from what I can see, from a user's perspective JUnit5 is pretty much standard JUnit4 with lambdas, sure it's been re-architectured but that's a secondary concern to usage. The fact that it is so similar to JUnit4 is fine, you wouldn't expect it to change drastically, although as it's a major release (read breaking release without junit-vintage-engine) some aspects could have been streamlined.

As it stands, my requirements are nicely met by Spock, so I'm going to re-write the Junit tests in my project and do with only one test framework.

I urge you to try Spock in your next project, or even in your next test.  It lives quite happily side-by-side with your existing Junit tests so you don't have to touch your existing test suite.

Going forward I will obviously use whatever my client at the time wants, but for my own projects or where I am given the choice I will use Spock unless I come across a scenario which it doesn't support. By the way it can do spring integration tests, but like Junit it needs another library to do so, luckily as I don't use any heavy stuff in my own projects that's not something that concerns me.