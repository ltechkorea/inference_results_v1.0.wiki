## Test System 추가

테스트 GPU 초기 세팅방법. [adding-a-new-system] 를 참조하였습니다.


- [system_list.py] 의 27줄에 아래와 같이 architecture를 추가합니다.
```
# add arhitecture
Volta="Volta"
```
- [system_list.py] 의 266줄 KnownSystems에 아래와 코드를 추가합니다.
```
V100S_PCIE_32GB = SystemClass("V100S-PCIE-32GB", ["Tesla V100S-PCIE-32GB"], ["1DF6"], Architecture.Volta, [1, 4, 8])
# <system_id> = SystemClass(<system_id>, [<list of names reported by nvidia-smi>], [<known PCI IDs of this system>], Architecture.<architecture>, [list of known supported gpu counts>])
```
- [config.json] 의 system_id를 변경합니다.
```
{
    "V100S-PCIE-32GBx8": {
        "config_ver": {
            "triton": {
                "server_target_qps": 24000,
                "use_graphs": false,
                "use_triton": true
            }
        },
        "deque_timeout_usec": 2000,
        "gpu_batch_size": 64,
        "gpu_copy_streams": 4,
        "gpu_inference_streams": 3,
        "server_target_qps": 26000,
        "use_cuda_thread_per_device": true,
        "use_graphs": true
    },
    "benchmark": "resnet50",
    "default": {
        "active_sms": 100,
        "input_dtype": "int16",
        "input_format": "linear",
        "map_path": "data_maps/imagenet/val_map.txt",
        "precision": "int16",
        "tensor_path": "${PREPROCESSED_DATA_DIR}/imagenet/ResNet50/int8_linear",
        "use_deque_limit": true
    },
    "scenario": "Server"
}
```



***
[adding-a-new-system]: https://github.com/ltechkorea/inference_results_v1.0/blob/ltech/closed/NVIDIA/performance_tuning_guide.md#adding-a-new-
system "adding a new system"
[system_list.py]: https://github.com/ltechkorea/inference_results_v1.0/blob/ltech/closed/NVIDIA/code/common/system_list.py "system list"
[config.json]: https://github.com/ltechkorea/inference_results_v1.0/blob/ltech/closed/NVIDIA/configs/resnet50/Server/config.json "config.json"