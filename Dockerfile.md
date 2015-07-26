Dockerfile

    FROM ubuntu:14.04
    MAINTAINER Seonghwan Lee <lethee@gmail.com>
    
    RUN apt-get update
    RUN apt-get install -y git curl
    RUN apt-get install -y ruby-dev make libxml2-dev asciidoctor
    RUN gem install bundler
    
    RUN git clone https://github.com/lethee/progit2-ko-1.git -b build --depth 1 /progit2-ko
    WORKDIR /progit2-ko
    
    RUN bundler install
    RUN mkdir /host
    
    RUN apt-get install -y python
    
    CMD git pull && \
    bundle exec rake book:build && \
    python -m SimpleHTTPServer
    
    # docker run -d -p 8000:8000 progit2-build-docker

Command

    docker build -t progit2-build-docker . && docker run -i -p 8000:8000 progit2-build-docker