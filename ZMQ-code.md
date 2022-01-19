You can find ZMQ related code for volttron at `volttron/volttron/platform`.

At `volttron/volttron`, `volttron/volttron`

```
./platform/vip/agent/subsystems/channel.py:65:    creator and can be used to send messages via the zmq.Socket interface.
./platform/vip/agent/subsystems/channel.py:142:    def create(self, peer, name=None) -> zmq.Socket:
./platform/vip/agent/core.py:764:                    sock = zmq.Socket(self.context, zmq.PAIR)
./platform/vip/agent/compat.py:88:        self.in_sock = zmq.Socket(self.core.context, zmq.PULL)
./platform/vip/agent/compat.py:89:        self.out_sock = zmq.Socket(self.core.context, zmq.XPUB)
./platform/vip/socket.py:217:        """Extended zmq.Socket.bind() to include options in the address."""
./platform/vip/socket.py:253:        """Extended zmq.Socket.connect() to include options in the address."""
./platform/vip/socket.py:294:    """Subclass of zmq.Socket to implement VIP protocol.
./platform/vip/socket.py:588:        """Extended zmq.Socket.bind() to include options in addr."""
./platform/vip/socket.py:594:        """Extended zmq.Socket.connect() to include options in addr."""
./platform/vip/zmq_connection.py:66:            self.socket = zmq.Socket()
./platform/vip/routingservice.py:182:        sock = zmq.Socket(zmq.Context(), zmq.DEALER)
./platform/vip/routingservice.py:221:        sock = zmq.Socket(zmq.Context(), zmq.DEALER)
./platform/vip/routingservice.py:394:        Send specified frames through the passed zmq.Socket.  The frames do not
./platform/vip/routingservice.py:398:        :param sock: zmq.Socket
./platform/vip/router.py:89:    _socket_class = zmq.Socket
./platform/auth.py:205:        self.zap_socket = zmq.Socket(zmq.Context.instance(), zmq.ROUTER)
./platform/messaging/socket.py:58:class Socket(zmq.Socket):
./platform/messaging/socket.py:64:        return zmq.Socket.__new__(cls, context, socket_type)
./platform/messaging/socket.py:74:    send_string.__doc__ = zmq.Socket.send_string.__doc__
```

```
./platform/vip/pubsubservice.py:46:import zmq
./platform/vip/__init__.py:52:import zmq as _zmq
./platform/vip/externalrpcservice.py:42:import zmq
./platform/vip/zmq_connection.py:39:import zmq
./platform/vip/routingservice.py:43:import zmq
./platform/vip/router.py:46:import zmq
./platform/main.py:67:import zmq
./platform/messaging/socket.py:45:import zmq
./platform/agent/base.py:47:import zmq
```