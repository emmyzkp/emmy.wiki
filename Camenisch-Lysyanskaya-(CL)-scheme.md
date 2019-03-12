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

First, a student needs to create a master secret key:

```
masterSecret := pubKey.GenerateUserMasterSecret() // pubKey is University public key
```

Now let's say variables `name`, `gender`, `age`, `studentStatus` contain big integer (`*big.Int`) representations for name, gender,
age, studentStatus (different types of attributes will be supported in the future - string, date, enum). 
A student now creates `CredentialManager` which will interact with `Org` to obtain a credential (see test code 
in `client/cl_test.go`):

```
knownAttrs := []*big.Int{name, gender, age, studentStatus}
committedAttrs := []*big.Int{}
hiddenAttrs := []*big.Int{}
credManager, err := cl.NewCredManager(params, pubKey, masterSecret, knownAttrs, committedAttrs,
    hiddenAttrs)
```

Note that `committedAttrs` and `hiddentAttrs` are empty - these are needed for attributes for which the organization
should know only commitments or nothing at all.

Now a student instantiates a communication client:

```
client, err := NewCLClient(testGrpcClientConn)
```

Student now asks for credential:

```
cred, err := client.IssueCredential(credManager)
```

Now a student has a credential which can be used to connect to other organizations or to prove them some claims. For 
example there might be a shop which has a special discount for graduate students. The shop should run its own emmy
server and act as organization which accepts University credentials. A student can reveal only the student status and 
nothing else when buying in this shop. After `client` (connection to the shop server) and `credManager` are created:

```
revealedKnownAttrsIndices := []int{3} // reveal only the fourth attribute (student status)
revealedCommitmentsOfAttrsIndices := []int{}

proved, err := client.ProveCredential(credManager, cred, knownAttrs, revealedKnownAttrsIndices,
    revealedCommitmentsOfAttrsIndices)
```
