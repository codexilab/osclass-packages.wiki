## Situation [1]

* [1.1] payment_method_enabled() throws false.
* [1.2] There are NOT assigned package.

Response: Do not allow to reach the form of publish of item (redirect).

## Situation [1.2]

* [1.1] payment_method_enabled() throws false.
* [1.2] There are assigned package, but: 

  * Sold out OR Timed out.

Response: Do not allow to reach the form of publish of item (redirect).

## Situation [2]

* payment_method_enabled() throws true.
* pay_per_post() throws false.

Response: Do not allow to reach the form of publish of item (redirect).

## Situation [2.2]

* payment_method_enabled() throws true.
* pay_per_post() throws false.
* [2.2] There are assigned package, but:

  * Sold out OR Timed out.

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

  * Sold out OR Timed out.

Response: Allow publish (not redirect), the payment plugin will charge.

***

The functions payment_method_enabled() and pay_per_post() can be found in `packages/helpers/hPayment.php`