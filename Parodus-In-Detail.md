<div>

<header id="ht-headerbar">

<div class="ht-headerbar-left"><a href="" id="ht-menu-toggle" class="sp-aui-icon-small sp-aui-iconfont-appswitcher"></a></div>

<div class="ht-headerbar-right">

<div id="ht-search">

<div class="ht-search-input" style="display: none;">

<form action="#" method="GET" id="search"><input class="search-input" placeholder="Search" tabindex="-1" autocomplete="off" name="q" value="" type="text"> <input name="max" value="15" type="hidden"> <input style="display:none" tabindex="-4" type="submit"></form>

</div>

</div>

</div>

</header>

<aside id="ht-sidebar">

<div class="ht-sidebar-content">

<div class="ht-sidebar-content-scroll-container">

<header class="ht-sidebar-header">

</header>

<nav class="ht-pages-nav"></nav>

</div>

</div>

</aside>

</div>

<div id="ht-wrap-container">

<div id="ht-sidebar-dragbar">

<div class="ht-sidebar-drag-handle"><span class="drag-handle-1"></span><span class="drag-handle-2"></span><span class="drag-handle-3"></span></div>

</div>

<article id="ht-content" class="ht-content">

<header class="ht-content-header">

<div id="ht-breadcrumb">

</div>

</header>

<div id="main-content" class="wiki-content sp-grid-section" data-index-for-search="true">

<div class="section section-1" id="src-208383491_safe-id-UGFyb2R1cy1JbkRldGFpbC1XZWJQQTo">

# <span>WebPA:</span>

