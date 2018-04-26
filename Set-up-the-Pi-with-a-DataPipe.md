Checkout this repo.

Navigate to `code/datapipe` run the `BuildForLinux.bat` or run this command.

`dotnet  publish -r linux-arm -c Release --force -o "../linuxDeploy"` 

update or create an `appsettings.json` with the correct server locations in the `linuxDeploy` directory.

```json
{
  "RabbitHostName": "localhost",
  "RabbitUsername": "rabbitmq",
  "RabbitPassword": "rabbitmq",
  "SqliteLocation": "mongoose.db"
}
```

Copy this folder onto the target pi. The guide is here   `https://github.com/fo-am/mongoose-2000/wiki/Raspberry-Pi-Remote-Access`

Ensure there is a cron job to run the DataPipe every 2 or 5 minutes.
