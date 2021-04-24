Source: https://www.ssh.com/academy/ssh/tunneling/example

### Example

```bash
ssh -L 127.0.0.1:80:intra.example.com:80 gw.example.com
```


### K8s port forwarding

```bash
k port-forward <pod-name> <external port>:<pod container port>
```