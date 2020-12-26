## Pre-Work
![resiliency diagram](https://raw.githubusercontent.com/IvanPilyak/EasyFinance/main/docs/diagrams/resiliency-diagram.png)
<table role="table">
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Interaction</strong></th>
<th><strong>Interaction description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>User - EasyFinance UI</td>
<td>All of the users interactions with the website.</td>
</tr>
<tr>
<td>2</td>
<td>Components - Services</td>
<td>Components use services to connect with the EastFinance API.</td>
</tr>
<tr>
<td>3</td>
<td>User service - User Controller</td>
<td>User service connects with the User Controller to register, login or reset password</td>
</tr>
<tr>
<td>4</td>
<td>Core services - Core Controllers</td>
<td>Core services connects with the Core Controllers to execute all project logic</td>
</tr>
<tr>
<td>5</td>
<td>Core Controllers - Database</td>
<td>Core Controllers connects to the database to create, get, delete or update data.</td>
</tr>
<td>6</td>
<td>User Controller - Database</td>
<td>User Controller connects to the database to create a user, perform authentication or reset password.</td>
</tr>
</tbody>
</table>

[Security Model &rarr;](https://github.com/IvanPilyak/EasyFinance/wiki/Security-Model)