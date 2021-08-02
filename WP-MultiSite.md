Matomo differentiates between two different multi site modes:

## Matomo is network enabled

In this mode, the tracking and access settings are managed in the network admin in one place and apply to all sites. An administrator of a site cannot view or change these settings.

The privacy settings have to be configured per site currently.

## Matomo is not network enabled
In this mode, the tracking and access settings are managed by each individual site. They cannot be managed in one central place for all sites. An administrator or any user with the "Matomo super user" role can change these settings.

## Managing many sites?
If someone is managing quite a few sites or has quite a bit of traffic then we recommend [installing Matomo On-Premise](https://matomo.org/docs/installation/) separately outside WordPress (it's free as well) and use it in combination with the WP-Matomo WordPress plugin. Matomo will then run a lot faster, Matomo can be put on a separate server if needed, and it allows making use of additional features such as Roll-Up Reporting.

If someone doesn't want all the hassle of maintaining a Matomo then we recommend [signing up for a free Matomo Cloud trial](https://matomo.org/start-free-analytics-trial/). We can migrate existing data onto Cloud for free. 