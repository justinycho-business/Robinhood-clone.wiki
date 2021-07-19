https://dbdiagram.io/d/60d04aab0c1ff875fcd5b846

// Creating tables
Table users {
  id int [pk, increment] // auto-increment
  first_name varchar
  last_name varchar
  email varchar
  hashedPassword varchar
  portfolio_value numeric
  buying_power numeric
  session_token varchar [increment]
  createdAt timestamp
  updatedAt timestamp
  
}

Table companies {
  id int [pk, increment] // auto-increment
  ticker varchar
  createdAt timestamp
  updatedAt timestamp
 }

Table watchlists {
  id int [pk, increment] // auto-increment
  user_id int
  ticker varchar
  createdAt timestamp
  updatedAt timestamp
  
}

Table transactions {
  id int [pk, increment] 
  }

// Creating references
// You can also define relaionship separately
// > many-to-one; < one-to-many; - one-to-one
// Ref: users.id < notebook.userId 
// Ref: users.id < notes.userId
// Ref: notebook.id < notes.notebookId