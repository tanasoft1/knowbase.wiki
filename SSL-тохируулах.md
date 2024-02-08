<h3 align="center">Nginx дээр SSL тохируулах</h3>

---

<p align="center"> Nginx дээр SSL тохируулах.
    <br> 
</p>

## 📝 Агуулга

- [About SSL certificate ](#about)
- [Types of SSL certificate](#ssltypes)
- [SSL certificate file formats](#ssl_formats)
- [Sectigo Certification Authority && ITools](#sec_itools)
- [SSL certificate request](#cert_request)
- [SSL verification steps](#verification)
- [Configuring SSL certificate on nginx ](#configure)
- [TLDR](#tldr)

## 🧐 About SSL certificate <a name = "about"></a>

An SSL certificate is a digital certificate that authenticates a website's identity and enables an encrypted connection. SSL stands for Secure Sockets Layer, a security protocol that creates an encrypted link between a web server and a web browser.

Companies and organizations need to add SSL certificates to their websites to secure online transactions and keep customer information private and secure.

##  Types of SSL certificate <a name = "ssltypes"></a>
1.  **Domain Validated (DV) SSL Certificate**: DV certificates are the most basic type of SSL certificate. They verify only that the domain is registered and that the person requesting the certificate has control over the domain. DV certificates are quick to obtain and are suitable for basic websites.
    
2.  **Organization Validated (OV) SSL Certificate**: OV certificates require a higher level of validation compared to DV certificates. In addition to verifying domain ownership, the Certificate Authority (CA) also validates the organization's information. This type of certificate provides more trust to users, as it confirms that the organization behind the website is legitimate.
    
3.  **Extended Validation (EV) SSL Certificate**: EV certificates offer the highest level of validation and trust. CAs conduct a thorough verification process to confirm the legal identity, physical existence, and operational status of the organization. Websites with EV certificates display the organization's name prominently in the browser's address bar, along with a green padlock symbol, indicating the highest level of security and trust.
    
4.  **Wildcard SSL Certificate**: A wildcard SSL certificate secures a domain and its unlimited subdomains with a single certificate. For example, a wildcard certificate for "*.example.com" would secure "example.com", "blog.example.com", "shop.example.com", etc.
    
5.  **Multi-Domain SSL Certificate (SAN)**: Multi-Domain SSL certificates, also known as Subject Alternative Name (SAN) certificates, allow you to secure multiple domains and subdomains within a single certificate. This is useful for organizations that manage several websites or have multiple domains pointing to the same server.
    
6.  **Unified Communications Certificate (UCC)**: Similar to SAN certificates, UCCs are specifically designed for Microsoft Exchange and Office Communications Server environments. They allow secure communication for multiple domain names, subdomains, and hostnames associated with Microsoft products.
    
7.  **Code Signing Certificate**: While not strictly an SSL certificate for web servers, a code signing certificate is used to digitally sign software, scripts, and executables. This verifies the authenticity and integrity of the code, assuring users that it has not been tampered with or altered since it was signed.

## 🗒️ SSL certificate file formats <a name = "ssl_formats"></a>
1.  **PEM (Privacy Enhanced Mail)**: PEM is a widely used format that can contain several types of data, including SSL certificates, private keys, and certificate chains. PEM files are Base64 encoded ASCII files with delimiters (-----BEGIN CERTIFICATE----- and -----END CERTIFICATE-----). They may have extensions like `.pem`, `.crt`, `.cer`, or `.key`.
    
2.  **DER (Distinguished Encoding Rules)**: DER is a binary format used to store certificates and can also represent the same information as PEM format. DER-encoded certificates have extensions like `.der`, `.cer`, or `.crt`. These files are not human-readable like PEM files.
    
3.  **PKCS#12 / PFX (Personal Information Exchange)**: PKCS#12 is a binary format commonly used to store a certificate along with its associated private key and any intermediate certificates. PFX files typically have extensions like `.pfx` or `.p12`. They are password-protected and can be imported into various systems, including web servers and browsers.
    
4.  **PKCS#7 / P7B (Public-Key Cryptography Standards)**: PKCS#7 is used to bundle one or more certificates together in a single file. These files usually have extensions like `.p7b` or `.p7c`. They don't contain private keys and are often used to distribute certificate chains.
    
5.  **PEM Bundle**: A PEM bundle is a collection of PEM-encoded certificates concatenated into a single file. This is commonly used when a server requires both the certificate and intermediate CA certificates in a single file.
    
6.  **JKS (Java KeyStore)**: JKS is a Java-specific format used to store private keys and certificates in a Java KeyStore file. It's often used with Java-based applications and web servers like Apache Tomcat.
    
7.  **DER-encoded Certificate with Chain**: Similar to PEM, this format stores the certificate along with the certificate chain in a single DER-encoded file.

##  Sectigo Certification Authority && ITools <a name = "sec_itools"></a>
Sectigo Certification Authority is a well-known Certificate Authority (CA) that provides SSL/TLS certificates and other digital security solutions.

##  SSL certificate request process <a name = "cert_request"></a>
An SSL certificate request, also known as a Certificate Signing Request (CSR), is a piece of data generated by a server or device intending to obtain an SSL/TLS certificate from a Certificate Authority (CA). The CSR contains information about the entity requesting the certificate, such as its name, organization, location, and public key. The CA uses this information to generate a digital certificate that binds the public key to the entity's identity.

Here's what typically happens during the SSL certificate request process:

1.  **Generate a Private Key**: The first step is to generate a private key on the server or device where the SSL certificate will be installed. This private key is kept secure and is used to encrypt and decrypt data during SSL/TLS communication.
    
2.  **Generate a CSR**: Using the private key, a CSR is generated. The CSR includes information such as the Common Name (CN) (typically the domain name for which the certificate will be used), organization name, organizational unit, locality, state/province, and country.
    
3.  **Submit CSR to the CA**: The generated CSR is submitted to the chosen CA during the SSL certificate purchase or issuance process. The CA will use the information in the CSR to verify the identity of the entity requesting the certificate.
    
4.  **CA Verification**: The CA performs various verification checks to ensure the authenticity of the entity and its right to use the domain name specified in the CSR. This may involve verifying the organization's legal status, domain ownership, and other details.
    
5.  **Certificate Issuance**: Upon successful verification, the CA issues an SSL/TLS certificate that binds the public key contained in the CSR to the entity's identity. This certificate is signed by the CA's private key, forming a chain of trust.

Overall, the SSL certificate request process involves generating a CSR containing essential information about the entity, submitting it to a trusted CA for verification, and receiving a digitally signed certificate that enables secure communication over the internet.

##  Configuring SSL certificate on nginx <a name = "configure"></a>
1.  **Create CRT chain**: 
```
cat STAR_vix_mn.crt USERTrustRSAAAACA.crt SectigoRSADomainValidationSecureServerCA.crt AAACertificateServices.crt >> vix-bundle.crt
```
    
2.  **Create .key file out of .pfx file**: 
```
openssl pkcs12 -in filename.pfx -nocerts -out key.pem
```
```
openssl rsa -in key.pem -out vix-server.key
```

    
3.  **Configure on nginx.conf**: 
```
server {
	listen 443 ssl
	server_name someapp.vix.mn www.someapp.vix.mn;
	ssl_certificate C:/nginx/ssl/vix-bundle.crt;
	ssl_certificate_key C:/nginx/ssl/vix-server.key;
	ssl_protocols TLSv1.3;
}
```

##  TLDR <a name = "tldr"></a>

Тодорхой windows IIS сервер дээрээс шинээр **CERTIFICATE REQUEST** үүсгэнэ. Үүсгэсэн **CERTIFICATE REQUEST**-ээрээ SSL Certificate авах хүсэлт **Itools** - руу орж илгээнэ. Хүсэлтийн хариу тухайн SSL авч буй domain - ий  имэйл дээр ирдэг.

**CERTIFICATE REQUEST** үүсгэсэн серверийн IIS дээрээс **Complete Certificate Request** дарсны дараа
**Export** дарж **.pfx** үүсгэж авна.

1.  ### Bundle Crt үүсгэх

-   STAR_vix_mn.crt
-   USERTrustRSAAAACA.crt
-   SectigoRSADomainValidationSecureServerCA.crt
-   AAACertificateServices.crt

Эдгээр 4 - н file - ийг нэгтгэн bundle.crt үүсгэнэ.
```
cat STAR_vix_mn.crt USERTrustRSAAAACA.crt SectigoRSADomainValidationSecureServerCA.crt AAACertificateServices.crt >> vix-bundle.crt
```


2.  ###  Key file үүсгэх
```
openssl pkcs12 -in filename.pfx -nocerts -out key.pem
```
```
openssl rsa -in key.pem -out vix-server.key
```
3. ### Nginx тохируулах
```
server {
	listen 443 ssl
	server_name someapp.vix.mn www.someapp.vix.mn;
	ssl_certificate C:/nginx/ssl/vix-bundle.crt;
	ssl_certificate_key C:/nginx/ssl/vix-server.key;
	ssl_protocols TLSv1.3;
}
```