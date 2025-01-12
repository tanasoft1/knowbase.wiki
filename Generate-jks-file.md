# p12 file uusgeh
// crt bolon key file ashiglan p12 file uusgeh
// name --> alias name. #xyp
// password --> password. #hurdan
openssl pkcs12 -export -legacy \
  -keypbe PBE-SHA1-3DES \
  -certpbe PBE-SHA1-3DES \                
  -in /Users/katze/key/client.crt \         
  -inkey /Users/katze/key/client.key \
  -name "xyp" \
  -out /Users/katze/key/client.p12

# jks file uusgeh
// gargaj avsan p12 file aaraa jks file uusgeh
// password --> password. #hurdan
keytool -importkeystore \
  -deststorepass hurdan \
  -destkeystore /Users/katze/key/key.jks \
  -srckeystore /Users/katze/key/client.p12 \
  -srcstoretype PKCS12