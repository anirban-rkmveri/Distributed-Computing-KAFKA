# ########################### Main Server Machine ##################################

# Step 1: Kafka Installation process
`wget https://downloads.apache.org/kafka/3.7.0/kafka_2.13-3.7.0.tgz`   # install from terminal 

`tar -xvzf kafka_2.13-3.7.0.tgz`  # extract tar file

# Step 2: Check Ollama is running properly or not
:: `ollama run mistral/tinyllama/llama3`


# Create Virtual Environment at first # 

# Step 3: install packages in main server machine inside a virtual environment 
`pip install fastapi uvicorn jinja2 kafka-python requests`

#  Check all packages are installed or not
`python3 check_packages_installed_or_not.py`



# Step 4: Run kafka server / On that folder where you have download 
:: `cd Downloads/kafka_2.13-3.7.0`

#   In same location on terminal run zookeeper Main machine 
::: `bin/zookeeper-server-start.sh config/zookeeper.properties`

#   In same location on terminal run kafka broker Main machine 
::: `bin/kafka-server-start.sh config/server.properties`

# Step 5: In same location on terminal create kafka topic

`bin/kafka-topics.sh --create --topic physics_topic --bootstrap-server localhost:9092` // physics topic 

`bin/kafka-topics.sh --create --topic math_topic --bootstrap-server localhost:9092` // Math topic 

`bin/kafka-topics.sh --create --topic biology_topic --bootstrap-server localhost:9092` // Biology topic 

#  Check Which topic is created till now 
bin/kafka-topics.sh --list --bootstrap-server localhost:9092


# ########################### Domain Server Machine setup ##################################
# Step 1: Install following packages:
`pip install kafka-python requests`

# Step 2: Check ollama is running or not 
`ollama run mistral`

# Step 3: Set Main machine ip address write that ip on domain source code 
`ip addr`

# ########################### Running process Main server ##################################

# Go to main server directory cd Main server
# Then run 
`uvicorn webhook:app --host 0.0.0.0 --port 8000`

# ########################### Running process Domain server ##################################

# Go to Domain server directory cd Domain_server
# Then run 
`python3 consumer.py`



















curl -X POST http://localhost:8000/ask -H "Content-Type: application/json" -d '{"query":"Derivative of x^2"}'
