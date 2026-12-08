# Sử dụng base image Debian chính thức hỗ trợ jemalloc tối ưu bộ nhớ
FROM fluent/fluentd:v1.19.3-debian-2.2

USER root
# Pin gem elasticsearch 8.x để tương thích với Elasticsearch 8.15.0, cài plugin và chuẩn bị thư mục buffer
RUN gem install elasticsearch -v "~> 8.15" elastic-transport -v "~> 8.0" fluent-plugin-elasticsearch --no-document \
    && mkdir -p /fluentd/buffer \
    && chown -R fluent:fluent /fluentd
USER fluent

EXPOSE 24224 24224/udp