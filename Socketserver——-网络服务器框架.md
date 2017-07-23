# Socketserver—— 网络服务器框架
2017年7月20日 星期四
##### 查看源码：https://github.com/python/cpython/blob/3.6/Lib/socketserver.py
## socketserver模块简化了编写网络服务器的任务。
    class socketserver.TCPServer(server_address, RequestHandlerClass, bind_and_activate=True)
这使用的是在服务器和客户端之间提供连续数据流的TCP互联网协议。
如果 ind_and_activate=True 构造器就会自动地调用 server_bind() 和 server_activate() 
其他参数就会传递到 BaseServer 基本类中
 
    class socketserver.UDPServer(server_address, RequestHandlerClass, bind_and_activate=True)
——这使用的是在传输过程中数据包不按顺序到达或者可能会丢失的信息包数据报UDP协议，它的参数和TCPServer一样
 
    class socketserver.UnixStreamServer(server_address, RequestHandlerClass, bind_and_activate=True)
    class socketserver.UnixDatagramServer(server_address, RequestHandlerClass, bind_and_activate=True)
这些和 TCP 与 UDP 很像的类不是很常用，但是使用了 Unix domain sockets 。他们在非 Unix 平台上是不可用的。参数和 TCPServer是相同的。
 
 
这四个类请求过程都是同步的 ，每个请求在下一个请求开始之前结束。如果一个请求需要花很长的一段时间来完成，这些就变得不适用了，
因为这需要大量的计算，或者因为这需要返回大量的数据，客户端处理很慢。解决的方法就是创建一个分布式的进程或者线程来处理每一个请求 ， ForkingMixIn 和 ThreadMixIn 混合类能被用来支持异步行为。
 
创建一个服务器需要几个步骤。
1.创建一个请求处理类继承 BaseRequestHandler 类，然后重写 handle() 方法。handle() 方法将处理进来的请求。
2.你必须实例化其中一个服务器类，并向它传递服务端的  address 和请求处理类。推荐在使用客户端的时候使用 with statement。
3.调用服务器实例的 handle_request() 或者 server_forever() 方法来处理一个或者多个请求。
4.调用 server_close() 方法来关闭scoket （除非你使用了 with statement）
 
当从  ThreadingMixIn 继承了多线程的链接行为，你应该明确的表明当线程突然关闭的时候你想要你的这些线程怎么做。
ThreadingMixIn 类定义了一个属性 Daemo_threads 来表示是否服务器要等待线程终止。如果你想要线程是自治的，你就应该明确的设定这个属性标记，它默认是 False ，表明当所有的 ThreadMixIn 线程结束之后，python程序才会结束。
 
服务器类无论使用的是哪种网络协议，他们都有相同的外部方法和属性
## 21.21.Server 创建说明
在下面的继承图表中，一共有五个类，其中四个代表四种类型的同步服务器。
 
    +------------+
    | BaseServer |
    +------------+
          |
          v
    +-----------+        +------------------+
    | TCPServer |------->| UnixStreamServer |
    +-----------+        +------------------+
          |
          v
    +-----------+        +--------------------+
    | UDPServer |------->| UnixDatagramServer |
    +-----------+        +--------------------+
 
注意， UnixDatagramServer 源自于 UDPServer 而不是源自于 UnixStreamServer -- IP 和 Unix Stream 服务器的唯一不相同的就是地址簇，在两个Unix server之间简单重复的类。
 
    class socketserver.ForkingMixIn
    class socketserver.ThreadingMixIn
多进程和多线程版本的服务器可以通过这些混合类来创建。
例如， ThreadingUDPServer 可以像这样来创建：
    class ThreadingUDPServer(ThreadingMixIn, UDPServer):
    pass                                                                                                  
 
首先是混合类的创建，因为它重写了定义在 UDPServer中的一个方法。通过设置各种属性也能够改变后台服务器的行为机制。
 
ForkingMixIn 和一些以下提到的多进程的类仅仅在支持 fork() 的 POSIX 平台上才是可用的。

    class socketserver.ForkingTCPServer
    class socketserver.ForkingUDPServer
    class socketserver.ThreadingTCPServer
    class socketserver.ThreadingUDPServer
    
——这些类都是使用混合类预定义的
为了实现一个服务器，你必须从 BaseRequestHandler 继承一个类，并且重新定义它的 handle() 方法。通过将其中一种服务器类和一个请求处理类组合在一起就和一运行不同版本的服务器了。数据报和流服务的请求处理类必须是不同的。可以通过使用 handler 子类 StreamRequestHandle 或者 DatagramRequestHandler 来屏蔽这个区别。
 
