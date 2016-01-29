<pre># In order to run piLINCS you need to VPN to UC’s network and ssh with:
ssh szymon@10.165.4.32

# Go to user’s directory
cd

# List all running processes and find PID of piLINCS
ps -u

# Stop PLN with e.g. 21476 PID
kill 21476

# Remove previous sources
rm -rf pilincs/ 

# Clone recent sources 
git clone https://github.com/sajmmon/Pilincs.git

# Enter PLN directory
cd pilincs/

# Build sources
gradle clean build

# Run the application
java -jar build/libs/*.jar

# Within short while the application should be running and available in:
http://localhost:8080/pilincs/
</pre>