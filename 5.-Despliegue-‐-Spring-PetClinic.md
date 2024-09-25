![image](https://github.com/user-attachments/assets/045144e7-ccc1-450f-a35e-a9801f6582c0)

El despliegue de la aplicación Spring PetClinic utiliza una arquitectura de microservicios sobre **Azure Kubernetes Service (AKS)**, con un enfoque en la escalabilidad, seguridad y monitoreo.

### **1. Pipeline CI/CD**
- **GitHub Actions**: Automatiza la integración y despliegue continuo.
- **Docker Registry**: Las imágenes se almacenan y son extraídas por los nodos de Kubernetes para ejecutar los microservicios.

### **2. Arquitectura en Kubernetes**
- **Clúster AKS**: Hospeda los microservicios con escalado automático de Pods.
- **API Gateway**: Gestiona el tráfico entrante hacia los servicios.
- **Ingress Controller**: Administra el enrutamiento dentro del clúster.

### **3. Microservicios y Bases de Datos**
- **Servicios**: `Customer Service`, `Vet Service` y `Visit Service` gestionan las funciones clave de la aplicación.
- **Bases de Datos**: Cada servicio tiene su propia base (Customer_DB, Vets_DB, Visit_DB).

### **4. Seguridad**
- **Azure Active Directory**: Gestiona autenticación y acceso.
- **Secret Vault**: Almacena credenciales sensibles de forma segura.

### **5. Monitoreo y Trazabilidad**
- **Prometheus & Grafana**: Monitorean el estado y rendimiento del sistema.
- **Zipkin**: Proporciona trazabilidad distribuida para identificar problemas.

### **6. Conclusión**
Esta arquitectura aprovecha Kubernetes para escalabilidad, Prometheus para monitoreo y Azure AD para seguridad, garantizando un despliegue robusto y eficiente.