<pre># In order to run PLN you need to VPN to UC’s network and ssh to a server with:
ssh szymon@10.165.4.32

# Go to user’s directory
cd

# List all running processes and find PID of PLN
ps -u

# Stop PLN with e.g. 21476 PID
kill 21476

# Remove previous sources
rm -rf PLNconverter/ 

# Clone recent sources 
git clone https://github.com/sajmmon/PLNconverter.git

# Enter PLN directory
cd PLNconverter/

# Build sources
gradle clean build

# Run the application
java -jar build/libs/*.jar

# Within short while the application should be running and available in:
http://localhost:8090/pln/
</pre>