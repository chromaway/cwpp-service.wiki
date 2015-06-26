## Overview

Merchants want to avoid risks associated with maintaining a cryptocurrency wallet, and they want money to appear in their bank account as soon as possible. We can solve this by sending money directly to bank's wallet. Funds can be debited to merchant's account as soon as they receive enough blockchain confirmations.

This document explains how to implement it using [BIP32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki).

General algorithm is following:

1. Bank generates an unique BIP32 extended public key for each merchant who wishes to use Cuber auto-debit feature.
2. Bank provides this extended public key to the merchant. It might look like this: `xpub69H7F5d8KSRgmmdJg2KhpAK8SR3DjMwAdkxj3ZuxV27CprR9LgpeyGmXUbC6wb7ERfvrnKZjXoUmmDznezpbZb7ap6r1D3tgFxHmwMkQTPH`.
3. Merchant enters extended public key into his Cuber client software.
4. Client software keeps serial payment request counter, which is initialized to 0 at start.
5. Client software create an unique address for each payment using extended public key and counter.
6. This address is used in payment request, which is submitted to CWPP gateway.
7. Merchant's client software can check whether a payment is made using CWPP gateway API calls. (Alternatively, it can be done via any blockchain data service, such as chromanode.)
8. Bank will monitor merchants address chain for incoming payments and will debit the account once funds get the required number of confirmations.

## CWPP proxy gateway

An extended public key can be provided in CWPP proxy gateway configuration. In that case, it will automatically generate new addresses for payment requests. This enables simple integration with existing payment processing systems, no cryptography is required as it is already implemented in CWPP proxy gateway.

## Address generation on the bank's side

Bank should use the HD wallet master key to generate extended public key `N(m/iH/0)` for i-th merchants. It is important to keep track of index associated with each merchant.

## Address generation on the merchant's side

Having an extended public key, merchant's software will be able to generate public keys `N(m/iH/0/j)` to the algorithm described in BIP32. These keys can then converted to Bitcoin addresses.

Specifically, given extended public key `(K_par, c_par)` we can compute `CKDpub((K_par, c_par), j) → (Kj, cj)` to get generate j-th address from Kj. (Address is computed by hashing a public key and encoding the result using base58check.)

Implementations for Python, C++, Java, Objective-C, Ruby, Go, JavaScript, C#, PHP and Haskell are listed here:

https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#implementations
