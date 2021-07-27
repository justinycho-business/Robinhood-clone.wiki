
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
name varchar
ticker varchar 
createdAt timestamp 
updatedAt timestamp 
  
}

Table watchlists { 
id int [pk, increment] // auto-increment 
user_id int 
company_id int
ticker varchar 
createdAt timestamp 
updatedAt timestamp

}

Table transactions { 
id int [pk, increment] 
user_id int
company_id int
price float
quantity int
buy_sell boolean

  
}

// Creating references 
// You can also define relaionship separately 
// > many-to-one; < one-to-many; - one-to-one 
// Ref: users.id < notebook.userId 
// Ref: users.id < notes.userId 
// Ref: notebook.id < notes.notebookId

// transactions to company
Ref: transactions.company_id - companies.id
// wathlist to company
Ref: watchlists.company_id - companies.id
// transaction to userId
Ref: transactions.user_id > users.id
// user to watchlist
Ref: watchlists.user_id > users.id