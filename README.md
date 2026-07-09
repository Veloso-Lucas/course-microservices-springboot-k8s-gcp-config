# Course Microservices Spring Boot K8s GCP Config

This repository contains the **centralized configuration files** used by the *Spring Cloud Config Server* in the microservices course project.

It is part of the [course-microservices-springboot-k8s-gcp](https://github.com/Veloso-Lucas/course-microservices-springboot-k8s-gcp) ecosystem and is responsible for storing externalized configuration for the microservices developed during the course.

## 💡 About
In a microservices architecture, each service may require different configuration values depending on the environment—such as **development**, **testing**, **staging**, or **production**.

This repository acts as the remote configuration source for *Spring Cloud Config Server*, allowing services to load their configuration from a single, centralized location.

## 🎯 Purpose
The main goal is to **separate application configuration from application code**. This approach provides several benefits:

*   **Environment Management:** Easily manage specific properties for different environments.
*   **Flexibility:** Update configurations without requiring a rebuild or changes to the service source code.
*   **Consistency:** Maintain configuration standards across multiple microservices.

## 🔗 Related Repository
*   [Main Course Project Repository](https://github.com/Veloso-Lucas/course-microservices-springboot-k8s-gcp)