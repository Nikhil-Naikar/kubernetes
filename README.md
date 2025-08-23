# Learning about kubernetes

- minikube is  tool used to run an kubernetes in local machine for dev to performs test, practise....
  (master and worker processes run on same node, smaller size... can test apps on local machine)

- kubectl is a command line tool for kubernetes (can be used to perform actions on/communicate with API server on kubernetes

- pods is an abstraction layer on top on containers, everything in the pod share a network namespace, meaning containers running on the pods share a network namespace (they are like running on "same" local machine inside pod, localhost:1111 or localhost:2222

- each pod gets an IP, when pods dies and comes back - will get a new IP

- service has a permanent IP, internal is not exposed to public requests but external is (for db want internal, for app service want external)... external service exposes a IP adress:port.... if wanting to use domain name (text URL) use ingress