当然，你仍然必须动动你的脑子！ 举个例子，如果一个服务器中有某种状态的记忆，但是因为所有的修改都存在于子进程中，他们永远无法触碰到最初存在于父进程传递给子进程的那个状态记忆，这是毫无意义的。在这种情况下，你就可以使用多线程的服务器，但是你得使用线程锁来保护共享数据的完整性。
 
另一方面，如果你想创建一个所有数据都是外部存储的（例如，在文件系统中）  HTTP 服务器，当用户接收他请求的数据非常慢，这就会使得这个请求花费的时间很长，这就会导致使用同步类实现的服务器变得就像个“聋子”。这时一个多进程或者多线程的服务器就会变得更加适合。
 
在某些情况下，同步地处理一部分请求，但是在一个创建的子进程里根据请求数据来完成处理比较合适。这就可以使用一个同步的服务器类然后在  handler 类的 handle() 方法中明确创建一个子进程 来实现。
 
在一个既不是多线程也不能使用 fork() （或者使用这些服务会付出昂贵的代价/不适合使用）的环境下，这里有另一种方法来 处理并发请求，就是维持一个明确的包含着部分完成的请求的表，然后使用 selectors (选择器)来决定下一个处理的请求（或者是否去处理一个新进来的请求）。这对于那种每一个客户端都有可能链接很长一段时间（多线程和子进程不能使用）的流服务器尤其重要。 详见 asyncore 另一种管理这种情况的方法。
 
 
## 21.21.2. Server Objects （服务器对象）
 
    class socketserver.BaseServer(server_address, RequestHandlerClass)
    
在这个模块中这是所有服务器类的超类。它定义了下面给出的程序接口( interface )，但是大多数的方法是没有实现的，这将由子类来实现。其中的两个参数分别存储在 server_address 和 RequestHandlerClass 属性中。
 
    fileno()
返回一个 表示服务器正在侦听的 socket 的 integer 类型的文件描述符。这个函数通常传递给选择器，允许在同一进程中监视多个服务器。
 
    handle_request()
处理一个单向的请求。这个函数将会依次调用下面这些方法：get_request(),verify_request(), process_request().如果用户在 handle 类中给出的 handle() 方法抛出了 exception ，那么服务器的handle_error() 方法就会被调用。 如果在一个规定时间 timeout 秒内，没有收到请求， handle_timeout() 将会被调用然后 handle_request() 将会返回。 

    serve_forever(poll_interval=0.5)
一直处理请求直到收到明确的 shutdown() 请求。每个 poll_interval 时间就轮询是否关机。忽略 timeout属性的约束。它也可以调用 service_actions() ，这个方法可以被子类或者混合类来提供特殊的服务。例如，ForkingMinIn 类使用 service_action() 来清除僵尸子进程。
在3.3版本中改变：加入了 service_action 来调用 serve_forever 方法。
 
    service_actions()
在 serve_forever() 循环中被调用。该方法可以在子类或者混合类中被重写，以便于提供特殊的服务，例如清理行为。
3.3版本新加入的方法。
 
    shutdown()
告诉 serve_forever() 当这个方法执行的时候就停止。
 
    server_close()
清除服务器。该方法可能会被覆盖。
 
    address_family
服务器的socket所属的协议簇
 
    RequestHandlerClass
用户提供的请求处理类。每一个请求都会创建一个这个类的示例。
 
    server_address
服务器所监听的地址。它的格式会因为不同的协议簇而不同。相关的详细信息，请参见 socket 模块的文档。对于互联网协议来说，server_address 是一个包含 地址的字符串和一个整数类型的端口号 组成的元组，例如： ('127.0.0.1', 80)
 
    socket
服务器将侦听传入请求的套接字对象。
 
服务器支持以下类型的变量：

    allow_reuse_address
是否允许服务器重用一个 address 。默认是 False ，可以在子类中对其进行设定。
 
    request_queue_size
请求队列的大小。当服务器花较长的时间在处理一个请求的时候，新进来的请求将被放入一个队列中，直到存储 request_queue_size 个请求。一旦这个队列满了以后，接下来来自客户端的请求就会返回一个 "Connection denied" 错误。它的默认值通常是 5 ，但是这可以在子类中进行重写。
 
    socket_type
服务器使用的套接字类型， socket.SOCK_STREAM 和 socket.SOCK_DGRAM 是两种常见的值。
 
    Timeout
等待时间，单位是 秒，如果不需要等待时间就设置为 None 。如果在这段时间内 handle_requests() 没有接收到请求， handle_timeout() 方法就会被调用。
 
有各种服务器的方法可以在基于基本类的子类中被重写，就像 TCPServer ，这些方法对于服务器对象的外部用户来说是没有用的。
 
    finish_request()
实际上通过实例化 RequestHandlerClass 和调用 handle() 方法来来处理请求。
 
    get_request()
必须接受来自 socket 的请求，然后返回一个包含了被用于和客户端通信的新的 socket 对象 和客户端的 address 的二元元组
 
    handle_error(request, client_address)
