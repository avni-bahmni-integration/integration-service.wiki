### In ssl config folder add a file by name abi_ssl.conf with contents
#For Bahmni-Avni-Integrator
          ProxyPass /abi http://localhost:6030
          ProxyPassReverse /abi http://localhost:6030

### In ssl.conf add an alias like below (you can add it along with other aliases)
Alias /abi-admin-app /var/www/abi-admin-app

Lastly, the abi-admin-app folder should be in /var/www folder