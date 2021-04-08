## Steps to configure site to site VPN tunnel 
1. Configure IKE proposal. Here you define encryption algorithms, hashes, and DH groups. You can have more than one proposals.
2. Configure IKE policy including the proposals from step 1. Please note there are default proposals and policy which can meet most needs.
3. 

## How to enable conditional ipsec/ike debug

```
debug crypto condition peer ipv4 18.224.78.10
debug crypto ikev2
debug crypto ikev2 error
debug crypto ipsec
debug crypto ipsec error
debug crypto ipsec message
debug crypto ipsec states
```