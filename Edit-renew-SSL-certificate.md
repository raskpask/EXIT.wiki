This is a guide on how to update the SSL certificate so it is possible to use a https connection.
1. Obtain the new certificate with a mail from KTH IT support. You will get two .crt files and the names will be something like "DigiCertCA.crt" and "exit_ict_kth_se.crt".
1. Rename the crt files to "DigiCertCA.crt" and "exit_ict_kth_se.crt". If they already have the right names you can skip this step.
1. Locate the cert folder on the raspberry using "cd /home/pi/EXIT/cert".
1. Replace the old crt files with the new ones ("DigiCertCA.crt" and "exit_ict_kth_se.crt").
1. DONE!