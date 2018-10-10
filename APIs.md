<table>
  <tr>
    <th> API </th>
    <th> Description </th>
    <th> Sample call/response (Shown here using HTTPie) </th>
  </tr>
  <tr>
    <td> GET /positions </td>
    <td> Returns a json array of all the positions in db </td>
    <td><pre><code>
# if positions is an empty table
http :3000/api/v1/positions
HTTP/1.1 200 OK
[]
    </code></pre></td>
  </tr>
  <tr> 
    <td> GET /positions/i </td>
    <td> Returns a json with the position with id i. Returns a 404 if not found </td>
    <td><pre><code>
http :3000/api/v1/positions/2
HTTP/1.1 200 OK
</br>
{  
  "id":2,
  "created_at":"2018-10-10T01:14:36.425Z",
  "updated_at":"2018-10-10T01:14:36.425Z",
  "course_code":"CSC148H1F",
  "course_name":"Introduction to Computer Science",
  "current_enrolment":500,
  "duties":"Lead labs",
  "qualifications":"Well versed in Python",
  "hours":54,
  "cap_enrolment":500,
  "num_waitlisted":100,
  "openings":40,
  "session":{  
      "id":1,
      "year":2018,
      "semester":"fall",
      "round":1
  },
  "instructors":[  
      {  
        "id":1,
        "last_name":"Brown",
        "first_name":"Paul"
      }
  ]
}
    </code></pre></td>
  </tr>
  <tr> 
    <td> POST /positions </td>
    <td> Creates a new position record </td>
    <td><pre><code>
# You need a session to create a new position, will show this 
# example using rails console
p = {
  openings: 15,
  session: Session.last,
  course_code: 'CSC100H1F'
  }

x = Net::HTTP.post_form(URI.parse('http://localhost:3000/api/v1/positions'), p)
    </code></pre></td>
  </tr>
  <tr> 
    <td> PATCH/PUT /positions/i </td>
    <td> Updates the position with id i with specified attributes. Returns a 404 if not found. </td>
    <td><pre><code>
http PUT :3000/api/v1/positions/2 duties="Familiar with Python"
HTTP/1.1 200 OK
    </code></pre></td>
  </tr>
  <tr> 
    <td> DELETE /positions/i </td>
    <td> Hard deletes the position with id i. Returns a 404 if not found. </td>
    <td><pre><code>
http DELETE :3000/api/v1/positions/1
HTTP/1.1 204 No Content
    </code></pre></td>
  </tr>
</table>
