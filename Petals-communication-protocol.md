# Petals communication protocol

This page is meant as a brief summary of client-server interactions in Petals during inference.

From the model point of view (e.g., LLaMA in [petals.models.llama](https://github.com/bigscience-workshop/petals/blob/main/src/petals/models/llama/model.py)), sending activations is done by means of the [RemoteSequential](https://github.com/bigscience-workshop/petals/blob/main/src/petals/client/remote_sequential.py#L20) class. 
This class sends inputs using [RemoteSequentialAutogradFunction](https://github.com/bigscience-workshop/petals/blob/main/src/petals/client/sequential_autograd.py#L223C7-L223C40), which handles forward and backward passes through the servers. 

In the context of the forward pass, the key method is `sequential_forward` (https://github.com/bigscience-workshop/petals/blob/main/src/petals/client/sequential_autograd.py#L26), which sends model inputs (a torch.Tensor) through a sequence of layers.
These functions use remote forward/backward calls to the server with `hivemind.compression.{serialize/deserialize}_torch_tensor` (https://github.com/learning-at-home/hivemind/blob/master/hivemind/compression/serialization.py#L30-L47). 

All intermediate messages between the server and the client use ExpertRequest and ExpertResponse Protobuf classes for communication: their schemas can be found in https://github.com/learning-at-home/hivemind/blob/master/hivemind/proto/runtime.proto#L12-L21