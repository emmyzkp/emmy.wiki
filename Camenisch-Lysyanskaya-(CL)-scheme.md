# A brief overview of the scheme

There are public parameters _Z_, _S_, _R<sub>1</sub>_, ... , _R<sub>l</sub>_.

1. Issuer (of a credential) computes _Q_ based on the public parameters, user attributes and random _v_:

    _Q = Z / (R<sub>1</sub><sup>attr<sub>1</sub></sup> * ... * R<sub>l</sub><sup>attr<sub>l</sub></sup> * S<sup>v</sup>)_
2. Issuer then chooses random prime _e_ (which is as public key in RSA algorithm), computes _d_ such that:
    
    _x<sup>(e*d)</sup> = x (mod n)_
3. Issuer then computes _A_ (as in RSA signature):

    _A = Q<sup>d</sup>_
4. The credential in the form of a triplet _(A, e, v)_ is then given to a user.
5. The organization that checks the validation of a user's credential checks whether:

    _A<sup>e</sup> = Q = Z / (R<sub>1</sub><sup>attr<sub>1</sub></sup> * ... * R<sub>l</sub><sup>attr<sub>l</sub></sup> * S<sup>v</sup>)_ 
6. If only a subset of attributes are revealed, zero-knowledge proof is applied - on the right side of the equation only a subset of attributes is known, thus the user needs to prove the knowledge of attributes such that the equation holds.
 
# Example usage
 
Let's say University issues a credential containing the following attributes: 
* name,
* gender,
* age,
* student status (undergraduate/graduate),

to each student.

University has its own key pair comprised of a public and secret key. It plays the role of an organization, meaning that when a student connects to the University, a new `Org` from `anauth/cl/org.go` is instantiated behind the scenes, responsible for issuing the credential.

## Setting up the server 
University needs to set up a server. To configure the server, it first needs to provide attribute specification for the anonymous credentials, i.e. which attributes it accepts, what are their types, and whether they are **known** (the server learns their values), **committed** (the server learns committments to their values), or **hidden** (the server learns nothing about their values at all).

The University sets up the attribute specification in a YAML file following the format below:
```yaml
attributes:
  name:
    type: "string"
  gender:
    type: "string"
  age:
    type: "int64"
  status:
    type: "string"
    known: "false" # is not known, but not hidden, i.e. it is committed
``` 
It puts this file into `~/.emmy/config.yml` and then runs the following command to generate its key pair:

```bash
$ emmy generate cl --known 3 --committed 1
``` 
Note that the values of `--known` and `--committed` must be aligned with the attribute specification above (we have 3 known attributes: _name_, _gender_ and _age_, and 1 committed attribute: _status_)

Then, the organization can start the server for management of anonymous credentials according to the CL scheme:
```bash
$ emmy server cl # other configuration options ommitted here, see 'emmy server --help'
``` 

## Setting up the client
In order to use anonymous credentials for authentication, each student needs to set up the client in order to communicate with university's server.
1. The student creates a client for connecting to the university's server.
    ```go
    // establish a secure gRPC connection to the server
    conn, err := anauth.GetConnection("uni.server.com",
        anauth.WithCACert(tlsCertBytes)
    ) 
    // handle error
    client := cl.NewClient(conn)
    ```
2. The student uses the client created in the previous step to retrieve public parameters of the scheme from the university. 
    ```go
    params, err := client.GetPublicParams() // contact university for public parameters
    // handle error

    pubKey := params.PubKey       // university's public key
    schemeParams := params.Config // configuration of anonymous credential scheme that needs to match between 
                                  // server and clients
    rawCred := params.RawCred     // contains structure of the anonymous credential   
    ```
2. The student derives her master secret key:
    ```go
    secret := pubKey.GenerateUserMasterSecret() // pubKey is University public key
    ```
3. The student fills in her data into the `rawCred` she obtained from the university's server. The raw credential is configured in a way that prevents the student from setting attributes unsupported by the university, or from setting values of unknown types for supported attributes (thus error handling must always be in place).
    ```go
     name, _ := rawCred.GetAttr("name") // handle error
     _ = name.UpdateValue("Jane")       // handle error
    
     gender, _ := rawCred.GetAttr("gender") // handle error
     _ = gender.UpdateValue("F")            // handle error

     age, _ := rawCred.GetAttr("age") // handle error
     _ = age.UpdateValue(50)          // handle error
	
     status, _ := rawCred.GetAttr("status")   // handle error
     _ = status.UpdateValue("graduated")      // handle error
	
    ```
4. The student creates a credential manager that will manage the anonymous credential.
    ```go
    credManager, _ := cl.NewCredManager(schemeParams, pubKey, secret, rc) // handle error
    ```
5. Finally, the student can now contact university's server to obtain the anonymous credential.
    ```go
    cred, _ := client.IssueCredential(credManager, regKey) // handle error
    ```
    Note that `regKey` stands for registration key. It is a piece of data given by the university to the student,
    that was generated with the sole purpose of allowing the student to obtain the credential.
6. The student can now use this credential to authenticate himself with the university's services asking for the values associated with specific attributes from the credential (for instance name and age). In general, he can use the same credential to authenticate with other organizations, for instance a shop offering discounts to students. In the second case the shop would run its own server and act as organization which accepts University credentials. A student in this case can reveal only the student status and  nothing else when buying in this shop.
    ```go
    revealedAttrs := []string{"name", "age"} // or "status" for authenticating with the shop, not university
    sessKey, _ := client.ProveCredential(credManager, cred, revealedAttrs)
    ```
    Note that `sessKey` stands for session key, and it may be used as a cookie by the apps integrating anonymous authentication schemes with emmy, as a means of signifying that the session was successfully authenticated.
