My project, Dormigo, is an web application where college students can use a matchmaking service in order to find the perfect college roommate. The application requires the use of a database for all the different users. In order to do so, I will need to be able to access a database, alter and retrieve information, and send information back. I started this project on Android which uses Java. The code I used in order to perform a function where I read data of a php page and compared it to the inputted username/password is as follows:

            InputStream input = null;
            OutputStream output = null;
            HttpURLConnection connection = null;
            temp = "";
            try {
                URL url = new URL("https://www.tjhsst.edu/~2016knaik/connect.php");
                connection = (HttpsURLConnection) url.openConnection();
                connection.connect();

                BufferedReader in = new BufferedReader(new InputStreamReader(connection.getInputStream()));
                String inputLine;
                while ((inputLine = in.readLine()) != null) {
                    temp += inputLine;
                }

                in.close();

                // expect HTTP 200 OK, so we don't mistakenly save error report
                // instead of the file
                if (connection.getResponseCode() != HttpURLConnection.HTTP_OK) {
                    temp = "Server returned HTTP " + connection.getResponseCode()
                            + " " + connection.getResponseMessage();
                    return false;
                }
                try {
                    // Simulate network access.
                    Thread.sleep(2000);
                } catch (InterruptedException e) {
                    return false;
                }

                //Instead of going through dummy credentials, make sure to check with the mEmail or mPassword  with the database 
                try {
                    credentials = new JSONObject(temp);

                    String usernames = credentials.getString("Username");
                    Log.i("usernames: " , usernames);
                    Log.i("email: " , mEmail);
                    if(mEmail.equalsIgnoreCase(usernames))
                    {
                        String password = credentials.getString("Password");
                        Log.i("password: " , password);
                        return password.equals(mPassword);
                    }
                    return false;
                }
                catch(JSONException e){
                    Log.i("e", e.toString());
                    return false;
                }


               /* for (String credential : DUMMY_CREDENTIALS) {
                    String[] pieces = credential.split(":");
                    if (pieces[0].equals(mEmail)) {
                        // Account exists, return true if the password matches.
                        return pieces[1].equals(mPassword);
                    }
                }*/

               // if the account did not match with any username, and no password was input, assume that the user is registering a new account
                // add the new username as well as a new password
            } catch (IOException e) {
                e.printStackTrace();
            }
            return true;
        }

Essentially, this code uses an input and outputstream to read off a page. This php page which it is reading off of has already gone through the database and displayed just the data in arrays so it is easy to read. The code then compares the different usernames and passwords in order to see which matches and which does not. 

However, when transitioning into the web platform on Sublime and into HTML pages, it is hard to use this Java code. JavaScript can be used in the html script areas but not Java. So, the solution to this problem would be to create a PHP POST and GET system to receive data off the base to compare it to the username and password on the application. The code model would look something like this. 

      <?php
       if( $_GET["username"] || $_GET["password"] ) {
      echo $_GET['username']. "<br />";
      echo $_POST['password']."<br/>";      
      exit();
      }
      ?>
     <html>
      <body>
   
      <form action = "<?php $_PHP_SELF ?>" method = "GET">
         Username: <input type = "text" name = "name" />
         Password: <input type = "text" name = "password" />
         <input type = "submit" />
      </form>
      
      </body>
    </html>

Differentiating between your different languages is very important when moving across mobile and web applications. I am sure that JavaScript would also have an ability to work within my HTML page but I decided to go with the PHP POST and GET requests. 

Thanks for reading!