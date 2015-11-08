<?php
	$xMySQLLogin = "sav2015";
	$xMySQLPWD = "BlueJays2015";
	$xDBName ="event";
	
	$mbox = imap_open("{imap.ipower.com:143}INBOX", "rbc@nav-solutions.com", "Toronto1"); // this is the nav-solutions email
	
	// pick up all emails
	$m_search=imap_search ($mbox, 'ALL ');
	 
	//loop through and do what's necessary
	foreach ($m_search as $onem) 
	{
		// get first mails header
		$header1 = imap_header($mbox, $onem); 
		$user_phone = $header1->senderaddress;

		if ($user_phone != "Mail Delivery System")
		{
			$header1 = imap_header($mbox, $onem); 
			$user_phone = $header1->senderaddress;
		
			//get imap header info 
			$headers = imap_headerinfo($mbox, $onem);
			$head = imap_fetchheader($mbox, $headers->Msgno);
			$body = imap_body($mbox, $headers->Msgno, FT_INTERNAL );
			//echo"$body <br>"; 
			imap_delete($mbox, $onem);  

			// this is the actual start and end of the message
			$start = '<!-- Content starts here -->';
			$end   = '<!-- Content ends here -->';
			
			// this clears all the crap around the message
			$html = strstr( substr( $body, strpos( $body, $start) + strlen( $start)), $end, true);
		 
			//this clears the HTML between the $start and $end
			$clean1 =  strip_tags($html,'<z>');
			
			//clean up the white space
			$clean1 = trim ($clean1); 
			/*
			echo "
			Phone: $user_phone <br>
			Message: $clean1 <br>
			********************************************************************************************* <br><p>
			";
			*/
			$mysqli = new mysqli("nav-solu.ipowermysql.com", "$xMySQLLogin", "$xMySQLPWD", "$xDBName");

			//check connection
			if (mysqli_connect_errno()) {
				//printf("Connect failed: %s\n", mysqli_connect_error());
				exit();
			} 
			
			if($clean1 == "#deal234")
			{
				$mysqli2 = new mysqli("nav-solu.ipowermysql.com", "$xMySQLLogin", "$xMySQLPWD", "$xDBName");
				$sql2 = "UPDATE  `deals` SET  `accept` =  '1' WHERE  `ID_user` = '$user_phone' LIMIT 1 ;";
				$result2 = $mysqli2->query($sql2);
				$mysqli2->close();//close connection

				$mysqli2 = new mysqli("nav-solu.ipowermysql.com", "$xMySQLLogin", "$xMySQLPWD", "$xDBName");
				$sql2 = "SELECT `desc` FROM  `deals`  WHERE `ID_user` = '$user_phone'";
				$result2 = $mysqli2->query($sql2);
				$row = $result2->fetch_assoc();
				$mysqli2->close();//close connection
				
				$message = $row["desc"];
				$subject = "RBC Companion";
				// To send HTML mail, the Content-type header must be set
				$headers  = 'MIME-Version: 1.0' . "\r\n";
				$headers .= 'Content-type: text/html; charset=iso-8859-1' . "\r\n";

				// Additional headers
				$recipient = $phone; //recipient 

				$headers .= 'To: '.$user_phone.''. "\r\n";
				$headers .= 'From: RBC <rbc@nav-solutions.com>' . "\r\n";

				// Mail it
				mail($to, $subject, $message, $headers);	
			}
			else
			{	
				$query = "INSERT INTO `incoming_sms` (`phone`,`body`) VALUES ('$user_phone','$clean1')";
				$mysqli->query($query);
				//close connection
				$mysqli->close();
			}
		}
		else
		{				
			imap_delete($mbox, $onem);  
		}
		imap_expunge($mbox);
	}
	
	/* ******************************this is where the reply starts****************************************** */

	$mysqli = new mysqli("nav-solu.ipowermysql.com", "$xMySQLLogin", "$xMySQLPWD", "$xDBName");
	//check connection
	if (mysqli_connect_errno()) 
	{
		//printf("Connect failed: %s\n", mysqli_connect_error());
		exit(); 
	} 
	$sql = "SELECT `ID_incoming_sms`, `phone`, `body` FROM  `incoming_sms`";
	$result = $mysqli->query($sql);
	$rowcount=mysqli_num_rows($result);
	$mysqli->close();//close connection
	//echo"The row count is $rowcount ! <br>";
	if ($rowcount > 0)// Return the number of rows in result set
	{
		while($row = $result->fetch_assoc()) 
		{
			$phone = $row["phone"];
			$body1 = $row["body"];
			$body = str_replace("?"," ?",$body1);
			$body = strtolower($body);
			
			//echo"-$body-<br>";
			$ID_incoming_sms = $row["ID_incoming_sms"];// this pics up the id so it can be deleted 

			$mysqli_del = new mysqli("nav-solu.ipowermysql.com", "$xMySQLLogin", "$xMySQLPWD", "$xDBName");
			$sql_del = "DELETE FROM `incoming_sms` WHERE `ID_incoming_sms` = '$ID_incoming_sms' LIMIT 1";
			$result_del = $mysqli_del->query($sql_del);
			$mysqli_del->close();	 //close connection
			//echo"$sql_del <br>";
			$arrayname = array(0=>0,1=>0,2=>0,3=>0,4=>0,5=>0,6=>0,7=>0,8=>0,9=>0,10=>0,11=>0,12=>0);
						
			$token = strtok($body, " ");
			while ($token !== false)
			{
				$mysqli2 = new mysqli("nav-solu.ipowermysql.com", "$xMySQLLogin", "$xMySQLPWD", "$xDBName");
				$sql2 = "SELECT `ID_phrase`, `weight` FROM `key_words` WHERE  `word` = '$token'";
				$result2 = $mysqli2->query($sql2);
				$rowcount2=mysqli_num_rows($result2);
				$mysqli2->close();	//close connection

				if ($rowcount2 > 0)// Return the number of rows in result set
				{
					while($row2 = $result2->fetch_assoc()) 
					{
						$weight= $row2["weight"];
						$ID_phrase1= $row2["ID_phrase"];
						$arrayname[$ID_phrase1]++;
						$arrayname[$ID_phrase1] = $arrayname[$ID_phrase1] + $weight;
						//print_r($arrayname);			
						//echo"<br>";						
					}
				}
				else
				{
					//echo"  -  This word $token has no matches<br>";
				}
				$token = strtok(" ");
			}
			$count = sizeof($arrayname);
			$max = 0;
			$tmp = 0;
			$arraypos = 0;
			for ($x=0; $x < $count; $x++) 
			{
				$tmp = $arrayname[$x];
				//echo"$tmp<br>";
				if ($tmp > $max)
				{
					$arraypos = $x;
					$max = $tmp;
				}
			}
			if ($max == 0)
			{
				$message = "give me one momment and I will get back to you";
			}
			else
			{
				$mysqli_msg = new mysqli("nav-solu.ipowermysql.com", "$xMySQLLogin", "$xMySQLPWD", "$xDBName");		
							
				$sql_msg = "SELECT * FROM  `phrase` WHERE  `ID_phrase` = '$arraypos'";
				$result_msg = $mysqli_msg->query($sql_msg);
				$row_msg= $result_msg->fetch_assoc();
				$Final_Phrase = $row_msg["phrase"];
				$mysqli_msg->close();//close connection
				//echo"$sql_msg<br>";
				//echo"this is the final phrase $Final_Phrase <br>"; 
							
				// message
				$message = $Final_Phrase;
			}
			$mysqli4 = new mysqli("nav-solu.ipowermysql.com", "$xMySQLLogin", "$xMySQLPWD", "$xDBName");		
			
			$sql4 = "SELECT * FROM  `users` WHERE `phonenumber` = '$phone'";
			$result4 = $mysqli4->query($sql4);
			$rowcount4=mysqli_num_rows($result4);
			$mysqli4->close();//close connection
			
			//echo"$sql4<br> $arraypos - 1 && $rowcount4 - 0";
			
			if($arraypos == "1" && $rowcount4 == "0")
			{
				$message = "Pls authenticate your number with RBC. Visit www.rbc.com, click 'registar my mobile device' to use this function";
			}
			$subject = "RBC Companion";

			// To send HTML mail, the Content-type header must be set
			$headers  = 'MIME-Version: 1.0' . "\r\n";
			$headers .= 'Content-type: text/html; charset=iso-8859-1' . "\r\n";

			// Additional headers
			$recipient = $phone; //recipient 

			$headers .= 'To: '.$phone.''. "\r\n";
			$headers .= 'From: RBC <rbc@nav-solutions.com>' . "\r\n";

			// Mail it
			mail($to, $subject, $message, $headers);	
										
			$mysqliUID = new mysqli("nav-solu.ipowermysql.com", "$xMySQLLogin", "$xMySQLPWD", "$xDBName");
			$sqlUID = "SELECT `ID_user` FROM  `users` WHERE `phonenumber` = '$phone'";
			$resultUID = $mysqliUID->query($sqlUID);
			$rowUID = $resultUID->fetch_assoc();
			$uidUID = $rowUID["ID_user"];		
			$mysqliUID->close();//close connection
			//echo"$uidUID - $sqlUID <br>";

			$mysqliARC = new mysqli("nav-solu.ipowermysql.com", "$xMySQLLogin", "$xMySQLPWD", "$xDBName");
			$sqlARC = "INSERT INTO `archive_sms` (`ID_user`, `body`,`response`) VALUES ('$uidUID', '$body1',  '$Final_Phrase')";
			$resultARC = $mysqliARC->query($sqlARC);
			$mysqliARC->close();//close connection
			
	//		echo"$sqlARC <br>";
			unset($arrayname);	
		}
		
	}
		
?>
 
