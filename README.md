# website

docker build -t innova-website .

docker run -d -p 8080:80 --name innova-website innova-website
