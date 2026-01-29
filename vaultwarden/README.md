# enable the Admin page
1)instalar argon2 con apt install argon2 -y
2)generar clave con argon2 -> echo -n "MySecretPassword" | argon2 "$(openssl rand -base64 32)" -e -id -k 65540 -t 3 -p 4
yo puse jorge
¡IMPORTANTE! en el hash del argon, que se pone en el compose, donde hay un $, sustituir por $$
3) En /admin la pestaña de administracion con la contraseña generada con argon
