# Web infrastructure design

Whiteboard designs for hosting `www.foobar.com`, from a single server up to a
split, redundant infrastructure. Each task file contains the link to its diagram
(the images are in the `images/` folder).

| Task | File | Diagram |
|---|---|---|
| 0. Simple web stack | `0-simple_web_stack` | `images/0-simple_web_stack.png` |
| 1. Distributed web infrastructure | `1-distributed_web_infrastructure` | `images/1-distributed_web_infrastructure.png` |
| 2. Secured and monitored web infrastructure | `2-secured_and_monitored_web_infrastructure` | `images/2-secured_and_monitored_web_infrastructure.png` |
| 3. Scale up | `3-scale_up` | `images/3-scale_up.png` |

---

## 0. Simple web stack

![Simple web stack](images/0-simple_web_stack.png)

### What happens when a user visits the site

1. The user types `www.foobar.com` in the browser.
2. The browser asks DNS for the IP address of `www.foobar.com`. The `www` record
   points to `8.8.8.8`, so DNS answers with that IP.
3. The browser opens a TCP connection to `8.8.8.8` on port 80 and sends an HTTP
   request.
4. **Nginx** (the web server) receives the request. It serves static files
   (HTML, CSS, images) itself and passes dynamic requests to the application server.
5. The **application server** runs the **code base**, which may query the
   **MySQL** database.
6. The response goes back through Nginx to the user's browser, which renders the page.

### Specifics

- **What is a server:** a computer (physical or virtual), usually in a data
  center, that runs programs to provide a service to other computers (clients)
  over a network.
- **Role of the domain name:** it gives a human-readable name (`foobar.com`) to
  an IP address, so users don't have to remember `8.8.8.8`. DNS translates the
  name into the IP.
- **Type of DNS record for `www`:** an **A record**: it maps `www.foobar.com`
  directly to the IPv4 address `8.8.8.8`. (A CNAME pointing to `foobar.com`
  would also work, but here the requirement is that `www` points to the server IP.)
- **Role of the web server (Nginx):** accepts HTTP(S) requests, serves static
  content, and acts as a reverse proxy that forwards dynamic requests to the
  application server, then returns the responses to the client.
- **Role of the application server:** runs the application code (business
  logic) and generates dynamic content, for example building a page from data
  in the database.
- **Role of the database (MySQL):** stores the website's data persistently
  (users, posts, etc.) and lets the application read and write it with SQL.
- **How the server communicates with the user's computer:** over the internet
  using the **TCP/IP** protocol suite. The browser and the server exchange
  **HTTP** (or HTTPS) messages carried by TCP.

### Issues with this infrastructure

- **SPOF (single point of failure):** there is only one server. If it goes down
  (hardware failure, crash, network issue), the whole website is down.
- **Downtime during maintenance:** deploying new code or restarting the web
  server makes the site unavailable while it restarts, because no other server
  can take the traffic.
- **Cannot scale:** one server has limited CPU, RAM and bandwidth. If traffic
  grows too much the server gets overloaded and the site becomes slow or
  unreachable; you can't just add capacity.

---

## 1. Distributed web infrastructure

![Distributed web infrastructure](images/1-distributed_web_infrastructure.png)

### What was added and why

- **Load balancer (HAProxy):** receives all the traffic (the `www` record now
  points to its IP) and spreads requests across the two servers. This avoids
  overloading one machine, and if one server fails the load balancer keeps
  sending traffic to the other.
- **A second server (Nginx + application server + code base + MySQL):** gives
  more capacity to handle traffic and removes the single web/app server as a
  point of failure.
- **Second web server and application server:** each server can answer
  requests on its own, so the load balancer can use both.
- **Second database (Replica):** keeps a copy of the data, can serve read
  queries, and can be promoted if the Primary is lost.

### Load-balancer distribution algorithm

The load balancer uses **Round Robin**: requests are sent to the servers in
turn (request 1 → server 1, request 2 → server 2, request 3 → server 1, …).
Each server receives about the same number of requests. HAProxy also runs
health checks and skips a server that is down.

### Active-Active or Active-Passive

This setup is **Active-Active**: both servers are serving traffic at the same
time.

- **Active-Active:** all nodes handle traffic simultaneously; the load is shared
  and capacity is higher. If one node fails, the others absorb its traffic.
- **Active-Passive:** only the active node handles traffic; the passive node
  stays on standby and only takes over when the active one fails (failover).
  Simpler, but the standby capacity is unused most of the time.

### How a Primary-Replica (Master-Slave) database cluster works

