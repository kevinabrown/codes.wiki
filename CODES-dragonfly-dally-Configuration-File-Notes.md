**cn_vc_size** ; **local_vc_size** ; **global_vc_size**

* Unit: bytes
* Defaults
* * cn_vc_size: 1024
* * local_vc_size: 1024
* * global_vc_size: 2048

Size of the virtual channel buffers per output port, per QoS class. If the the port has multiple QoS classes and once VC per class, each class will be allocated a separate buffer of this size. For example, if `num_qos_levels = 4` and `local_vc_size = 1028`, the total buffer size on that local port is `4*1024 = 4096`.

If the class has multiple VCs (for deadlock prevention with adaptive routing etc.), each VC will have a separate buffer of size `*_vc_size`. So for the previously mentioned local port using 4 VCs for adaptive routing, the total VC buffer space for that port will be `4 * 4 * 1,024 = 16,384 bytes`.
