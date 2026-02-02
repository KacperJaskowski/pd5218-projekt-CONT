# Raport z projektu
Projekt to dwa kontenery: FastQC (analiza) i Nginx (wyświetlanie). Działają jako automatyczna linia produkcyjna.

## Workflow
1. Kontener fastqc pobiera plik z folderu input, analizuje go i wyniki wrzuca do wolumenu (wspólnego dysku w Dockerze).
2. Po analizie kontener wyłącza się, żeby oszczędzić zasoby komputera
3. Kontener nginx działa cały czas. Jest podpięty do tego samego wolumenu, widzi wyniki i wystawia je jako stronę WWW.
## Opis plików w projekcie
*Dockerfile* 
* Tworzy obraz dla FastQC od zera na czystym ubuntu.
* Instaluje Java'e w wersji -headless (bez interfejsu graficznego)
  * FastQC wymaga jej do działania
* FastQC jest instalowany do /usr/local/bin, żeby mógł działąć jak koomenda systemowa.
* Ustawiane są zmienne środowiskowe (ENV), a instrukcja ENTRYPOINT definiuje główną aplikację kontenera
Jeśli kontener zostanie uruchomiony bez parametrów, CMD wyświetli pomoc (--help)

*docker-compose.yml* 
* Ten plik definiuje usługi, sieci i wolumeny.
* FastQC: Buduje się z Dockerfile. Bierze pliki z ./input i zapisuje wynik w wolumenie fastqc_results.
* Nginx: Pobiera gotowy obraz latest. Podpina ten sam wolumen fastqc_results, żeby widzieć raporty.

*nginx.conf*
* Definiuje jak ma wyświetlać stronę.
* Serwer: Nasłuchuje na porcie 80 (wewnątrz kontenera).
* Index: Wskazuje konkretny plik .html jako stronę główną. Bez tego po wejściu na localhost:8080 pojawia się błąd 403 Forbidden albo listę plików zamiast raportu.

*Katalog input*
* Przechowuje surowe pliki .fastq lub .fastq.gz, które są montowane w kontenerze FastQC

## Analiza kodu
*Dockerfile*
```
FROM ubuntu:22.04

# Aktualizuje system i instaluje wymagane pakiety:
RUN apt-get update && apt-get install -y \
    openjdk-11-jre-headless unzip perl wget && \
    # Pobiera FastQC ze strony źródłowej
    wget https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.12.1.zip && \
    # Rozpakowuje pobrane archiwum
    unzip fastqc_v0.12.1.zip && \
    # Nadaje uprawnienia do wykonywania pliku binarnego
    chmod +x FastQC/fastqc && \
    # Przenosi folder do lokalizacji systemowej
    mv FastQC /usr/local/ && \
    # Tworzy link symboliczny
    ln -s /usr/local/FastQC/fastqc /usr/local/bin/fastqc && \
    # Sprząta śmieci po instalacji, aby obraz był mniejszy
    apt-get clean && rm -rf /var/lib/apt/lists/* fastqc_v0.12.1.zip

# Ustawia zmienne środowiskowe, aby system wiedział gdzie jest Java i biblioteki FastQC
ENV JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
ENV PATH=$JAVA_HOME/bin:$PATH
ENV CLASSPATH=/usr/local/FastQC:/usr/local/FastQC/htsjdk.jar:/usr/local/FastQC/jbzip2-0.9.jar:/usr/local/FastQC/cisd-jhdf5.jar

ENTRYPOINT ["fastqc"]
CMD ["--help"]
```
*docker-compose.yml*
```
version: '3.8'

services:
  # Serwis 1: Worker obliczeniowy (FastQC)
  fastqc:
    build:
      context: .
      dockerfile: Dockerfile  # Buduje obraz z pliku Dockerfile
    container_name: fastqc_container
    volumes:
      # Wolumen współdzielony: tu FastQC zapisze wyniki, a Nginx je odczyta
      - fastqc_results:/results
      # Mapowanie danych wejściowych (:ro - tylko odczyt)
      - ./input:/input:ro
    networks:
      - fastqc_network
    environment:
      # Ponowne przekazanie zmiennych środowiskowych (zabezpieczenie jakby Dockerfile był uszkodzony)
      JAVA_HOME: /usr/lib/jvm/java-11-openjdk-amd64
      CLASSPATH: /usr/local/FastQC:/usr/local/FastQC/htsjdk.jar:/usr/local/FastQC/jbzip2-0.9.jar:/usr/local/FastQC/cisd-jhdf5.jar
    # Nadpisuje domyślne CMD - bierze ten konkretny plik i zapisuje do w /results
    command: /input/SRR8786200_1.fastq.gz -o /results

  #Serwis 2: Serwer nginx
  nginx:
    image: nginx:latest       # Pobieramy gotowy, najnowszy obraz Nginx
    container_name: nginx_container
    volumes:
      # Wolumen do odczytu
      - fastqc_results:/usr/share/nginx/html:ro
      # Podmienia domyślną konfigurację Nginxa na naszą własną
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    ports:
      - "8080:80"             # Port 80 kontenera jest dostępny jako 8080 na komputerze
    networks:
      - fastqc_network
    depends_on:
      - fastqc                # Porządkuje start

# Definicja wolumenu 
volumes:
  fastqc_results:

# Definicja sieci (żeby kontenery się widziały)
networks:
  fastqc_network:
```

*Nginx*
```
server {
    # Serwer nasłuchuje na porcie 80 wewnątrz kontenera
    listen 80;
    server_name localhost;

    # Wskazuje katalog główny serwera 
    root /usr/share/nginx/html;

    # Ustawia konkretny raport jako stronę startową.
    index SRR8786200_1_fastqc.html;

    # Standardowa obsługa błędów (jeśli pliku nie ma, zwróć 404)
    location / {
        try_files $uri $uri/ =404;
    }
}
```
