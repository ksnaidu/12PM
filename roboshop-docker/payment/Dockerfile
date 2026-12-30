# Stage 1: Build
FROM python:3.9.23-alpine3.2 AS builder

WORKDIR /build

# Install build dependencies
RUN apk add --no-cache python3-dev build-base linux-headers pcre-dev

COPY requirements.txt .

RUN pip3 install --no-cache-dir --prefix=/install -r requirements.txt


# Stage 2: Final image
FROM python:3.9.23-alpine3.22

EXPOSE 8080

WORKDIR /opt/server

# Install runtime dependencies only
RUN apk add --no-cache pcre

# Create application user
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop

# Copy installed Python packages
COPY --from=builder /install /usr/local

# Copy application files
COPY --chown=roboshop:roboshop payment.ini .
COPY --chown=roboshop:roboshop *.py .

# Run application as non-root user
USER roboshop

CMD ["uwsgi", "--ini", "payment.ini"]







# FROM python:3.9
# EXPOSE 8080
# WORKDIR /opt/server
# COPY requirements.txt .
# COPY *.py .
# COPY  payment.ini .
# RUN pip3 install -r requirements.txt
# CMD ["uwsgi", "--ini", "payment.ini"]