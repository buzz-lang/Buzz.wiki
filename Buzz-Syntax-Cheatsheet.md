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
  <tr>
    <th>Tables</th>
    <td><pre><code>
# creating an empty table
t = {}

# creating a table with some initial value
t = { x=3 }

# using the contents of a table: two equivalent ways
log("t.x = ", t.x)       # dot syntax
log("t['x'] = ", t["x"]) # string syntax

# printing the contents of a table: a custom function
function table_print(t) {
  foreach(t, function(key, value) {
      log(key, " -> ", value)
    })
}

# tables are always passed by reference!
t1 = { x=3 }
t2 = t1      # now t2 points to the contents of t1 -> no deep copy
t2.x = 5
log(t1.x)    # prints 5, not 3!

# copying tables the right way
function table_copy(t) {
  var t2 = {}
  foreach(t, function(key, value) {
      t2[key] = value
    })
  return t2
}

t1 = { x=3 }
t2 = table.copy(t1)
t2.x = 5
log(t1.x)    # prints 3
log(t2.x)    # prints 5

# prints the number of elements in a
log(size(a))
</code></pre></td>
  </tr>
  <tr>
    <th>Functions</th>
    <td><pre><code>
# defining a function
function my_fun(p) {
   log("Called my_fun(", p, ")")
}

# returning a value
function my_add(a, b) {
   return a + b
}

# creating a lambda
f = function(a, b) {
   return a + b
}
</code></pre></td>
  </tr>
  <tr>
    <th></th>
    <td><pre><code>
# all the math functions are part of the 'math' table

# setting a 2D vector from length and angle
function vec2_new_polar(length, angle) {
   local vec2 = {
      x = length * math.cos(angle)
      y = length * math.sin(angle)
   }
   return vec2
}
v = vec2_new_polar(2, math.pi/3)

-- Summing two 2D vectors (v1 = v1 + v2)
function vec2_sum(v1, v2) {
   v1.x = v1.x + v2.x
   v1.y = v1.y + v2.y
}
v1 = { x=1, y=2 }
v2 = { x=3, y=1 }
vec2_sum(v1, v2)

-- Getting the angle of a 2D vector
function vec2_angle(v) {
   return math.atan2(v.y, v.x)
}</code></pre></td>
  </tr>
  <tr>
    <th>Swarm management</th>
    <td><pre><code>
# creation of a swarm with identifier 1
s = swarm.create(1)

# Join the swarm if the robot identifier (id) is even
# - 'id' is an internal symbol that refers to the
#   numeric id of the robot executing the script
# - % is the modulo operator
s.select(id % 2 == 0)

# Join the swarm unconditionally
s.join()

# Leave the swarm if the robot id is greater than 5
s.unselect(id > 5)

# Leave the swarm unconditionally
s.leave()

# Check whether a robot belongs to s
if(s.in()) { ... }

# Assigning a task to a swarm
s.exec(function() { ... })

# a, b are swarms defined earlier in the script
# Create new swarm with robots belonging to both a and b
# The first argument is a unique swarm identifier
i = swarm.intersection(100, a, b)

# Create new swarm with robots belonging to a or b
u = swarm.union(101, a, b)

# Create new swarm with robots belonging to a and not to b
d = swarm.difference(102, a, b)

# Create a new swarm n as the negation of swarm s
n = s.others(103)</code></pre></td>
  </tr>

  <tr>
    <th></th>
    <td><pre><code>
</code></pre></td>
  </tr>

  <tr>
    <th></th>
    <td><pre><code>
</code></pre></td>
  </tr>

  <tr>
    <th></th>
    <td><pre><code>
</code></pre></td>
  </tr>

 </tbody>
</table>