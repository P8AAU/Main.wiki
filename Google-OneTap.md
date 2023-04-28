### 1. Generer SHA1 nøgle
1. Installer et JDK ([Download](https://www.oracle.com/cis/java/technologies/downloads/))
2. Find ud af hvor du har din .android mappe på din pc (på Windows er det ofte `C:\users\<USER>\.android\`
3. Åben en terminal i mappen: `.../java/jdk-20/bin`
4. Kør denne komando fra terminalen: `keytool -list -v -keystore <.android path>\debug.keystore -alias androiddebugkey -storepass android -keypass android`
5. Gem SHA1 nøglen ![image](https://user-images.githubusercontent.com/8604453/235229438-f68b5508-410e-4b63-ad0a-5897aca52261.png)

### 2. Sæt din Oauth client op på Google Cloud Platform
1. Gå til https://console.cloud.google.com/apis/credentials?project=aaulys
2. Tryk på "+ CREATE CREDENTIALS" ![image](https://user-images.githubusercontent.com/8604453/235230171-b54dfd6b-df2d-4333-81e4-ddea829e41aa.png)
3. Udfyld felterne som set på billedet (med EGET Name og SHA-1 certificate fingerprintet fra tidligere): 
![image](https://user-images.githubusercontent.com/8604453/235230379-4b5784d8-06f7-4fab-ad2e-acdac74d00f3.png)
4. Tryk "CREATE"

### 3. Tilføj dig som testbruger af appen
1. Gå til https://console.cloud.google.com/apis/credentials/consent?project=aaulys
2. Tryk på knappen "+ ADD USERSS" under "Test users"
3. Tilføj din gmail som en testbruger

### 4. Log ind på google på din telefon
1. Gå ind i settings
2. Gå til account settings
3. Login med google

### 5. ???
1. Profit