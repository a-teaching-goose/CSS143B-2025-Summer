<img width="50%" alt="image" src="https://user-images.githubusercontent.com/252020/192649765-37511b3b-8d30-436e-9bd8-931798cbee3c.png">

## (30pt) Compound Interest

This is the formal version of the "1-million dollar" question we did in the first lecture.

### Setup

`
“The eighth wonder of the world. He who understands it, earns it; he who doesn't, pays for it. - Albert Einstein
`

And here's the definition from [Wikipedia](https://en.wikipedia.org/wiki/Compound_interest):

`
Compound interest is the addition of interest to the principal sum of a loan or deposit, or in other words, interest on interest. It is the result of reinvesting interest, rather than paying it out, so that interest in the next period is then earned on the principal sum plus previously accumulated interest.
`

Compound interest is a general kind of effect that applies to more aspects than finance. We ain't just talking about money here.

In simple term, compound interest is about **a repeated small step produces acceleratingly large result over time**. But be aware that this can manifest as angel or evil, meaning it can be really good or really bad for you. There are numerous ways to benefit or suffer from the effect of compound interest, and a larger issue is that many people learn this too late :(

So, let's learn this to stay on the positive side of it, and now.

### The Task

In this task,
- Implement the *calculate* function in the *MillionDollarMaker* class. This is worth the 30 pt for this task.
- For the sake of saneness, the function expects interest rate to be between -100% and 100%.
- Add at least 1 new test case in the *waysToReachOneMillion* test to show how you would managed to get to a million dollar. Only add test cases in the [following location](https://github.com/a-teaching-goose/2025-Spring-143A-hw-1/blob/main/src/test/java/Problem4Test.java#L200). Note that this test passes if your result is above 1 million.

<img width="60%" alt="image" src="https://user-images.githubusercontent.com/252020/192651032-a0e5ff4a-a8a8-4a44-9eeb-ad80c4a54e20.png">

Two side notes:

- The core algorithm was given during [this lecture session](https://youtu.be/YGjX3Nu3iaw?si=tmz7TfVk9kJeowhd&t=2926)
- The calculator we are writing is based on [this calculator](https://www.investor.gov/financial-tools-calculators/calculators/compound-interest-calculator). Use it to help understand how compound interest works. Lots of our test cases are generated using this calculator. 
- Computation is done in floating point number, so *round-off error* is an issue to keep in mind. See [this](https://en.wikipedia.org/wiki/Round-off_error) if you are not sure what's round-off error. 


### Extra Credit (5pt)

Write a paragraph in [a block of comment here](https://github.com/a-teaching-goose/2025-Spring-143A-hw-1/blob/main/src/test/java/Problem4Test.java#L218) in Problem4Test.java describing how you would apply the effect of compound interest for your benefits. This is not limited to money. For example, building a new habits, learning a new skills, paying off debt, etc. 
