FROM gcc:latest
WORKDIR /app
COPY . .
RUN gcc -o tcp_server tcp_server.c
EXPOSE 5000
CMD ["./tcp_server"]
