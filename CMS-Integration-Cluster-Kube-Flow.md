```
export KUBECONFIG=<path to config with tokens> 
kubectl get pods # Show all running pods in the cluster 
kubectl exec -it probes-probes-6b67c7867-mbgdj    -- bash # Move into the probe pod 
jobber list # List active processes running with jobber 
jobber cat <probe> # Look at the location of a specific probe 
jobber test <probe path> # Run one loop of the probe 
```

All of this can be done with different pods as well - basically just the demons 