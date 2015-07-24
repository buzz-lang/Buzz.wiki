# Buzz Syntax Cheatsheet

<table>
 <thead>
  <tr>
   <th>Category</th>
   <th>Examples</th>
  </tr>
 </thead>
 <tbody>
  <tr>
    <th>Comments</th>
    <td><pre><code># This is a comment</code></pre></td>
  </tr>
  <tr>
    <th>Variables</th>
    <td><pre><code>
# assignment (by default variables are global)
x = 2.55   # number
x = "ciao" # string

# printing on the ARGoS logger
log("INFO: x = " , x)</code></pre></td>
  </tr>
  <tr>
    <th>Conditionals</th>
    <td><pre><code>
# simple if/then
if (x > 3) {
   log("x is too big")
}

# if/else
if (x > 3)
   log("x is too big")
else if (x < 3)
   log("x is too small")
else
   log("maybe I just don't like x")

# checking for equality
if x == 3
   log("x is equal to 3")

# checking for inequality
if (x != 4)
   log("x is different from 4")

# combining conditions with OR
if (x > 3) or (x < 3)
   log("x is not 3")

# combining conditions with AND
if ((x > 3) and (y > 3))
   log("x and y are too big")

# negating a condition
if (not (x > 3))
   log("x is <= 3")</code></pre></td>
  </tr>
  <tr>
    <th>Loops</th>
    <td><pre><code>
# 'while' loop to print 1 2 3 4 5
x = 0
while (x < 5) {
   x = x + 1
   log(x)
}</code></pre></td>
  </tr>
 </tbody>
</table>