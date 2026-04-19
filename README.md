# MSport Virtual Football Bot

## Overview
This repository contains the code for the MSport Virtual Football Bot, designed to provide engaging football-related interactions.

## Prerequisites
- **Git**: Make sure you have Git installed on your system.
- **Node.js**: You will need Node.js to run the bot. It can be downloaded from [nodejs.org](https://nodejs.org/).
- **Heroku CLI**: Install the Heroku CLI from [Heroku CLI Installation](https://devcenter.heroku.com/articles/heroku-cli).

## Setup Instructions
1. **Clone the Repository**
   ```bash
   git clone https://github.com/tewiahonumah0-spec/msport-virtual-football-bot.git
   cd msport-virtual-football-bot
   ```

2. **Install Dependencies**
   Run the following command to install the required packages:
   ```bash
   npm install
   ```

3. **Configuration**
   - Create a `.env` file in the root directory of the project and add your environment variables. For example:
     ```bash
     TOKEN=your_bot_token
     ```

## Deployment Instructions for Heroku Free Tier
1. **Login to Heroku**
   ```bash
   heroku login
   ```

2. **Create a New Heroku App**
   ```bash
   heroku create your-app-name
   ```

3. **Add the Heroku Remote**
   If the app was created in a different directory, you can add the remote manually:
   ```bash
   heroku git:remote -a your-app-name
   ```

4. **Deploy Your Code**
   Use Git to push your code to Heroku:
   ```bash
   git push heroku main
   ```

5. **Set Your Config Vars on Heroku**  
   On the Heroku dashboard or using the Heroku CLI, set your environment variables:
   ```bash
   heroku config:set TOKEN=your_bot_token
   ```

6. **Scale Your Bot**  
   Make sure to scale your bot to run:
   ```bash
   heroku ps:scale web=1
   ```

7. **Open Your Heroku App**
   You can open the deployed app using the following command:
   ```bash
   heroku open
   ```

## Conclusion
Your MSport Virtual Football Bot should now be running on Heroku. Check the logs if you encounter any issues:
```bash
heroku logs --tail
```