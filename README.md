# Openpay Java SDK

![Openpay Java](https://www.openpay.mx/img/github/java.jpg)

Java client for Openpay services.

This SDK provides clients for Openpay merchant and group operations, including charges, customers, cards, payouts,
subscriptions, Checkout and Open Checkout configurations. Available payment methods and currencies depend on the country
and merchant configuration.

## Installation

The version in this checkout is `1.9.18-SNAPSHOT`, as declared in [pom.xml](pom.xml). To use this development version,
install it in your local Maven repository first:

```sh
mvn -DskipTests install
```

Then add the following dependency to your application’s `pom.xml`:

```xml
<dependency>
    <groupId>mx.openpay</groupId>
    <artifactId>openpay-api-client</artifactId>
    <version>1.9.18-SNAPSHOT</version>
</dependency>
```

For a published release, replace the snapshot version with the release available in your Maven repository. The snapshot
above is a development version.

## Compatibility

The Maven compiler targets Java 8 (`source` and `target` are `1.8`). Building requires a JDK and Maven. The SDK also
includes an `OpenpayServiceException` JSON adapter for Java 17 and later. The `verify` phase still configures Animal
Sniffer with a Java 6 API signature; this does not change the Java 8 bytecode target.

## Examples

The examples use the following imports and assume that `privateKey`, `merchantId`, and any referenced resource IDs come
from your sandbox configuration. Run API calls inside a method that handles or declares `OpenpayServiceException` and
`ServiceUnavailableException`.

```java
import java.math.BigDecimal;
import java.util.List;
import mx.openpay.client.*;
import mx.openpay.client.core.OpenpayAPI;
import mx.openpay.client.core.groups.OpenpayGroupAPI;
import mx.openpay.client.core.requests.transactions.*;
import mx.openpay.client.enums.*;
import mx.openpay.client.exceptions.OpenpayServiceException;
import mx.openpay.client.exceptions.ServiceUnavailableException;
import mx.openpay.client.utils.SearchCheckoutParams;
import mx.openpay.client.utils.SearchOpenCheckoutParams;
```

### Starting the API

```java
String baseUrl = "https://sandbox-api.openpay.mx";
String publicIp = "138.84.62.109"; // Customer IP address
OpenpayAPI api = new OpenpayAPI(baseUrl, privateKey, merchantId, publicIp);
```

The public IP is optional. Use the three-argument constructor when you do not supply it:

```java
OpenpayAPI api = new OpenpayAPI(baseUrl, privateKey, merchantId);
```

Use the sandbox base URL for the country of your merchant. Supply credentials through your application configuration.

### Creating a customer

```java
Address address = new Address()
        .line1("Calle Morelos #12 - 11")
        .line2("Colonia Centro")             // Optional
        .line3("Cuauhtémoc")                 // Optional
        .city("Distrito Federal")
        .postalCode("12345")
        .state("Querétaro")
        .countryCode("MX");                  // ISO 3166-1 two-letter code

Customer customer = api.customers().create(new Customer()
        .name("John")
        .lastName("Doe")
        .email("johndoe@example.com")
        .phoneNumber("554-170-3567")
        .address(address));
```

### Charging

Charging a credit card:

```java
Card card = new Card()
        .cardNumber("5555555555554444")          // No dashes or spaces
        .holderName("Juan Pérez Núñez")
        .cvv2("422")
        .expirationMonth(9)
        .expirationYear(30);

Charge charge = api.charges().create(customer.getId(), new CreateCardChargeParams()
        .description("Service charge")
        .amount(new BigDecimal("200.00"))       // Amount is in MXN
        .orderId("Charge0001")                  // Optional transaction identifier
        .card(card));
```

Refunding a card charge:

```java
Charge refundedCharge = api.charges().refund(customer.getId(), new RefundParams()
        .chargeId(charge.getId()));
```

Create a charge to be paid by bank transfer:

```java
Charge charge = api.charges().create(customer.getId(), new CreateBankChargeParams()
        .description("Service charge")
        .amount(new BigDecimal("100.00"))
        .orderId("Charge0002"));
```

### Card charge options

Use `cardId(...)` to charge a registered card or token through `source_id`. Additional options include device session
tracking, 3D Secure, redirect URLs, authorization without immediate capture, card points, deferred payments, metadata,
`originChannel(...)` and `productType(...)`.

```java
Charge authorized = api.charges().create(customer.getId(), new CreateCardChargeParams()
        .cardId(cardId)
        .amount(new BigDecimal("200.00"))
        .currency("MXN")
        .description("Service authorization")
        .deviceSessionId(deviceSessionId)
        .capture(false));

Charge captured = api.charges().confirmCapture(customer.getId(), new ConfirmCaptureParams()
        .chargeId(authorized.getId())
        .amount(new BigDecimal("200.00")));
```

For a partial refund, pass `amount(...)` to `RefundParams`; omit it to request a full refund:

```java
Charge partialRefund = api.charges().refund(customer.getId(), new RefundParams()
        .chargeId(captured.getId())
        .amount(new BigDecimal("50.00"))
        .description("Partial service refund"));
```

### QR charges

`CreateQrChargeParams` sets `method` to `qr` automatically. Submit it with `createCharge(...)`, which accepts a generic
request builder. This example uses a Colombia sandbox merchant:

```java
OpenpayAPI colombiaApi = new OpenpayAPI(colombiaSandboxUrl, privateKey, merchantId);
CreateQrChargeParams qrParams = new CreateQrChargeParams()
        .amount(new BigDecimal("11900.00"))
        .iva("1900.00")
        .currency("COP")
        .description("QR payment")
        .orderId("QR0001")
        .customer(new Customer().name("John").email("johndoe@example.com"));

Charge qrCharge = colombiaApi.charges().createCharge(qrParams);
PaymentMethod paymentMethod = qrCharge.getPaymentMethod();
if (paymentMethod != null) {
    String qrBase64 = paymentMethod.getBarcodeBase64();
    String qrType = paymentMethod.getQrType();
}
```

The response maps `payment_method.barcode_base64` and `payment_method.qr_type` to these getters when returned by the
API. The builder also supports `originChannel(String)`, `productType(String)` and `dueDate(Date)`. The `iva` parameter
is a `String`.

### Tax breakdown

Card charges and Checkout requests support a `Taxes` object with monetary amounts expressed as `BigDecimal`:

```java
Taxes taxes = new Taxes()
        .baseAmount(new BigDecimal("10000.00"))
        .ivaAmount(new BigDecimal("1900.00"))
        .consumptionTaxAmount(BigDecimal.ZERO)
        .airportTax(BigDecimal.ZERO);

CreateCardChargeParams taxedCardParams = new CreateCardChargeParams()
        .cardId(cardId)
        .amount(new BigDecimal("11900.00"))
        .currency("COP")
        .description("Service with tax breakdown")
        .taxes(taxes);
Charge taxedCharge = colombiaApi.charges().create(taxedCardParams);
```

The JSON fields are `base_amount`, `iva_amount`, `consumption_tax_amount` and `airport_tax`. Send the applicable
breakdown for your country and merchant; the SDK serializes the supplied values without calculating taxes. The separate
`iva(String)` parameter is also available on card charge, QR and Checkout builders.

### Checkout

Create a payment link at merchant level, or pass a customer ID as the first argument to `createCheckout(customerId,
params)`:

```java
CreateCheckoutParams checkoutParams = new CreateCheckoutParams()
        .amount(new BigDecimal("11900.00"))
        .currency("COP")
        .description("Checkout with taxes")
        .orderId("Checkout0001")
        .customer(new Customer().name("John").email("johndoe@example.com"))
        .redirectUrl("https://example.com/payment-result")
        .sendEmail(false)
        .taxes(taxes)
        .tip(true);

Checkout checkout = colombiaApi.checkouts().createCheckout(checkoutParams);
String paymentLink = checkout.getCheckoutLink();
Checkout checkoutDetails = colombiaApi.checkouts()
        .getCheckoutByCheckoutIdOrOrderId(checkout.getId());

List<CheckoutResponse> checkouts = colombiaApi.checkouts().getCheckoutsByMerchant(
        merchantId, SearchCheckoutParams.search().limit(10).offset(0));
```

`tip(Boolean)` indicates whether the checkout includes a tip; it is a flag, not a monetary amount. Both `Checkout` and
`CheckoutResponse` expose `getTaxes()` and `getTip()` through `BaseCheckout`. Other request options include
`expirationDate(String)`, `redirectStorePayment(Boolean)` and `planIdPublic(String)`.

Checkout searches also support `startDate(Date)`, `endDate(Date)` and `nameOrLastName(String)`.

### Open Checkout configurations

`api.openCheckout()` creates, updates, retrieves and deletes Open Checkout configurations. Use
`CreateOpenCheckoutParams` with the inherited `with(...)` method, as in the integration examples:

```java
CreateOpenCheckoutParams configurationParams = new CreateOpenCheckoutParams();
configurationParams.with("name", "Service payment");
configurationParams.with("amount", new BigDecimal("200.00"));
configurationParams.with("currency", "MXN");
configurationParams.with("description", "Service checkout configuration");
configurationParams.with("redirect_url", "https://example.com/payment-result");
configurationParams.with("open_amount", false);

OpenCheckoutConfigurationResponse configuration = api.openCheckout()
        .createOpenCheckout(configurationParams);
String configurationLink = configuration.getOpenCheckoutConfigurationLink();

configurationParams.with("id", configuration.getId());
configurationParams.with("description", "Updated service description");
OpenCheckoutConfigurationResponse updatedConfiguration = api.openCheckout()
        .updateOpenCheckout(configurationParams);

OpenCheckoutConfigurationResponse configurationDetails = api.openCheckout()
        .getConfigurationsById(merchantId, configuration.getId());
OpenCheckoutConfigurationSearchResponse configurations = api.openCheckout()
        .getConfigurationsByMerchant(merchantId,
                SearchOpenCheckoutParams.search().name("Service").limit(10).offset(0));
List<OpenCheckoutConfigurationResponseLight> configurationNames = api.openCheckout()
        .getConfigurationsLight(merchantId);
```

To delete a configuration, call `api.openCheckout().deleteOpencheckout(merchantId, configurationId)`. Search filters
also include `startDate(Date)` and `endDate(Date)`. Use the merchant ID configured in the API client for these
operations.

### Group operations

`OpenpayGroupAPI` works with customers shared by merchants in a group. It supports constructors with and without the
customer IP address:

```java
OpenpayGroupAPI groupApi = new OpenpayGroupAPI(baseUrl, groupPrivateKey, groupId);
// Alternatively: new OpenpayGroupAPI(baseUrl, groupPrivateKey, groupId, publicIp)

Customer groupCustomer = groupApi.groupCustomers().create(new Customer()
        .name("John")
        .lastName("Doe")
        .email("johndoe@example.com"));

Charge groupCharge = groupApi.groupCharges().create(merchantId, groupCustomer.getId(),
        new CreateCardChargeParams()
                .cardId(groupCardId)
                .amount(new BigDecimal("200.00"))
                .description("Group customer charge"));
```

Use `groupCustomers()` for customer creation, lookup, listing, updates and deletion; `groupCards()` for customer cards;
`groupCharges()` for card charges and refunds; and `groupSubscriptions()` for subscription creation and deletion. Charge
and subscription operations receive the destination merchant ID separately from the group ID used in the constructor.

### Payout

Currently, payouts are only allowed to accounts in Mexico.

Bank payout:

```java
BankAccount bankAccount = new BankAccount()
        .clabe("032180000118359719")            // CLABE
        .holderName("Juan Pérez")
        .alias("Juan's deposit account");       // Optional

Payout payout = api.payouts().create(customer.getId(), new CreateBankPayoutParams()
        .bankAccount(bankAccount)
        .amount(new BigDecimal("150.00"))
        .description("Payment to Juan")
        .orderId("Payout00001"));               // Optional transaction identifier
```

Debit card payout:

```java
Card card = new Card()
        .cardNumber("4111111111111111")         // No dashes or spaces
        .holderName("Juan Pérez Núñez")
        .bankCode("012");

Payout payout = api.payouts().create(customer.getId(), new CreateCardPayoutParams()
        .card(card)
        .amount(new BigDecimal("150.00"))
        .description("Payment to Juan")
        .orderId("Payout00002"));               // Optional transaction identifier
```

### Subscriptions

Subscriptions allow you to make recurring charges to your customers. First, define a subscription plan:

```java
Plan plan = api.plans().create(new Plan()
        .name("Premium Subscriptions")
        .amount(new BigDecimal("1200.00"))       // Amount is in MXN
        .repeatEvery(1, PlanRepeatUnit.MONTH)
        .retryTimes(100)
        .statusAfterRetry(PlanStatusAfterRetry.UNPAID));
```

After creating a plan, you can subscribe customers to it:

```java
Card card = new Card()
        .cardNumber("5555555555554444")
        .holderName("Juan Pérez Núñez")
        .cvv2("422")
        .expirationMonth(9)
        .expirationYear(30);

Subscription subscription = api.subscriptions().create(customer.getId(), new Subscription()
        .planId(plan.getId())
        .card(card));      // Use .cardId(cardId) instead of .card(card) for a registered card.
```

To cancel the subscription at the end of the current period, you can update its `cancelAtPeriodEnd` property to `true`:

```java
subscription.setCancelAtPeriodEnd(true);
api.subscriptions().update(subscription);
```

You can also cancel the subscription immediately:

```java
api.subscriptions().delete(customer.getId(), subscription.getId());
```

## Additional operations

The merchant client also exposes `bankAccounts()`, `transfers()`, `fees()`, `merchant()`, `paymentsPlans()`,
`webhooks()`, `bines()`, `openpayFees()` and `transactionsPayout()`. These cover bank accounts, customer transfers,
fees, merchant details, payment plans, webhook management, BIN lookup and transaction reports. `orders()` is deprecated.

## Error handling

API methods declare `OpenpayServiceException` for API errors and `ServiceUnavailableException` for communication
failures. `OpenpayServiceException` exposes `getHttpCode()`, `getErrorCode()`, `getDescription()` and `getRequestId()`
for diagnostics.

## Development

Tests live in `src/test/java` and `src/test/integration`; Maven adds both to its test sources. Some integration tests
call the sandbox and require configured test credentials. To run only the tests for the recent request builders and
models without sandbox requests:

```sh
mvn -Dtest=CreateQrChargeParamsTest,CreateCheckoutParamsTest,TaxesTest,OpenpayGroupAPIConstructorTest test
```
