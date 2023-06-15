The project consists of 2 main deployments and 2 services.
- The Database (MySQL)
- The Application

A **H**orizontal **P**od **A**utoscalar **(HPA)** was added to the application to autoscale the replica count depending on the CPU utilization at a threshold of 60%

to run the app enter the following line:
```bash
$ helm install goapp ./goapp
```

You can check the status of all of the components using this command:
```bash
$ kubectl get all
```
![kubectl](https://github.com/omarmoo5/GoDockerApp/blob/doc/doc/kubectl.png)