### Step-by-Step Instructions

1. **Obtain the `msal_example` test binary**:
   You can either message on the [Himmelblau Matrix Channel](https://matrix.to/#/#himmelblau:matrix.org) and request a test build, or build the sources yourself from the [project repo](https://github.com/himmelblau-idm/msal_example). Make sure you build with the [latest version of libhimmelblau](https://crates.io/crates/libhimmelblau).

2. **Install `mitmproxy`**:
   Install `mitmproxy` using `apt`:
   ```bash
   sudo apt install mitmproxy
   ```

3. **Start `mitmweb`**:
   Run the following command to start `mitmweb`:
   ```bash
   mitmweb
   ```
   This starts `mitmweb` and opens a web interface for monitoring HTTP and HTTPS traffic.

4. **Access the Web Interface**:
   Open your web browser and go to:
   ```
   http://127.0.0.1:8081/
   ```
   You should see the `mitmweb` dashboard for viewing captured traffic.

5. **Run Your Command**:
   In a separate terminal, run your program with `HTTPS_PROXY` set to `mitmproxy`'s proxy port (default is `8080`):
   ```bash
   HTTPS_PROXY=https://127.0.0.1:8080 ./msal_example
   ```
   This routes your program's HTTPS traffic through `mitmproxy`.

6. **Capture and Save the HAR File**:
   - Go to the `mitmweb` dashboard in your web browser.
   - Click on the "File" drop down menu, then "Save".
   - Your browser will download a file called 'flows'

That's it! You have now captured and saved HTTP(S) traffic as a HAR file.

Search the contents of the file for your password, as it will be present. Remove this password before sharing the file.

If the authentication was successful, there will also be a valid access token and refresh token present. These should also be removed or obfuscated. Search the file for json keys such as 'refresh_token' and 'access_token'.