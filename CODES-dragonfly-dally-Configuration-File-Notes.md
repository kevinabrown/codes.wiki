**cn_vc_size** ; **local_vc_size** ; **global_vc_size**

* Unit: bytes
* Defaults
* * cn_vc_size: 1024
* * local_vc_size: 1024
* * global_vc_size: 2048

Size of the virtual channel buffers per output port, per QoS class. If the the port has multiple QoS classes, each class will be allocated a separate buffer of this size. For example, if `num_qos_levels = 4` and `local_vc_size = 1028`, the total buffer size on that local port is `4*1024 = 4096`.

This buffer is split across the individual virtual channels on the port. If each class has 4 virtual channels (for deadlock prevention with adaptive routing etc.), the size of each virtual will be `vc_size/num_vcs`. So for the previously mentioned local port using 4 VCs for adaptive routing, each virtual channel will have `1024/4 = 256 bytes`.
