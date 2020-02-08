## Situation [1]

* [1.1] payment_method_enabled() throws false.
* [1.2] There are NOT assigned package.

Response: Do not allow to reach the form of publish of item (redirect).

## Situation [1.2]

* [1.1] payment_method_enabled() throws false.
* [1.2] There are assigned package, but: 

  * Defeated: Is sold out OR expired.

Response: Do not allow to reach the form of publish of item (redirect).

## Situation [2]

* payment_method_enabled() throws true.
* pay_per_post() throws false.
* [2.1] There are NOT package assigned.

Response: Do not allow to reach the form of publish of item (redirect).

## Situation [2.2]

* payment_method_enabled() throws true.
* pay_per_post() throws false.
* [2.2] There are assigned package, but:

  * Defeated: Is sold out OR expired.

Response: Do not allow to reach the form of publish of item (redirect).

## Situation [3]

* payment_method_enabled() throws true.
* pay_per_post() throws true.
* There are NOT assigned package.

Response: Allow publish (not redirect), the payment plugin will charge.

## Situation [3.2]

* payment_method_enabled() throws true.
* pay_per_post() throws true.
* There are assigned package, but:

  * Defeated: Is sold out OR expired.

Response: Allow publish (not redirect), the payment plugin will charge.

***

The functions [payment_method_enabled()](https://github.com/codexilab/osclass-packages/blob/a2157b64d90b0af01f25ba1c2e52844aa8a79571/packages/helpers/hPayment.php#L28) and [pay_per_post()](https://github.com/codexilab/osclass-packages/blob/a2157b64d90b0af01f25ba1c2e52844aa8a79571/packages/helpers/hPayment.php#L41) can be found in: [packages/helpers/hPayment.php](https://github.com/codexilab/osclass-packages/blob/master/packages/helpers/hPayment.php)