The **Primary** accepts all writes (INSERT, UPDATE, DELETE). Every change is
recorded in its binary log, and the **Replica** continuously copies that log
and replays the changes, so it holds an up-to-date copy of the data
(replication is usually asynchronous, so the Replica can be slightly behind).

### Primary node vs Replica node, from the application's point of view

- The application must send **all writes to the Primary**.
- The **Replica is read-only**: the application can send read queries (SELECT)
  to it to take load off the Primary. Writing to the Replica is not allowed,
  since its data would diverge from the Primary.

### Issues with this infrastructure

- **SPOF:** the load balancer is a single point of failure (if HAProxy goes
  down, nobody can reach the site). The Primary database is also a SPOF for
  writes: if it fails, no data can be written until a Replica is promoted.
- **Security issues:** there is no firewall, so the servers are exposed to any
  traffic on any port, and there is no HTTPS, so data between the users and the
  site travels in clear text and can be read or modified.
- **No monitoring:** nobody is alerted when a server is down, overloaded, or
  running out of disk, and there are no metrics or logs to understand problems.

---

## 2. Secured and monitored web infrastructure

![Secured and monitored web infrastructure](images/2-secured_and_monitored_web_infrastructure.png)

### What was added and why

- **3 firewalls** (one in front of each server, including the load balancer):
  only the needed ports are allowed (443/80 on the load balancer; on the web
  servers, only traffic from the load balancer and SSH from admins), which
  protects the servers from unwanted access and attacks.
- **1 SSL certificate for `www.foobar.com`:** installed on the load balancer so
  the site is served over **HTTPS**.
- **3 monitoring clients** (data collectors such as Sumo Logic or Datadog
  agents), one on each server: they collect logs and metrics and send them to
  the monitoring service.

### What firewalls are for

A firewall filters network traffic using rules (source, destination, port,
protocol). It allows legitimate traffic and blocks everything else, reducing
the attack surface of each server.

### Why the traffic is served over HTTPS

HTTPS encrypts the traffic between the user's browser and the site using
SSL/TLS. Nobody in between can read or alter the data (passwords, cookies,
personal data), and the certificate proves to the user that they are really
talking to `www.foobar.com`. Browsers also flag HTTP sites as "Not secure".

### What monitoring is used for

Monitoring tracks the health and performance of the infrastructure (uptime,
CPU, memory, disk, response time, errors, traffic). It raises alerts when
something goes wrong so the team can react quickly, and it gives the data
needed to find the cause of problems and plan capacity.

### How the monitoring tool collects data

A monitoring **agent (client)** runs on each server. It reads logs (for example
the Nginx access and error logs) and collects system and application metrics,
then sends them over the network to the monitoring service, where they are
stored, graphed, and used for alerts.

### How to monitor the web server's QPS

QPS = queries (requests) per second. To monitor it:

- have the monitoring agent read Nginx's access log (each line is one request)
  or Nginx's status endpoint (`stub_status`), which exposes request counters;
- send those counts to the monitoring service, which computes requests per
  second, shows it on a dashboard, and alerts if it goes above or below a
  threshold.

### Issues with this infrastructure

- **Terminating SSL at the load balancer:** traffic is decrypted at the load
  balancer and travels **unencrypted (HTTP)** between the load balancer and the
  web servers. Anyone able to watch the internal network can read it. Also the
  load balancer does all the encryption work and is the only place the
  certificate lives.
- **Only one MySQL server accepts writes:** the Primary is a single point of
  failure for writes. If it goes down, the application can't save any data
  until a Replica is promoted. It also limits write performance, since all
  writes go to one machine.
- **Servers with identical components (database + web server + app server on
  each):** the components compete for the same CPU, memory and disk, so one
  busy component (for example the database) slows down the others. They can't
  be scaled independently, and one server failure takes down several roles at
  once.

---

## 3. Scale up

![Scale up](images/3-scale_up.png)

### What was added and why

- **1 more server:** together with the existing ones, it allows each component
  to run on its own machine (see below).
- **A second load balancer (HAProxy) configured as a cluster with the first
  one:** the two load balancers share a virtual IP (for example with
  keepalived/VRRP). If the active one fails, the other takes over the IP and
  keeps serving traffic, so the load balancer is no longer a single point of
  failure.
- **Components split onto their own servers:**
  - **Web server (Nginx)** on its own server: handles HTTP connections and
    static files without competing for resources with the app or the database.
  - **Application server** on its own server: gets all its CPU and memory for
    running the code, and can be scaled by adding more application servers.
  - **Database (MySQL)** on its own server: gets dedicated memory and disk I/O,
    which databases need the most, and can be tuned, backed up and scaled
    independently.

  Splitting the components means each one can be sized, scaled and maintained
  separately, and a problem in one role doesn't directly take down the others.
