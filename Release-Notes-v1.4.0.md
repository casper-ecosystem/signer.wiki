# Signer v1.4.0
## Signing Messages
This release implements a new feature; leveraging some new methods in the `casper-js-sdk (^2.5.1)` you can now use your keys to sign over arbitrary string messages with the Signer. The messages will take the form:  
```
Casper Message:
Hello World!
```
(The 'Casper Message:' header is prefixed automatically by the SDK's methods).

![Sign Message Screen](https://user-images.githubusercontent.com/69711689/131138225-64a1791e-8b42-418b-a0e1-ba21727e6c12.png)

### Use Case
This feature could be prove useful in a scenario where 'Alice' provides 'Bob' with a public key.'Bob' wants to verify that 'Alice' has the corresponding secret key without 'Alice' actually sending him it. 'Bob' can send the Signer a request like this:
``` TypeScript
import { Signer, verifyMessageSignature, CLPublicKey } from 'casper-js-sdk';

...

const bobMessage = "Please sign this message, from Bob";

const signature = await Signer.signMessage(bobMessage, alicePublicKeyHex);

// Once the request for signature is approved in the Signer UI, 'Bob' can then check the signature:

const verified = verifyMessageSignature(CLPublicKey.fromHex(alicePublicKeyHex), bobMessage, signature);

if (verified) {
    // handle successful verification
} else {
    // handle failed verification
}
```
## Configurable Timeouts

We noted a lot of people asking to extend the idle timeout on the Signer. We have now implemented a configurable timeout that will default to 2 minutes for new vaults (it will remain at 1 minute for existing vaults unless you choose to change it). The options are 1, 2, 5 and 10 minutes. You can set the timeout from the menu in the top-right, screenshots below:
| New Menu Item | Timeout Page |
| :-----------: | :------------: |
| ![new menu](https://user-images.githubusercontent.com/69711689/131233950-4f0548f5-5cbc-49ed-8d9c-335fecf24ce2.png) | ![timeout menu](https://user-images.githubusercontent.com/69711689/131234067-b34312db-12ac-4f83-93fb-c856b65c10bb.png) |

### Integration with CasperStats.io :tada: 
link to it - small description

### Minor Changes
Tweaks to new vault screen ui

### Bug Fixes


### Known Issues