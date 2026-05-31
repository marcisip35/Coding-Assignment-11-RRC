#Coding Assignment 11
#Marc Isip
#isip_marc_coding_assignment_11

#Prerequisites
#Docker desktop is installed and running
#Git is installed

#Instructions
#1. Build Image
#Go to the root directory of the project where the file "Dockerfile" is locate and run
\`\`\`bash
docker build -t isip_marc_coding_assignment11 .
\`\`\`

#2. Run the container
\`\`\`bash
docker run -d -p 7775:3000 --name isip_marc_coding_assignment11 isip_marc_coding_assignment11
\`\`\`

#3. View React App
#Go to browser and go to url http://localhost:7775/