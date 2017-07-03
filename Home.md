<?php

// First connect to database 
$servername = "localhost";
$username = "<databaseuser>";
$password = "<password>;
$db = "<database name";
$conn = new mysqli($servername, $username, $password, $db);

// Check connection
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
} 

// Get variables. Add more if needed

$fb = $_GET['fbid'];
$sc1 = $_GET['score'];
 
// Is user onboarded? If yes just update. If not create new row
 
$sql= "SELECT fbid from bq WHERE fbid = $fb";
 if ($result=mysqli_query($conn,$sql))
  {
 
  $rowcount=mysqli_num_rows($result);

  if ($rowcount > 0) {
    echo $rowcount;
  
} else {
      $sql2 = "INSERT INTO bq (fbid, v1) values ('.$fb.', '.$sc1.')";
$resultat = $conn->query($sql2);
    echo $sql2;
}
     
  }

mysqli_close($con);

?>





