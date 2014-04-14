### KAST

KAST is the new KORE. We are doing away with "KORE" and "KIL" (and probably others) in favor of using KAST (or K) with a qualifier. The following table shows an *incomplete* set of possible combinations:

("outer" | "inner" | "program") ("KAST" | "K" | \epsilon) ("parser", "file", "data structures", "grammar")

### Whiteboard concepts

Going over the list of things that need to be named ([center green on the whiteboard](https://www.icloud.com/photostream/#A25qXGF1hfVvu;C22373F3-4E4F-4D5C-A34B-151FCA14DACE)), we now have these names (in **bold**):

1. GeneriK | Basic | Outer | AbstraKt => **outer**
<br/>The first stage of the parser is now simply called **outer**.
<br/>*Cosmin: I put "outer KAST" in the combinations above but it seems that it doesn't really make sense. The outer parser is independent of whether the syntax is KAST or concrete, right? Radu: Yes.*

2. KAST (without prime) => **program KAST**
<br/> 2.1. KAST' (prime), which includes "=>", variables, etc., => **inner KAST**. Usually, when saying just KAST, one assumes the more comprehensive version which includes rewrites, variables, cells, etc. If you want to restrict it, you'll have to add a qualifier, e.g., program KAST, rewrite-less KAST. 

3. KORE  | (GeneriK + KAST) => **KAST**
<br/> KIL => **KAST data structures**

4. Concrete (without prime) = user defined => **concrete program** | **program**
<br/> (simply a program)
<br/> Concrete' = Concrete + K => **inner K** | **concrete inner K** (if you want to be very precise)
<br/> (a program with rewrite rules, etc, but without outer)
<br/> *Cosmin: I went out on a limb here and got rid of "concrete" as necessary. As I understand, Concrete' is essentially the inner .K representation. I think in most cases it is clear from the context whether we're referring to concrete or not. When it is not, qualifying with KAST or concrete will solve the problem.*

5. Full K = GeneriK + Concrete' => **K**

In summary, we got rid of "KORE", "KIL", "GeneriK", and their primed versions.

### Current definitions

We are left with: 

| term | definition |
|------|------------|
| **KAST** | the easy to parse representation |
|**outer** | the language-independent part of K parsed first (without the interspersed "=>", variables, etc.) |
|**inner** | the representation for the actual program bubbles, it only makes sense when used as a qualifier, e.g., "inner KAST", "inner K", "inner KAST parser" |
|**concrete** | (optional) emphasizes that something is not KAST |
|**program** | "inner" without "=>", variables, etc. |
|**stuff** | the K-specific stuff that is mixed with the program ("=>", variables, cells, etc.) *Cosmin: I was thinking we should have an umbrella term for this. We're referring to it quite often.* |

<!---
### Distinguishing between *program* and *meta*

*Cosmin: Several issues were raised during the meeting related to making the distinction between something referring to a specific language, and something referring to K itself. E.g., Does "K syntax" refer to
-->

### Correspondence between grammar and parser names

(Radu's figure on the top-right in the linked image above)

| grammar \ parser | outer | program | rules | ground | KAST |
|------------------|-------|---------|-------|--------|------|
| modules          |   X   |         |       |        |      |
| user syntax      |       |  X      |  X    |    X   |      |
| ids              |       |  X      |       |    X   |      |
| variables        |       |         |  X    |        |  X   |
| cells            |       |         |  X    |    X   |  X   |
| rewrites         |       |         |  X    |    X   |  X   |
| labels           |       |         |  X    |    X   |  X   |

### Finalizing the names

Please raise any issues below, or comment in italic, signed with your name, above (e.g., *Cosmin: I'm commenting here*). 