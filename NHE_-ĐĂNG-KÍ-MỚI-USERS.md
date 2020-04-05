url : https://nhaphangexpress.com/api/register

type : POST

header : { Authorization:Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODM4M1wvYXBpXC9sb2dpbiIsImlhdCI6MTU2MzUwNzA5MiwiZXhwIjoxNTYzNTEwNjkyLCJuYmYiOjE1NjM1MDcwOTIsImp0aSI6Ik5XaHNpMG5lcGZ2SkJJVWciLCJzdWIiOjU0LCJwcnYiOiI4N2UwYWYxZWY5ZmQxNTgxMmZkZWM5NzE1M2ExNGUwYjA0NzU0NmFhIn0.Oc9y9fdNR_B91v2p-_33qCK5uJouNMUxNNMX-nm5h6M }

params : {
    
   'name' => 'required|max:255',
   'phone' => 'required|max:12',
   'username' => 'required|min:6|max:30|unique:users,username|regex:/(^([a-zA-Z]+)(\d+)?$)/u',
   'email' => 'required|email|max:255|unique:users,email,username',
   'password' => 'required|min:6',       
}

