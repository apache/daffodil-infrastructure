# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

FROM docker.io/library/ubuntu:22.04

RUN \
  apt-get update && \
  apt-get install -qy \
    diffutils \
    lftp \
    gpg \
    osslsigncode \
    python3-pefile \
    rpm \
    wget

RUN \
  wget https://downloads.apache.org/daffodil/KEYS && \
  gpg --import KEYS && \
  rpm --import KEYS

# SecureTrust CA root: lftp 4.9.2 validates the full chain that
# repository.apache.org sends, including SecureTrust which Ubuntu no longer
# supports
COPY src/securetrust.crt /usr/local/share/ca-certificates/securetrust.crt
RUN update-ca-certificates

# Install and set the entrypoint
COPY src/check-release.sh /usr/bin/daffodil-check-release
ENTRYPOINT ["/usr/bin/daffodil-check-release"]
