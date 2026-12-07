# Experiment 5(a): Socket Programming for HTTP Webpage Upload and Download


| **Name** | MANORAJAPRIYAN.L.E |
| **Register Number** | 212225040227 |


---

## 🎯 AIM

To write and execute a Python program using TCP sockets and HTTP protocol to upload and download webpage content between a client and a server.

## ⚙️ ALGORITHM

1. Start the program.
2. Create a TCP socket and bind it to the server address and port number.
3. Establish a connection between the client and server.
4. Accept the client's request for uploading or downloading data.
5. For downloading, send the webpage content using an HTTP GET request.
6. For uploading, receive the client data using an HTTP POST request.
7. Save the uploaded data into a file on the server.
8. Send an appropriate HTTP response to the client.
9. Close the connection and stop the program.

---

## 💻 PROGRAM

### 1. Server Program (`server.py`)

```python
import socket
import os

s = socket.socket()
s.bind(("localhost", 8081))
s.listen(1)

print("Server running...")

while True:
    c, addr = s.accept()
    print("Client connected:", addr)

    request = b""

    while b"\r\n\r\n" not in request:
        request += c.recv(1024)

    header, body = request.split(b"\r\n\r\n", 1)
    header = header.decode()

    if "GET" in header:
        if os.path.exists("index.html"):
            with open("index.html", "r") as f:
                data = f.read()

            response = (
                "HTTP/1.1 200 OK\r\n"
                "Content-Type: text/html\r\n"
                "Connection: close\r\n\r\n" + data
            )
        else:
            response = "HTTP/1.1 404 Not Found\r\n\r\nFile not found"

        c.sendall(response.encode())

    elif "POST" in header:
        content_length = 0

        for line in header.split("\r\n"):
            if line.lower().startswith("content-length:"):
                content_length = int(line.split(":")[1].strip())

        while len(body) < content_length:
            body += c.recv(1024)

        with open("upload.txt", "wb") as f:
            f.write(body[:content_length])

        c.sendall(
            b"HTTP/1.1 200 OK\r\n"
            b"Connection: close\r\n\r\n"
            b"File Uploaded Successfully"
        )

        print("File uploaded successfully")

    c.close()
```

### 2. Client Program (`client.py`)

```python
import socket

s = socket.socket()
s.connect(("localhost", 8081))

ch = input("1. Download  2. Upload: ")

if ch == "1":
    req = "GET / HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n"
    s.sendall(req.encode())

    data = b""

    while True:
        part = s.recv(4096)
        if not part:
            break
        data += part

    print(data.decode())

elif ch == "2":
    msg = input("Enter data to upload: ")
    body = msg.encode()

    req = (
        "POST /upload HTTP/1.1\r\n"
        "Host: localhost\r\n"
        "Content-Length: " + str(len(body)) + "\r\n"
        "Connection: close\r\n\r\n"
    )

    s.sendall(req.encode() + body)

    data = b""

    while True:
        part = s.recv(1024)
        if not part:
            break
        data += part

    print(data.decode())

else:
    print("Invalid choice")

s.close()
```

### 3. Webpage (`index.html`)

Create an `index.html` file in the same folder.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NetworkX | Computer Networks Lab</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #080b16;
    color: white;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: #101426;
    border-bottom: 1px solid #272c45;
}

.logo {
    font-size: 23px;
    font-weight: bold;
    color: #a78bfa;
    letter-spacing: 2px;
}

nav span {
    color: #8b91aa;
    font-size: 12px;
}

.hero {
    padding: 65px 8% 45px;
    background: radial-gradient(circle at 80% 30%, #33206b, #101426 50%, #080b16);
}

.tag {
    color: #b49aff;
    border: 1px solid #7954d9;
    display: inline-block;
    padding: 8px 15px;
    border-radius: 25px;
    font-size: 11px;
    margin-bottom: 25px;
}

.hero h1 {
    font-size: clamp(35px, 6vw, 58px);
    line-height: 1.15;
    max-width: 650px;
}

.hero h1 span {
    color: #a78bfa;
}

.hero p {
    color: #a5abc0;
    margin-top: 20px;
    line-height: 1.8;
    max-width: 550px;
    font-size: 14px;
}

.hero-btn {
    display: inline-block;
    margin-top: 28px;
    padding: 14px 25px;
    border-radius: 8px;
    background: #8054e8;
    color: white;
    text-decoration: none;
    font-size: 13px;
    font-weight: bold;
}

main {
    padding: 45px 8%;
}

.section-title {
    font-size: 23px;
    margin-bottom: 8px;
}

.subtitle {
    color: #858ba4;
    font-size: 13px;
    margin-bottom: 25px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 18px;
}

.card {
    background: #141a2d;
    padding: 25px;
    border: 1px solid #282f4a;
    border-radius: 13px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-6px);
    border-color: #9b78ff;
    box-shadow: 0 8px 25px #5533a533;
}

.icon {
    font-size: 28px;
    margin-bottom: 18px;
}

.card h3 {
    font-size: 16px;
    margin-bottom: 12px;
}

