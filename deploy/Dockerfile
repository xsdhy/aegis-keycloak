# Stage 1: Build the optimized Keycloak server with custom providers
FROM quay.io/keycloak/keycloak:26.3.2 AS builder

# --- 关键修改 ---
# 在执行 build 命令之前，必须先将 providers 复制到容器中。
# 这样 Keycloak 的构建过程才能发现并集成这些 SPI。
# COPY ../providers/ /opt/keycloak/providers/

# 设置构建时所需的环境变量
ENV KC_DB=postgres

# 执行构建命令。此时，构建过程会包含 /opt/keycloak/providers/ 中的自定义 SPI。
RUN /opt/keycloak/bin/kc.sh build


# Stage 2: Create the final, lean production image
FROM quay.io/keycloak/keycloak:26.3.2

# 1. 从 builder 阶段复制已经优化好的、包含 SPI 的服务器文件
COPY --from=builder /opt/keycloak/lib/quarkus/ /opt/keycloak/lib/quarkus/

# 2. 将自定义主题复制到最终镜像中
# COPY ../themes/ /opt/keycloak/themes/

# 3. 将 Provider 的 JAR 文件本身也复制到最终镜像中，因为运行时需要它们
# COPY ../providers/ /opt/keycloak/providers/


ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]