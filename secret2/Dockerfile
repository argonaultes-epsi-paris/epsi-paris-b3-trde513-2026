FROM debian:latest


WORKDIR /tmp/
ENTRYPOINT [ "cat" ]

ADD secret.txt .
RUN apt update -y
CMD [ "/wrong/path/to/secret.txt" ]