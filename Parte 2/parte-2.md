# BR-P9.2-AST

## Configurar servidores web para servir páginas mediante HTTPS

### Pasos:

1. **Instalar Servidor Web (Apache):**

```jsx
sudo apt install apache2 -y
```

![image.png](image.png)

1. **Generar Certificado Autofirmado:**
Ejecuta el siguiente comando para crear la llave y el certificado por 365 días:

```jsx
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt
```

![image.png](image%201.png)

1. **Configurar Apache para usar SSL:**
    - Habilita el módulo SSL:
    
    ```jsx
    sudo a2enmod ssl
    ```
    
    - Edita el archivo de sitio por defecto:
    
    ```jsx
    sudo nano /etc/apache2/sites-available/default-ssl.conf
    ```
    
    - Apunta las líneas `SSLCertificateFile` y `SSLCertificateKeyFile` a las rutas que creaste en el paso 2.
    
    ![image.png](image%202.png)
    
    - Activa el sitio:
    
    ```jsx
    sudo a2ensite default-ssl.conf
    ```
    
    - Reinicia Apache:
    
    ```jsx
    sudo systemctl restart apache2
    ```
    

![image.png](image%203.png)

### Comparacion:

Al entrar en la pagina saldrá un aviso por certificados invalidos.

![image.png](image%204.png)

Esto se debe a que los certificados son autofirmados y esto hace que la pagina sea marcada como sospechosa.

![image.png](image%205.png)

Si nos fijamos en paginas oficiales podremos ver como estos estan firmados por entidades de confianza.

![image.png](image%206.png)