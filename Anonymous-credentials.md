# Anonymous credentials

## Introduction
In anonymous credentials schemes, the user gets a *certificate (also credential)* 
which contains sensitive data, for instance personal data (name, gender, 
nationality, age ... ). 

The idea is that she can use this certificate to
connect to various services. When connecting to a service, the user can 
choose which data from the certificate to reveal. For instance, some services 
may require only proof of possession of a certificate (e.g. certifying that 
user paid for a service), while others might require disclosure of some subset
of the data contained in the certificate.

With anonymous credentials, service providers cannot map/link the users even if
they combine their databases.
 
## Anonymous credentials use-cases
While anonymity is obviously a must in use-cases like _e-voting_, it might gradually become more
important in scenarios like: 

 * online subscriptions,
 * wearable healthcare (for example sending diabetes data to a research team),
 * vehicle communications (for example cars sending out data about traffic).