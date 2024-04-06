```bash

#!/bin/bash

# Replace this with the path to your Git repository
cd ....

while true; do
  git add .
  echo "Enter the commit message:"
  read -t 600 commit_message
  if [ $? -ne 0 ]; then
    commit_message="Automatic commit"
  fi
  git commit -m "$commit_message"
  git push
  sleep 3600  # Sleep for an hour 
done

```