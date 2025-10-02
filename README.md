# Setup
### Creating a virtual Python environment for this project
`python -m venv env`
<br><br>
### Entering the local vitual environemnt
When activating the virtual environment you may face permission issues, run the following command to resolve it
<br>
`Set-ExecutionPolicy Unrestricted -Scope Process`

Activate the virtual environment
<br>
`.\env\Scripts\activate`
<br><br>
### Installing the necessary dependencies for the app to run
Installing necessary modules required to run this project onto the virtual environment
<br>
`pip install -r .\requirements.txt`
<br><br>
### Create ngrok credentials
1. Sign up for an ngrok free account. https://dashboard.ngrok.com/
2. With your free ngrok account, login to the dashboard. Look for the section that says "Your Authtoken" from ngrok. Copy that string. https://dashboard.ngrok.com/get-started/your-authtoken
<br>
Execute the following command to store the authentication credentials locally
<code>
ngrock authtoken *insert your auth token here*
</code>
<br>

### Start the server
Run the following command to start the server at http://localhost:5011
<code>
streamlit run app.py --server.port 5011
</code>
