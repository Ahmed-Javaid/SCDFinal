PART 1 - DOCKER

docker compose up --build
Builds and starts all services

docker ps
Shows running containers

curl http://localhost:4000/health
Tests API Gateway

curl -X POST http://localhost:4000/auth/register -H "Content-Type: application/json" -d '{"email":"test@test.com","password":"pass123","role":"patient"}'
Registers a user

curl -X POST http://localhost:4000/auth/login -H "Content-Type: application/json" -d '{"email":"test@test.com"}'
Logs in and gets token

curl http://localhost:4000/doctors
Gets doctor list

curl http://localhost:4000/users
Gets patient list

curl -X POST http://localhost:4000/appointments -H "Content-Type: application/json" -d '{"userId":1,"doctorId":1,"date":"2026-01-15"}'
Creates appointment

docker compose logs notification-service
Shows notification logs

docker stats
Shows container resource usage

docker compose down
Stops all services

PART 2 - GITHUB ACTIONS

git add .
Stages files

git commit -m "Add Docker and CI/CD"
Commits changes

git push origin main
Pushes to GitHub and triggers workflow
