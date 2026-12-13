# roboshop-kubernetes-v1

Kubernetes manifests for the RoboShop services in `app-repos-v1`. Images come from the `docker-build` targets in each repo Makefile. Application settings, including passwords and the JWT secret, are stored in ConfigMaps.

```bash
kubectl apply -k manifests
kubectl get svc -n roboshop frontend
```

The frontend Service is a LoadBalancer on port 80. The other services are ClusterIP and use the hostnames the applications already expect (`user`, `catalogue`, `cart`, `shipping`, `payment`, `ratings`, `orders`, `notification`, `mysql`, `mongodb`, `redis`, `rabbitmq`).

The ratings image repository is `rating`. The Kubernetes Service name is `ratings`.

`BREVO_API_KEY` is empty, so notification logs a mock email until a key is set in `notification-config`. The frontend image does not read environment variables at runtime.