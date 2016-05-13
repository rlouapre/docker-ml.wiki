```yml
# MarkLogic Image for Camel Project
xquerrail-ml8:
 image: "rlouapre/centos6-ml:8-latest"
 container_name: "xquerrail-ml8-latest"
 hostname: "xquerrail-ml8"
 ports:
  - "8000:8000"
  - "8001:8001"
  - "8002:8002"
  - "9305:9305"
  - "9306:9306"
```

Run: docker-compose up -d