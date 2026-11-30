# image attributes
IMAGE_NAME = asseco-tech/python-dev-312
DOCKER_REGISTRY ?= ghcr.io
PYTHON_VERSION ?= 3.12
PYTHON_PATCH ?= 16
RELEASE_VERSION ?= 1
BUILD_NUMBER ?= 001
BUILD_DATE = $(shell date --iso-8601=seconds)
IMAGE_LATEST_TAG= p${PYTHON_PATCH}-v${RELEASE_VERSION}
IMAGE_TAG = p${PYTHON_PATCH}-v${RELEASE_VERSION}-b${BUILD_NUMBER}

# docker build opts
CACHE ?= ''
CACHE_FLAG = $(if $(CACHE),,--no-cache)


# Default target
all: help


help:
	@echo "Commands list: "
	@echo ""
	@echo " build    image build"
	@echo " clean    clean local builded images"
	@echo " push     image push to registry"
	@echo " pull     image pull from registry"
	@echo " info     print image parameters"
	@echo " inspect  print image objects info"
	@echo ""
	@echo "Available parameters:"
	@echo " CACHE=1        enable cache (default: disabled)"
	@echo " BUILD_NUMBER   build number (unique)"
	@echo " PYTHON_VERSION python minor version, e.g. 3.12"
	@echo " PYTHON_PATCH   python patch version, e.g. 16"


build:
	@echo "-- docker build ${IMAGE_NAME}:${IMAGE_TAG}"
	docker build -t ${IMAGE_NAME}:${IMAGE_TAG} \
	  --build-arg "PYTHON_VERSION=${PYTHON_VERSION}" \
	  --build-arg "PYTHON_PATCH=${PYTHON_PATCH}" \
	  --label "name=${IMAGE_NAME}" \
	  --label "org.opencontainers.image.title=${IMAGE_NAME}" \
	  --label "org.opencontainers.image.version=${IMAGE_TAG}" \
	  --label "org.opencontainers.image.created=${BUILD_DATE}" \
	   $(CACHE_FLAG) .
	docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:${IMAGE_LATEST_TAG}


clean:
	@docker rmi ${IMAGE_NAME}:${IMAGE_TAG} || echo
	@docker rmi ${IMAGE_NAME}:${IMAGE_LATEST_TAG} || echo


push:
	@echo "-- docker push ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
	docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
	docker push ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
	docker rmi ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
	docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_LATEST_TAG}
	docker push ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_LATEST_TAG}
	docker rmi ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_LATEST_TAG}


pull:
	@echo "pull ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_LATEST_TAG}"
	@docker pull ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_LATEST_TAG}


info:
	@echo "IMAGE_NAME: ${IMAGE_NAME}"
	@echo "IMAGE_TAG: ${IMAGE_TAG}"
	@echo "IMAGE_LATEST_TAG: ${IMAGE_LATEST_TAG}"
	@echo "PYTHON_VERSION: ${PYTHON_VERSION}"
	@echo "PYTHON_PATCH: ${PYTHON_PATCH}"
	@echo "CACHE_FLAG: $(CACHE_FLAG)"
	@echo
	@echo "LOCAL REPO IMAGES: "
	@docker images | grep ${IMAGE_NAME} | awk '{print $$1":"$$2}'


inspect:
	docker inspect ${IMAGE_NAME}:${IMAGE_LATEST_TAG}
