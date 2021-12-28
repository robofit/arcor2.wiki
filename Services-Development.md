This page gives some basic information for developers intending to fix, improve or extend services. There are basically two types of services. Those providing WebSockets interface ([ARServer](/robofit/arcor2/tree/master/src/python/arcor2_arserver), [Execution](/robofit/arcor2/tree/master/src/python/arcor2_execution), [Logger](/robofit/arcor2/tree/master/src/python/arcor2_logger)) are based on `asyncio` and uses [websockets](/aaugustin/websockets) library along with a custom protocol featuring RPCs and events. Other services are Flask-based and provides REST API ([Build](/robofit/arcor2/tree/master/src/python/arcor2_build), [Calibration](/robofit/arcor2/tree/master/src/python/arcor2_calibration), [Dobot](/robofit/arcor2/tree/master/src/python/arcor2_dobot), [Execution REST Proxy](/robofit/arcor2/tree/master/src/python/arcor2_execution_rest_proxy), [Kinect Azure](/robofit/arcor2/tree/master/src/python/arcor2_kinect_azure)).

TBD: _data dir, debugging, arguments, etc.

## Websocket-based

### Protocol



## Flask (REST) ones