如果 RequestHandlerClass 实例的 handle() 方法抛出 exception 时这个方法就会被调用。默认的方法就是向标准错误流中打印错误消息。然后继续处理接下来的请求。
 
在 3.6 版本中修改： 现在只需要调用从 Exception 类中继承的异常。
 
    handle_timeout()
当 timeout 属性设置了值（不是 None）而且当经过了等待时间后没有请求发生，这时就会调用这个方法。对多进程的服务器来说默认动作就是收集任何已经推出的子进程的状态，当在多线程的服务器中就不起任何作用。
 
    process_request(request, client_address)
调用 finish_request() 来创建一个 RequestHandlerClass 的实例。 如果需要的话，这个函数能够创建一个新的进程或者线程来处理请求。 ForkingMixIn 和 ThreadingMixIn 类就是这样做的。
 
    server_activate()
被服务器的构造器调用来激活服务器。对于一个 TCP 服务器它的默认动作是调用 listen() 。可能被重写。
 
    server_bind()
被服务器的构造器调用用来将 socket 和 address 绑定在一起。可能被重写。
 
    verify_request(request, client_address)
一定会返回一个 Boolean 类型的值，如果是 True 这个请求就会被处理，如果是 False，这个请求就会被拒绝。这个函数可以被重写后用来实现对服务器的访问控制。 默认的实现总是返回 True 。
 
在3.6版本中修改：添加了对上下文管理器协议的支持。 退出上下文管理器一样调用 server_close() 。
 
## 21.21.3. Request Handler Objects （请求处理对象）
 
    class socketserver.BaseRequestHandler
这是所有请求处理对象的超类。它定义了一下一些接口。一个具体的请求处理的子类必须定义一个新的  handle() 方法，而且得重写其中所有的其他方法。一个为每一个请求量身定制的子类实例就创建成功了。
 
    setup()
在 handle() 方法之前调用，执行所有需要的初始化动作。默认没有实现任何东西。
 
    handle()
这个函数必须完成一个服务请求的所有动作。默认是不做任何动作的。它是可以使用实例的几个属性的，请求是可以以 self.request 的方式获得、客户端的 address 可以以 self.cilent_address  的方式获得，还可以使用 self.server 的形式获得服务器实例，这就以便于获得每台服务器的信息。
 
数据包服务和数据流服务的 self.request 的类型是不同的。对数据流服务， self.request 是一个socket对象；对于数据包服务， self.request 是一对字符串和socket 
 
    finish()
在 handle() 方法之后调用，用来执行任何需要的清理动作。默认是不会做任何动作的。 如果 setup() 抛出了一个人异常，这个函数就不会被调用。
 
    class socketserver.StreamRequestHandler
    class socketserver.DatagramRequestHandler
这些都是 baseRequestHandler 的子类，它们重写了其中的 setup() 和 finish() 方法，提供了 self.rfile 和 self.wfile 属性。这两个属性可以分别读取和写入，用来获取请求数据和返回数据给客户端。
 
两个类的 rfile 属性都支持io.BufferedIOBase可读接口，DatagramRequestHandler.wfile支持io.BufferedIOBase可写接口。
版本3.6中更改：StreamRequestHandler.wfile也支持io.BufferedIOBase可写接口
 
## 21.21.4. Examples（例子）
### 21.21.4.1. socketserver.TCPServer 例子
 
        服务端：

    import socketserver
    class MyTCPHandler(socketserver.BaseRequestHandler):
     """
       The request handler class for our server.
    It is instantiated once per connection to the server, and must
        override the handle() method to implement communication to the
        client.
        """
    def handle(self):
            # self.request is the TCP socket connected to the client
            self.data = self.request.recv(1024).strip()
            print("{} wrote:".format(self.client_address[0]))
            print(self.data)
            # just send back the same data, but upper-cased
            self.request.sendall(self.data.upper())
    if __name__ == "__main__":                                                                                                                        
        HOST, PORT = "localhost", 9999                                                                                                       
                                                                                                                                                                                  
    # Create the server, binding to localhost on port 9999                                                           
        with socketserver.TCPServer((HOST, PORT), MyTCPHandler) as server:                        
            # Activate the server; this will keep running until you                                        
            # interrupt the program with Ctrl-C                                                                                    
            server.serve_forever()                                                                                                                 
 
 另一种是用流的请求处理类（提供标准的文件接口来简化通信的类文件对象）：
 
    class MyTCPHandler(socketserver.StreamRequestHandler):
    def handle(self):
            # self.rfile is a file-like object created by the handler;
            # we can now use e.g. readline() instead of raw recv() calls
            self.data = self.rfile.readline().strip()
            print("{} wrote:".format(self.client_address[0]))
            print(self.data)
            # Likewise, self.wfile is a file-like object used to write back
            # to the client
            self.wfile.write(self.data.upper())
 
