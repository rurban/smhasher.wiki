Some hash functions are labelled as **insecure**.

For the ones with a 0 verification value, the reason is that a new known hash value can be trivially created from the previous message by just appending the calculated hash to the message. Independent of any random seed. So collisions can be trivially created, typically with the hash value 0, the first hash table bucket.

Affected: 
* All crc* functions
* multiply_shift, pair_multiply_shift 
* poly_X_mersenne
* tabulation*

Symptom:
* Calulcate the Verification value: `SMHasher --verbose --test=VerifyAll`
  e.g. `build/SMHasher --verbose --test=VerifyAll`
  ```
  ...
        multiply_shift - Verification value 0x47C21D89 ....... SKIP (self- or unseeded)
   pair_multiply_shift - Verification value 0x82558D31 ....... SKIP (self- or unseeded)
  ```