.card p {
    font-size: 12px;
    color: #9ba2ba;
    line-height: 1.7;
}

.number {
    color: #a78bfa;
    font-size: 11px;
    margin-bottom: 12px;
    letter-spacing: 1px;
}

.profile {
    margin-top: 35px;
    padding: 25px;
    background: linear-gradient(110deg, #191c38, #222044);
    border: 1px solid #38315e;
    border-radius: 13px;
}

.profile h2 {
    color: #b49aff;
    margin-bottom: 20px;
    font-size: 18px;
}

.details {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    gap: 20px;
}

.details p {
    color: #999fb5;
    font-size: 11px;
    margin-bottom: 7px;
}

.details h4 {
    font-size: 13px;
}

.status {
    margin-top: 25px;
    padding: 17px 20px;
    background: #10251f;
    border: 1px solid #1b6749;
    border-radius: 10px;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
    font-size: 12px;
}

.status span {
    color: #4adea1;
}

footer {
    padding: 22px;
    text-align: center;
    background: #101426;
    color: #777f9a;
    font-size: 11px;
    border-top: 1px solid #272c45;
}

@media(max-width: 500px) {
    .hero {
        padding-top: 45px;
    }

    nav {
        padding: 18px 5%;
    }

    main {
        padding: 35px 5%;
    }
}
</style>
</head>

<body>

<nav>
    <div class="logo">NETWORKX.</div>
    <span>COMPUTER NETWORKS LAB</span>
</nav>

<section class="hero">
    <div class="tag">✦ EXPERIMENT 05A · TCP / HTTP</div>

    <h1>
        CONNECTING<br>
        THE <span>DIGITAL</span><br>
        WORLD.
    </h1>

    <p>
        Explore the power of computer networks through
        socket programming. Experience how clients and
        servers communicate, transfer data and exchange
        information using HTTP protocols.
    </p>

    <a href="#experiments" class="hero-btn">
        EXPLORE EXPERIMENT →
    </a>
</section>

<main>

    <h2 class="section-title" id="experiments">
        Network Technologies
    </h2>

    <p class="subtitle">
        Understanding the fundamentals of network communication.
    </p>

    <div class="cards">

        <div class="card">
            <div class="number">01 / PROTOCOL</div>
            <div class="icon">🌐</div>
            <h3>HTTP Protocol</h3>
            <p>Understand how web browsers and servers exchange requests and responses.</p>
        </div>

        <div class="card">
            <div class="number">02 / COMMUNICATION</div>
            <div class="icon">🔗</div>
            <h3>TCP Sockets</h3>
            <p>Establish reliable communication between client and server applications.</p>
        </div>

        <div class="card">
            <div class="number">03 / TRANSFER</div>
            <div class="icon">📥</div>
            <h3>File Download</h3>
            <p>Retrieve webpage content from the server using HTTP GET requests.</p>
        </div>

        <div class="card">
            <div class="number">04 / TRANSFER</div>
            <div class="icon">📤</div>
            <h3>File Upload</h3>
            <p>Send data from the client to the server using HTTP POST requests.</p>
        </div>

    </div>

    <div class="profile">
        <h2>STUDENT PROFILE</h2>

        <div class="details">
            <div>
                <p>STUDENT NAME</p>
                <h4>Manorajapriyan L.E</h4>
            </div>

            <div>
                <p>REGISTER NUMBER</p>
                <h4>212225040227</h4>
            </div>

            <div>
                <p>DEPARTMENT</p>
                <h4>B.E Computer Science</h4>
            </div>

            <div>
                <p>SUBJECT</p>
                <h4>Computer Networks Lab</h4>
            </div>
        </div>
    </div>

    <div class="status">
        <b>● SERVER STATUS</b>
        <span>ONLINE — HTTP 200 OK</span>
    </div>

</main>

<footer>
    NETWORKX © 2026 | BUILT WITH PYTHON, TCP & HTTP
    <br><br>
    Connecting Ideas. Building Networks.
</footer>

</body>
</html>
```

---

## 📸 OUTPUT

<img width="1912" height="1025" alt="image" src="https://github.com/user-attachments/assets/2f709349-c606-4002-aafa-e21ca7fe996a" />

<img width="1917" height="1012" alt="image" src="https://github.com/user-attachments/assets/aa3166ef-299e-40a3-98d4-d5de6ac1ef17" />

<img width="1917" height="1072" alt="Screenshot 2026-11-27 104023" src="https://github.com/user-attachments/assets/2a49b55f-fbd0-470d-8f05-21cac75893b0" />





## ▶️ EXECUTION

**Step 1:** Open the project folder in VS Code.

**Step 2:** Start the server in the first terminal.

```bash
python server.py
```

**Step 3:** Open another terminal and execute the client.

```bash
python client.py
```

**Step 4:** Select the required operation.

- Enter `1` to download the webpage.
- Enter `2` to upload text to the server.

**Step 5:** Open the browser and visit:

```text
http://localhost:8081
```

## ✅ RESULT

Thus, the Python program for HTTP webpage upload and download using TCP socket programming was successfully created and executed. The client-server communication was tested using HTTP GET and POST requests.