两个服务端的区别在于第二个处理程序中的readline（）调用将多次调用recv（），直到它遇到换行字符，而第一个处理程序中的单个recv（）调用将只返回从客户端发送的内容 sendall（）调用。
 
    客户端：
    import socket
    import sys
    HOST, PORT = "localhost", 9999
    data = " ".join(sys.argv[1:])
    # Create a socket (SOCK_STREAM means a TCP socket)
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
        # Connect to server and send data
        sock.connect((HOST, PORT))
        sock.sendall(bytes(data + "\n", "utf-8"))
    # Receive data from the server and shut down
        received = str(sock.recv(1024), "utf-8")
    print("Sent:     {}".format(data))
    print("Received: {}".format(received))
 
例子的输出应该是下面这个样子的：

    Server:
    $ python TCPServer.py     
    127.0.0.1 wrote:                
    b'hello world with TCP' 
    127.0.0.1 wrote:                
    b'python is nice'              
     
    Client:
    $ python TCPClient.py hello world with TCP  
    Sent:     hello world with TCP                            
    Received: HELLO WORLD WITH TCP                            
    $ python TCPClient.py python is nice               
    Sent:     python is nice                                          
    Received: PYTHON IS NICE                                          
 
### 21.21.4.2. socketserver.UDPServer Example

    服务端：
    import socketserver
    class MyUDPHandler(socketserver.BaseRequestHandler):
        """
        This class works similar to the TCP handler class, except that
        self.request consists of a pair of data and client socket, and since
        there is no connection the client address must be given explicitly
        when sending data back via sendto().
        """
    def handle(self):
            data = self.request[0].strip()
            socket = self.request[1]
            print("{} wrote:".format(self.client_address[0]))
            print(data)
            socket.sendto(data.upper(), self.client_address)
    if __name__ == "__main__":
        HOST, PORT = "localhost", 9999
        with socketserver.UDPServer((HOST, PORT), MyUDPHandler) as server:
            server.serve_forever()
 
    客户端：
     
    import socket
    import sys
    HOST, PORT = "localhost", 9999
    data = " ".join(sys.argv[1:])
    # SOCK_DGRAM is the socket type to use for UDP sockets
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    # As you can see, there is no connect() call; UDP has no connections.
    # Instead, data is directly sent to the recipient via sendto().
    sock.sendto(bytes(data + "\n", "utf-8"), (HOST, PORT))
    received = str(sock.recv(1024), "utf-8")
    print("Sent:     {}".format(data))
    print("Received: {}".format(received))
 
这个例子的输出和上面的 TCP 服务器的例子是一样的。
 
### 21.21.4.3. Asynchronous Mixins （异步混合类）
使用 ThreadingMixIn 和 ForkingMixIn 类创建一个异步工作的 handler。
 
    使用 ThreadingMixIn 类来实现的例子：
    import socket
    import threading
    import socketserver
    class ThreadedTCPRequestHandler(socketserver.BaseRequestHandler):
    def handle(self):
            data = str(self.request.recv(1024), 'ascii')
            cur_thread = threading.current_thread()
            response = bytes("{}: {}".format(cur_thread.name, data), 'ascii')
            self.request.sendall(response)
    class ThreadedTCPServer(socketserver.ThreadingMixIn, socketserver.TCPServer):
        pass
    def client(ip, port, message):
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
            sock.connect((ip, port))
            sock.sendall(bytes(message, 'ascii'))
            response = str(sock.recv(1024), 'ascii')
            print("Received: {}".format(response))
    if __name__ == "__main__":
        # Port 0 means to select an arbitrary unused port
        HOST, PORT = "localhost", 0
    server = ThreadedTCPServer((HOST, PORT), ThreadedTCPRequestHandler)
        with server:
            ip, port = server.server_address
    # Start a thread with the server -- that thread will then start one
            # more thread for each request
            server_thread = threading.Thread(target=server.serve_forever)
            # Exit the server thread when the main thread terminates
            server_thread.daemon = True
            server_thread.start()
            print("Server loop running in thread:", server_thread.name)
    client(ip, port, "Hello World 1")
            client(ip, port, "Hello World 2")
            client(ip, port, "Hello World 3")
    server.shutdown()
 
这个例子的输出应该是这样子的：

    $ python ThreadedTCPServer.py                       
    Server loop running in thread: Thread-1 
    Received: Thread-2: Hello World 1              
    Received: Thread-3: Hello World 2              
    Received: Thread-4: Hello World 3              
 
FrokingMixIn类的使用方式跟这个是一样的，除了服务器的每一个请求都产生一个新进程。仅仅在支持fork() 的 POSIX 平台上使用。
 
 
 
 
 
                      
 
         
 
 