WebPA is the communication channel from Cloud to RDK based home gateway devices. It helps to manage devices from Cloud[.](https://swagger.webpa.comcast.net/#/webpa) WEBPA protocol provides functionality of read/write access to device management parameters in an efficient manner as compared to TR-69 or SNMP.

</div>

<div class="section section-1" id="src-208383491_safe-id-UGFyb2R1cy1JbkRldGFpbC1QYXJvZHVzOg">

# <span>Parodus:</span>

The main idea behind **Parodus** is to separate the core Webpa routing from the platform specific service. **Parodus is a websocket client which connects to server** in the cloud & delivers messages to and from services running on the gateway device. Parodus provides communication mechanism between clients (e.g. Client1, Client2, Client3) and server.

![parodus_structure.png](parodus_structure.png)
<p align="center">
  <b>PARODUS STRUCTURE</b>
</p>

</div>

<div class="section section-1" id="src-208383491_safe-id-UGFyb2R1cy1JbkRldGFpbC1QYXJvZHVzRnVuY3Rpb25hbGl0aWVzOg">

# <span>Parodus Functionalities:</span>

*   **Websocket client**: Nopoll library used as Websocket Client. <span style="color: #2e3436;">Nopoll is an OpenSource WebSocket implementation (</span> [**<span style="color: #3465a4;">RFC 6455</span> **](http://tools.ietf.org/html/rfc6455)<span style="color: #2e3436;">). It allows building pure WebSocket solutions or to provide WebSocket support to existing TCP oriented applications.</span> Nopoll handles all the messages coming from or to the server asynchronously.

*   **Nanomsg Server:** Parodus acts asNanomsg server to distribute messages upstream and downstream (ref. [nanomsg](https://github.com/nanomsg/nanomsg)).

</div>

<div class="section section-1" id="src-208383491_safe-id-UGFyb2R1cy1JbkRldGFpbC1QYXJvZHVzSW50ZXJuYWxDb21tdW5pY2F0aW9uLUhvd1Bhcm9kdXNjb21tdW5pY2F0ZXN3aXRoY2xpZW50c29uZGV2aWNlOg">

# <span>Parodus Internal Communication - How Parodus communicates with clients on device:</span>

**Nanomsg** is used to communicate with Parodus on the device. Nanomsg acts like internal bus. Client Server model is used where Parodus is server. This replaces previously defined RPC mechanisms. Message queues are implemented for both incoming WRP messages and outgoing WRP messages from nanomsg. This is same as nopoll incoming and outgoing queue architecture. Nanomsg is used in the following capacities:

· **Nanomsg Server:** Parodus is a nanomsg server that listens to incoming client requests & provides a mechanism for services on the device to register with Parodus.

· **libparodus/Nanomsg Client:** Libparodus is provided as a simple c library for any client that wants to communicate with Parodus. Service registration as well as "fire and forget" use cases are supported.

<div class="section section-2" id="src-208383491_safe-id-UGFyb2R1cy1JbkRldGFpbC1DbGllbnRjYW5hY3Rhczo">

## <span>Client can act as:</span>

1.  **Send only client**: Sends upstream messages to server

2.  **Send and receive client**: Sends upstream to server and receives downstream messages from server

</div>

</div>

<div class="section section-1" id="src-208383491_safe-id-UGFyb2R1cy1JbkRldGFpbC1DbGllbnRSZWdpc3RyYXRpb253aXRoUGFyb2R1cyhwcm92aWRlZGJ5bGlicGFyb2R1cyk6">

# <span>Client Registration with Parodus (provided by libparodus):</span>

This message is used by on device services that wish to register to parodus. During registration service name and port for sending data will be shared as part of this new WRP message [registration_message](https://github.com/Comcast/wrp-c/wiki/Web-Routing-Protocol#on-device-service-registration-message-definition). Registration msg will be sent to nanomsg server, that msg will contain specific URL of that client and service port number.

These registration port and service details are stored in a list in parodus which will be used to push or send messages downstream. Whenever any client gets registered with parodus that client will be added to that list. Clients will get deleted from that list when parodus observes that client is killed or dead.

![client_registration.png](client_registration.png)
<p align="center">
  <b>Client Registration</b>
</p>
                   
</div>

<div class="section section-1" id="src-208383491_safe-id-UGFyb2R1cy1JbkRldGFpbC1TZXJ2aWNlS2VlcEFsaXZlTWVzc2FnZShwcm92aWRlZGJ5bGlicGFyb2R1cyk6">

# <span>Service Keep Alive Message (provided by libparodus):</span>

To maintain connection with clients parodus sends keep alive messages to clients. It acts like heart beats.

</div>

<div class="section section-1" id="src-208383491_safe-id-UGFyb2R1cy1JbkRldGFpbC1VcHN0cmVhbUNvbW11bmljYXRpb246">

# <span>Upstream Communication:</span>

Upstream means sending messages from **<u class=" ">Device to Cloud.</u>** WRP Msg_type 4 [(msg_format)](https://github.com/Comcast/wrp-c/wiki/Web-Routing-Protocol#simple-event-definition) is used as upstream message. Upstream does not require any registration. Upstream messages will be received as PULL on fixed pre-defined port in Parodus which will be known to all clients without requiring any registration.

![Upstream_flow.png](Upstream_flow.png)
<p align="center">
  <b>Upstream Flow</b>
</p>
                

</div>

<div class="section section-1" id="src-208383491_safe-id-UGFyb2R1cy1JbkRldGFpbC1Eb3duc3RyZWFtQ29tbXVuaWNhdGlvbjo">

# <span>Downstream Communication:</span>

Downstream means sending messages from **<u class=" ">Cloud to Device</u>**. WRP Msg_type 3 [(msg_format)](https://github.com/Comcast/wrp-c/wiki/Web-Routing-Protocol#simple-request-response-definition) is used as downstream message. Parodus processes request coming through webpa server and sends to appropriate client by referring registered client list. Downstream requires registration, during registration service name and port for sending data will be shared as part of registration WRP message.

![Downstream_Flow.png](Downstream_Flow.png)
<p align="center">
  <b>Downstream Flow</b>
</p>
          

**CRUD:**

Parodus defines a CRUD model that can be used to store/retrieve any configuration from cloud. CRUD APIs are REST APIs that support create, update, delete and retrieve operations for the objects from json file or in-memory. This json file is served as database and gets updated for all GET/SET operations (ref. [CRUD-Model](https://github.com/Comcast/parodus/wiki/WRP-CRUD-Model-Details)).

**Parodus Command Line Argument:**

Parodus accepts command line arguments. Below are the parameters required as command line arguments -

<div class="tablewrap">

<table class="confluenceTable">

<thead class=" "></thead>

<tbody class=" ">

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

**<span style="color: #24292e;">Name</span>**

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

**<span style="color: #24292e;">Type</span>**

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

**<span style="color: #24292e;">Description</span>**

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/hw-model

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

string

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

The hardware model name.

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/hw-serial-number

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

string

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

The serial number.

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/hw-manufacturer

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

string

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

The device manufacturer.

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/hw-mac

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

string

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

The MAC address used to manage the device.

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/hw-last-reboot-reason

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

string

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

The last known reboot reason.

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/fw-name

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

string

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

<span style="color: #24292e;">The firmware name.</span>

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/boot-time

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

number

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

The boot time in unix time.

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/webpa-url

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

string

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

The URL that the WRP client should reach out to.

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/webpa-backoff-max

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

number

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

The maximum value of c in the binary backoff algorithm

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/webpa-ping-time

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

number

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

The maximum time to wait between pings before assuming the connection is broken.

</td>

</tr>

<tr>

<td class="confluenceTd" rowspan="1" colspan="1">

/webpa-inteface-used

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

string

</td>

<td class="confluenceTd" rowspan="1" colspan="1">

The device interface being used to connect to the cloud.

</td>

</tr>

</tbody>

</table>

</div>

**Open Source Libraries Used**: Parodus uses below mentioned libraries:

· **WRP-C:** Library to pack/unpack messages in WRP format. It converts msgpack into bytes/String/base64 and vice-versa (ref. [WRP-C](https://github.com/Comcast/wrp-c/wiki/Web-Routing-Protocol#on-device-service-registration-message-definition)).

· **NANOMSG:** for handling TCP socket client and server communication as a bus on 2 different processors.

· **LIBPARODUS:** nanomsg client, provides connectivity to parodus services, acts as parodus client (ref. [libparodus](https://github.com/Comcast/libparodus)).

· **PARODUS**: WebPA client coordinator (ref. [parodus](https://github.com/Comcast/parodus)).

</div>

</div>

</article>

<nav id="ht-post-nav"></nav>

<article id="html-search-results" class="ht-content" style="display: none;">

<header class="ht-content-header">

<div id="ht-spacetitle">

</div>

</header>

</article>

<footer id="ht-footer"></footer>

</div>
