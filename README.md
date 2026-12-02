# @zerpto/sdk@1.0.0

A TypeScript SDK client for the api.zerpto.com API.

## Usage

First, install the SDK from npm.

```bash
npm install @zerpto/sdk --save
```

Next, try it out.


```ts
import {
  Configuration,
  APIApi,
} from '@zerpto/sdk';
import type { ChangeApiPlanRequest } from '@zerpto/sdk';

async function example() {
  console.log("🚀 Testing @zerpto/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: ApiKeyAuth
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: UserJWT
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new APIApi(config);

  const body = {
    // ApiPlanChangeInput
    apiPlanChangeInput: ...,
    // string | Unique key (e.g. a UUID). Retrying with the same key returns the original result instead of creating a duplicate. Keys are kept for 24 hours. (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies ChangeApiPlanRequest;

  try {
    const data = await api.changeApiPlan(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```


## Documentation

### API Endpoints

All URIs are relative to *https://api.zerpto.com*

| Class | Method | HTTP request | Description
| ----- | ------ | ------------ | -------------
*APIApi* | [**changeApiPlan**](docs/APIApi.md#changeapiplan) | **POST** /v1/billing/api-plan | Change API plan
*APIApi* | [**getBillingUsage**](docs/APIApi.md#getbillingusage) | **GET** /v1/billing/usage | Usage for the current period
*APIApi* | [**getUsageAlerts**](docs/APIApi.md#getusagealerts) | **GET** /v1/billing/usage-alerts | Get usage alert settings
*APIApi* | [**listApiPlans**](docs/APIApi.md#listapiplans) | **GET** /v1/billing/api-plans | List API quota plans
*APIApi* | [**listBillingUsageHistory**](docs/APIApi.md#listbillingusagehistory) | **GET** /v1/billing/usage/history | Past usage periods
*APIApi* | [**updateUsageAlerts**](docs/APIApi.md#updateusagealerts) | **PATCH** /v1/billing/usage-alerts | Update usage alert settings
*APIKeysApi* | [**createApiKey**](docs/APIKeysApi.md#createapikey) | **POST** /v1/iam/api-keys | Create API key
*APIKeysApi* | [**getUsage**](docs/APIKeysApi.md#getusage) | **GET** /v1/usage | Usage and rate-limit status
*APIKeysApi* | [**listApiKeys**](docs/APIKeysApi.md#listapikeys) | **GET** /v1/iam/api-keys | List API keys (masked)
*APIKeysApi* | [**revokeApiKey**](docs/APIKeysApi.md#revokeapikey) | **DELETE** /v1/iam/api-keys/{id} | Revoke API key
*APIKeysApi* | [**rotateApiKey**](docs/APIKeysApi.md#rotateapikey) | **POST** /v1/iam/api-keys/{id}/rotate | Rotate API key
*AccountsApi* | [**archiveAccount**](docs/AccountsApi.md#archiveaccount) | **DELETE** /v1/accounting/accounts/{id} | Archive an account
*AccountsApi* | [**createAccount**](docs/AccountsApi.md#createaccount) | **POST** /v1/accounting/accounts | Create account
*AccountsApi* | [**getAccount**](docs/AccountsApi.md#getaccount) | **GET** /v1/accounting/accounts/{id} | Get an account
*AccountsApi* | [**listAccounts**](docs/AccountsApi.md#listaccounts) | **GET** /v1/accounting/accounts | List accounts
*AccountsApi* | [**updateAccount**](docs/AccountsApi.md#updateaccount) | **PATCH** /v1/accounting/accounts/{id} | Update an account
*AdjustmentsApi* | [**createStockAdjustment**](docs/AdjustmentsApi.md#createstockadjustment) | **POST** /v1/inventory/adjustments | Create a stock adjustment
*AdjustmentsApi* | [**listStockAdjustments**](docs/AdjustmentsApi.md#liststockadjustments) | **GET** /v1/inventory/adjustments | List stock adjustments
*AdjustmentsApi* | [**postStockAdjustment**](docs/AdjustmentsApi.md#poststockadjustment) | **POST** /v1/inventory/adjustments/{id}/confirm | Post a stock adjustment
*ApprovalsApi* | [**approveApproval**](docs/ApprovalsApi.md#approveapproval) | **POST** /v1/iam/approvals/{id}/approve | Approve
*ApprovalsApi* | [**createApprovalRule**](docs/ApprovalsApi.md#createapprovalrule) | **POST** /v1/iam/approval-rules | Create approval rule
*ApprovalsApi* | [**deleteApprovalRule**](docs/ApprovalsApi.md#deleteapprovalrule) | **DELETE** /v1/iam/approval-rules/{id} | Remove approval rule
*ApprovalsApi* | [**getApprovalRule**](docs/ApprovalsApi.md#getapprovalrule) | **GET** /v1/iam/approval-rules/{id} | Get approval rule
*ApprovalsApi* | [**listApprovalRules**](docs/ApprovalsApi.md#listapprovalrules) | **GET** /v1/iam/approval-rules | List approval rules
*ApprovalsApi* | [**listApprovals**](docs/ApprovalsApi.md#listapprovals) | **GET** /v1/iam/approvals | List approval requests
*ApprovalsApi* | [**rejectApproval**](docs/ApprovalsApi.md#rejectapproval) | **POST** /v1/iam/approvals/{id}/reject | Reject
*ApprovalsApi* | [**updateApprovalRule**](docs/ApprovalsApi.md#updateapprovalrule) | **PATCH** /v1/iam/approval-rules/{id} | Update approval rule
*AssetsApi* | [**createAsset**](docs/AssetsApi.md#createasset) | **POST** /v1/accounting/assets | Register an asset
*AssetsApi* | [**createAssetFromBill**](docs/AssetsApi.md#createassetfrombill) | **POST** /v1/accounting/assets/from-bill | Register asset from a bill
*AssetsApi* | [**disposeAsset**](docs/AssetsApi.md#disposeasset) | **POST** /v1/accounting/assets/{id}/dispose | Dispose or sell an asset
*AssetsApi* | [**getAsset**](docs/AssetsApi.md#getasset) | **GET** /v1/accounting/assets/{id} | Get asset
*AssetsApi* | [**listAssets**](docs/AssetsApi.md#listassets) | **GET** /v1/accounting/assets | List assets
*AssetsApi* | [**updateAsset**](docs/AssetsApi.md#updateasset) | **PATCH** /v1/accounting/assets/{id} | Update asset
*AuthenticationApi* | [**acceptInvite**](docs/AuthenticationApi.md#acceptinvite) | **POST** /v1/auth/accept-invite | Accept invite, create account
*AuthenticationApi* | [**acceptInviteExisting**](docs/AuthenticationApi.md#acceptinviteexisting) | **POST** /v1/auth/accept-invite/existing | Join a tenant from an invite
*AuthenticationApi* | [**changePassword**](docs/AuthenticationApi.md#changepassword) | **PUT** /v1/auth/password | Change your password
*AuthenticationApi* | [**getMe**](docs/AuthenticationApi.md#getme) | **GET** /v1/auth/me | Current user and permissions
*AuthenticationApi* | [**googleSignIn**](docs/AuthenticationApi.md#googlesignin) | **POST** /v1/auth/google | Sign in with Google
*AuthenticationApi* | [**login**](docs/AuthenticationApi.md#login) | **POST** /v1/auth/sign-in | Log in with email, password
*AuthenticationApi* | [**logout**](docs/AuthenticationApi.md#logout) | **DELETE** /v1/auth/sign-out | Log out of the session
*AuthenticationApi* | [**refreshToken**](docs/AuthenticationApi.md#refreshtoken) | **POST** /v1/auth/refresh | Refresh the access token
*AuthenticationApi* | [**register**](docs/AuthenticationApi.md#register) | **POST** /v1/auth/sign-up | Register a new account
*AuthenticationApi* | [**sendPhoneCode**](docs/AuthenticationApi.md#sendphonecode) | **POST** /v1/auth/phone/code | Send a phone code
*AuthenticationApi* | [**switchTenant**](docs/AuthenticationApi.md#switchtenant) | **POST** /v1/auth/switch-tenant | Switch the active tenant
*AuthenticationApi* | [**verifyEmail**](docs/AuthenticationApi.md#verifyemail) | **POST** /v1/auth/verify-email | Confirm an email address
*AuthenticationApi* | [**verifyPhoneCode**](docs/AuthenticationApi.md#verifyphonecode) | **POST** /v1/auth/phone/verify | Verify a phone code
*BankReconciliationApi* | [**completeBankReconciliation**](docs/BankReconciliationApi.md#completebankreconciliation) | **POST** /v1/bank/reconciliations/{id}/complete | Complete a reconciliation
*BankReconciliationApi* | [**createBankReconciliation**](docs/BankReconciliationApi.md#createbankreconciliation) | **POST** /v1/bank/reconciliations | Start a reconciliation
*BankReconciliationApi* | [**listBankReconciliations**](docs/BankReconciliationApi.md#listbankreconciliations) | **GET** /v1/bank/reconciliations | List reconciliations
*BillingApi* | [**addSeats**](docs/BillingApi.md#addseats) | **POST** /v1/billing/seat-additions | Add seats now
*BillingApi* | [**cancelSubscription**](docs/BillingApi.md#cancelsubscription) | **DELETE** /v1/billing/subscription | Cancel at period end
*BillingApi* | [**createCheckout**](docs/BillingApi.md#createcheckout) | **POST** /v1/billing/checkout | Pay an invoice on Xendit
*BillingApi* | [**createCreditRefund**](docs/BillingApi.md#createcreditrefund) | **POST** /v1/billing/credit/refunds | Refund the credit
*BillingApi* | [**createCreditTopUp**](docs/BillingApi.md#createcredittopup) | **POST** /v1/billing/credit/top-ups | Top up the credit
*BillingApi* | [**createSubscription**](docs/BillingApi.md#createsubscription) | **POST** /v1/billing/subscription | Subscribe with seats
*BillingApi* | [**deletePaymentMethod**](docs/BillingApi.md#deletepaymentmethod) | **DELETE** /v1/billing/payment-methods/{id} | Remove a saved method
*BillingApi* | [**getBillingInvoice**](docs/BillingApi.md#getbillinginvoice) | **GET** /v1/billing/invoices/{id} | Get subscription invoice
*BillingApi* | [**getCreditBalance**](docs/BillingApi.md#getcreditbalance) | **GET** /v1/billing/credit | Get the credit balance
*BillingApi* | [**getSubscription**](docs/BillingApi.md#getsubscription) | **GET** /v1/billing/subscription | Get seats and billing status
*BillingApi* | [**listBillingInvoices**](docs/BillingApi.md#listbillinginvoices) | **GET** /v1/billing/invoices | List subscription invoices
*BillingApi* | [**listBillingPayments**](docs/BillingApi.md#listbillingpayments) | **GET** /v1/billing/payments | List payment history
*BillingApi* | [**listCreditEntries**](docs/BillingApi.md#listcreditentries) | **GET** /v1/billing/credit/ledger | List credit movements
*BillingApi* | [**listCreditRefunds**](docs/BillingApi.md#listcreditrefunds) | **GET** /v1/billing/credit/refunds | List credit refunds
*BillingApi* | [**listPaymentMethods**](docs/BillingApi.md#listpaymentmethods) | **GET** /v1/billing/payment-methods | List saved payment methods
*BillingApi* | [**startTrial**](docs/BillingApi.md#starttrial) | **POST** /v1/billing/trial | Start the free trial
*BillingApi* | [**updateSubscription**](docs/BillingApi.md#updatesubscription) | **PATCH** /v1/billing/subscription | Schedule fewer seats
*CashAccountApi* | [**createCashAccount**](docs/CashAccountApi.md#createcashaccount) | **POST** /v1/cash/accounts | Create cash account
*CashAccountApi* | [**getCashAccount**](docs/CashAccountApi.md#getcashaccount) | **GET** /v1/cash/accounts/{id} | Get cash account
*CashAccountApi* | [**listCashAccounts**](docs/CashAccountApi.md#listcashaccounts) | **GET** /v1/cash/accounts | List cash accounts
*CashAccountApi* | [**updateCashAccount**](docs/CashAccountApi.md#updatecashaccount) | **PATCH** /v1/cash/accounts/{id} | Update cash account
*CashTransferApi* | [**cancelCashTransfer**](docs/CashTransferApi.md#cancelcashtransfer) | **POST** /v1/cash/transfers/{id}/cancel | Cancel cash transfer
*CashTransferApi* | [**createCashTransfer**](docs/CashTransferApi.md#createcashtransfer) | **POST** /v1/cash/transfers | Record a cash transfer
*CashTransferApi* | [**getCashTransfer**](docs/CashTransferApi.md#getcashtransfer) | **GET** /v1/cash/transfers/{id} | Get cash transfer
*CashTransferApi* | [**listCashTransfers**](docs/CashTransferApi.md#listcashtransfers) | **GET** /v1/cash/transfers | List cash transfers
*CashTransferApi* | [**postCashTransfer**](docs/CashTransferApi.md#postcashtransfer) | **POST** /v1/cash/transfers/{id}/confirm | Post cash transfer to the GL
*CashTransferApi* | [**updateCashTransfer**](docs/CashTransferApi.md#updatecashtransfer) | **PATCH** /v1/cash/transfers/{id} | Update cash transfer
*CashTransferApi* | [**uploadCashTransferAttachment**](docs/CashTransferApi.md#uploadcashtransferattachment) | **POST** /v1/cash/transfers/{id}/attachment | Upload transfer proof
*CashTransferApi* | [**voidCashTransfer**](docs/CashTransferApi.md#voidcashtransfer) | **POST** /v1/cash/transfers/{id}/void | Void a cash transfer
*CategoriesApi* | [**createAssetCategory**](docs/CategoriesApi.md#createassetcategory) | **POST** /v1/accounting/assets/categories | Create asset category
*CategoriesApi* | [**getAssetCategory**](docs/CategoriesApi.md#getassetcategory) | **GET** /v1/accounting/assets/categories/{id} | Get asset category
*CategoriesApi* | [**listAssetCategories**](docs/CategoriesApi.md#listassetcategories) | **GET** /v1/accounting/assets/categories | List asset categories
*CategoriesApi* | [**updateAssetCategory**](docs/CategoriesApi.md#updateassetcategory) | **PATCH** /v1/accounting/assets/categories/{id} | Update asset category
*CreditCardApi* | [**createCreditCard**](docs/CreditCardApi.md#createcreditcard) | **POST** /v1/accounting/credit-cards | Register credit card
*CreditCardApi* | [**getCreditCard**](docs/CreditCardApi.md#getcreditcard) | **GET** /v1/accounting/credit-cards/{id} | Get credit card
*CreditCardApi* | [**listCreditCards**](docs/CreditCardApi.md#listcreditcards) | **GET** /v1/accounting/credit-cards | List credit cards
*CreditCardApi* | [**updateCreditCard**](docs/CreditCardApi.md#updatecreditcard) | **PATCH** /v1/accounting/credit-cards/{id} | Update credit card
*CreditCardPaymentApi* | [**cancelCreditCardPayment**](docs/CreditCardPaymentApi.md#cancelcreditcardpayment) | **POST** /v1/accounting/credit-cards/payments/{id}/cancel | Cancel card payment
*CreditCardPaymentApi* | [**createCreditCardPayment**](docs/CreditCardPaymentApi.md#createcreditcardpayment) | **POST** /v1/accounting/credit-cards/payments | Record a card payment
*CreditCardPaymentApi* | [**getCreditCardPayment**](docs/CreditCardPaymentApi.md#getcreditcardpayment) | **GET** /v1/accounting/credit-cards/payments/{id} | Get credit card payment
*CreditCardPaymentApi* | [**listCreditCardPayments**](docs/CreditCardPaymentApi.md#listcreditcardpayments) | **GET** /v1/accounting/credit-cards/payments | List credit card payments
*CreditCardPaymentApi* | [**postCreditCardPayment**](docs/CreditCardPaymentApi.md#postcreditcardpayment) | **POST** /v1/accounting/credit-cards/payments/{id}/confirm | Post card payment to the GL
*CreditCardPaymentApi* | [**updateCreditCardPayment**](docs/CreditCardPaymentApi.md#updatecreditcardpayment) | **PATCH** /v1/accounting/credit-cards/payments/{id} | Update credit card payment
*CreditCardPaymentApi* | [**voidCreditCardPayment**](docs/CreditCardPaymentApi.md#voidcreditcardpayment) | **POST** /v1/accounting/credit-cards/payments/{id}/void | Void card payment
*CreditNotesApi* | [**allocateApCreditNote**](docs/CreditNotesApi.md#allocateapcreditnote) | **POST** /v1/ap/credit-notes/{id}/allocations | Apply a credit note to bills
*CreditNotesApi* | [**createApCreditNote**](docs/CreditNotesApi.md#createapcreditnote) | **POST** /v1/ap/credit-notes | Create credit note
*CreditNotesApi* | [**getApCreditNote**](docs/CreditNotesApi.md#getapcreditnote) | **GET** /v1/ap/credit-notes/{id} | Get credit note
*CreditNotesApi* | [**listApCreditNotes**](docs/CreditNotesApi.md#listapcreditnotes) | **GET** /v1/ap/credit-notes | List credit notes
*CreditNotesApi* | [**postApCreditNote**](docs/CreditNotesApi.md#postapcreditnote) | **POST** /v1/ap/credit-notes/{id}/confirm | Post credit note to the GL
*CreditNotesApi* | [**refundApCreditNote**](docs/CreditNotesApi.md#refundapcreditnote) | **POST** /v1/ap/credit-notes/{id}/refunds | Record a vendor refund
*CreditNotesApi* | [**removeApCreditNoteAllocation**](docs/CreditNotesApi.md#removeapcreditnoteallocation) | **DELETE** /v1/ap/credit-notes/{id}/allocations/{invoice_id} | Remove a credit allocation
*CreditNotesApi* | [**updateApCreditNote**](docs/CreditNotesApi.md#updateapcreditnote) | **PATCH** /v1/ap/credit-notes/{id} | Update credit note
*CreditNotesApi* | [**voidApCreditNote**](docs/CreditNotesApi.md#voidapcreditnote) | **POST** /v1/ap/credit-notes/{id}/void | Void credit note
*CustomerInvoiceApi* | [**createArInvoice**](docs/CustomerInvoiceApi.md#createarinvoice) | **POST** /v1/ar/invoices | Create invoice
*CustomerInvoiceApi* | [**getArInvoice**](docs/CustomerInvoiceApi.md#getarinvoice) | **GET** /v1/ar/invoices/{id} | Get invoice
*CustomerInvoiceApi* | [**listArInvoices**](docs/CustomerInvoiceApi.md#listarinvoices) | **GET** /v1/ar/invoices | List invoices
*CustomerInvoiceApi* | [**postArInvoice**](docs/CustomerInvoiceApi.md#postarinvoice) | **POST** /v1/ar/invoices/{id}/confirm | Post invoice to the GL
*CustomerInvoiceApi* | [**updateArInvoice**](docs/CustomerInvoiceApi.md#updatearinvoice) | **PATCH** /v1/ar/invoices/{id} | Update invoice
*CustomerInvoiceApi* | [**voidArInvoice**](docs/CustomerInvoiceApi.md#voidarinvoice) | **POST** /v1/ar/invoices/{id}/void | Void invoice
*CustomerPaymentApi* | [**createArPayment**](docs/CustomerPaymentApi.md#createarpayment) | **POST** /v1/ar/payments | Record a payment
*CustomerPaymentApi* | [**getArPayment**](docs/CustomerPaymentApi.md#getarpayment) | **GET** /v1/ar/payments/{id} | Get payment
*CustomerPaymentApi* | [**listArPayments**](docs/CustomerPaymentApi.md#listarpayments) | **GET** /v1/ar/payments | List payments
*CustomersApi* | [**archiveCustomer**](docs/CustomersApi.md#archivecustomer) | **DELETE** /v1/partner/customers/{id} | Archive Customer
*CustomersApi* | [**createCustomer**](docs/CustomersApi.md#createcustomer) | **POST** /v1/partner/customers | Create customer
*CustomersApi* | [**getCustomer**](docs/CustomersApi.md#getcustomer) | **GET** /v1/partner/customers/{id} | Get Customer
*CustomersApi* | [**listCustomers**](docs/CustomersApi.md#listcustomers) | **GET** /v1/partner/customers | List customers
*CustomersApi* | [**updateCustomer**](docs/CustomersApi.md#updatecustomer) | **PATCH** /v1/partner/customers/{id} | Update Customer
*DeliveriesApi* | [**createDelivery**](docs/DeliveriesApi.md#createdelivery) | **POST** /v1/sales/deliveries | Create delivery note
*DeliveriesApi* | [**listDeliveries**](docs/DeliveriesApi.md#listdeliveries) | **GET** /v1/sales/deliveries | List delivery notes
*DeliveriesApi* | [**postDelivery**](docs/DeliveriesApi.md#postdelivery) | **POST** /v1/sales/deliveries/{id}/confirm | Post delivery
*DepreciationApi* | [**createDepreciationRun**](docs/DepreciationApi.md#createdepreciationrun) | **POST** /v1/accounting/assets/depreciation-runs | Run monthly depreciation
*DepreciationApi* | [**getAssetSchedule**](docs/DepreciationApi.md#getassetschedule) | **GET** /v1/accounting/assets/{id}/schedule | Depreciation schedule
*DepreciationApi* | [**getDepreciationRun**](docs/DepreciationApi.md#getdepreciationrun) | **GET** /v1/accounting/assets/depreciation-runs/{id} | Get a depreciation run
*ExpensesApi* | [**cancelExpense**](docs/ExpensesApi.md#cancelexpense) | **POST** /v1/accounting/expenses/{id}/cancel | Cancel expense
*ExpensesApi* | [**createExpense**](docs/ExpensesApi.md#createexpense) | **POST** /v1/accounting/expenses | Record an expense
*ExpensesApi* | [**deleteExpenseAttachment**](docs/ExpensesApi.md#deleteexpenseattachment) | **DELETE** /v1/accounting/expenses/{id}/attachments/{attachment_id} | Remove expense attachment
*ExpensesApi* | [**getExpense**](docs/ExpensesApi.md#getexpense) | **GET** /v1/accounting/expenses/{id} | Get expense
*ExpensesApi* | [**listExpenses**](docs/ExpensesApi.md#listexpenses) | **GET** /v1/accounting/expenses | List expenses
*ExpensesApi* | [**postExpense**](docs/ExpensesApi.md#postexpense) | **POST** /v1/accounting/expenses/{id}/confirm | Post expense to the GL
*ExpensesApi* | [**updateExpense**](docs/ExpensesApi.md#updateexpense) | **PATCH** /v1/accounting/expenses/{id} | Update expense
*ExpensesApi* | [**uploadExpenseAttachments**](docs/ExpensesApi.md#uploadexpenseattachments) | **POST** /v1/accounting/expenses/{id}/attachments | Upload expense files
*ExpensesApi* | [**voidExpense**](docs/ExpensesApi.md#voidexpense) | **POST** /v1/accounting/expenses/{id}/void | Void expense
*ExtensionsApi* | [**approveExtension**](docs/ExtensionsApi.md#approveextension) | **POST** /v1/iam/extensions/{id}/approve | Approve a reviewed manifest
*ExtensionsApi* | [**disableExtension**](docs/ExtensionsApi.md#disableextension) | **POST** /v1/iam/extensions/{id}/disable | Disable an extension
*ExtensionsApi* | [**enableExtension**](docs/ExtensionsApi.md#enableextension) | **POST** /v1/iam/extensions/{id}/enable | Enable an extension
*ExtensionsApi* | [**getExtension**](docs/ExtensionsApi.md#getextension) | **GET** /v1/iam/extensions/{id} | Get an extension
*ExtensionsApi* | [**getMenu**](docs/ExtensionsApi.md#getmenu) | **GET** /v1/iam/menu | Get sidebar and settings menu
*ExtensionsApi* | [**listExtensions**](docs/ExtensionsApi.md#listextensions) | **GET** /v1/iam/extensions | List extensions
*ExtensionsApi* | [**refreshExtension**](docs/ExtensionsApi.md#refreshextension) | **POST** /v1/iam/extensions/{id}/refresh | Fetch the manifest again
*ExtensionsApi* | [**registerExtension**](docs/ExtensionsApi.md#registerextension) | **POST** /v1/iam/extensions | Register an extension
*ExtensionsApi* | [**rejectExtension**](docs/ExtensionsApi.md#rejectextension) | **POST** /v1/iam/extensions/{id}/reject | Reject a reviewed manifest
*ForgotPasswordApi* | [**forgotPassword**](docs/ForgotPasswordApi.md#forgotpassword) | **POST** /v1/auth/reset-password | Send a password reset email
*ForgotPasswordApi* | [**resetPassword**](docs/ForgotPasswordApi.md#resetpassword) | **PUT** /v1/auth/reset-password | Reset password using a token
*GeneralLedgerApi* | [**closePeriod**](docs/GeneralLedgerApi.md#closeperiod) | **POST** /v1/gl/periods/{id}/close | Close an accounting period
*GeneralLedgerApi* | [**listPeriods**](docs/GeneralLedgerApi.md#listperiods) | **GET** /v1/gl/periods | List accounting periods
*GoodsReceiptApi* | [**cancelGoodsReceipt**](docs/GoodsReceiptApi.md#cancelgoodsreceipt) | **POST** /v1/purchasing/receipts/{id}/cancel | Cancel goods receipt
*GoodsReceiptApi* | [**createGoodsReceipt**](docs/GoodsReceiptApi.md#creategoodsreceipt) | **POST** /v1/purchasing/receipts | Create goods receipt
*GoodsReceiptApi* | [**getGoodsReceipt**](docs/GoodsReceiptApi.md#getgoodsreceipt) | **GET** /v1/purchasing/receipts/{id} | Get goods receipt
*GoodsReceiptApi* | [**listGoodsReceipts**](docs/GoodsReceiptApi.md#listgoodsreceipts) | **GET** /v1/purchasing/receipts | List goods receipts
*GoodsReceiptApi* | [**postGoodsReceipt**](docs/GoodsReceiptApi.md#postgoodsreceipt) | **POST** /v1/purchasing/receipts/{id}/confirm | Post goods receipt
*GoodsReceiptApi* | [**updateGoodsReceipt**](docs/GoodsReceiptApi.md#updategoodsreceipt) | **PATCH** /v1/purchasing/receipts/{id} | Update goods receipt
*GoodsReceiptApi* | [**uploadGoodsReceiptDeliveryNote**](docs/GoodsReceiptApi.md#uploadgoodsreceiptdeliverynote) | **POST** /v1/purchasing/receipts/{id}/delivery-note | Upload delivery note
*GoodsReceiptApi* | [**uploadGoodsReceiptEvidences**](docs/GoodsReceiptApi.md#uploadgoodsreceiptevidences) | **POST** /v1/purchasing/receipts/{id}/evidences | Add goods receipt evidences
*InboundWebhooksApi* | [**receiveXenditWebhook**](docs/InboundWebhooksApi.md#receivexenditwebhook) | **POST** /v1/relay/xendit | Receive Xendit events
*IncomeApi* | [**cancelIncome**](docs/IncomeApi.md#cancelincome) | **POST** /v1/accounting/income/{id}/cancel | Cancel income
*IncomeApi* | [**createIncome**](docs/IncomeApi.md#createincome) | **POST** /v1/accounting/income | Record income
*IncomeApi* | [**deleteIncomeAttachment**](docs/IncomeApi.md#deleteincomeattachment) | **DELETE** /v1/accounting/income/{id}/attachments/{attachment_id} | Remove income attachment
*IncomeApi* | [**getIncome**](docs/IncomeApi.md#getincome) | **GET** /v1/accounting/income/{id} | Get income
*IncomeApi* | [**listIncomes**](docs/IncomeApi.md#listincomes) | **GET** /v1/accounting/income | List income
*IncomeApi* | [**postIncome**](docs/IncomeApi.md#postincome) | **POST** /v1/accounting/income/{id}/confirm | Post income to the GL
*IncomeApi* | [**updateIncome**](docs/IncomeApi.md#updateincome) | **PATCH** /v1/accounting/income/{id} | Update income
*IncomeApi* | [**uploadIncomeAttachments**](docs/IncomeApi.md#uploadincomeattachments) | **POST** /v1/accounting/income/{id}/attachments | Upload income files
*IncomeApi* | [**voidIncome**](docs/IncomeApi.md#voidincome) | **POST** /v1/accounting/income/{id}/void | Void income
*InventoryApi* | [**getInventorySettings**](docs/InventoryApi.md#getinventorysettings) | **GET** /v1/inventory/settings | Get inventory settings
*InventoryApi* | [**listStock**](docs/InventoryApi.md#liststock) | **GET** /v1/inventory/stock | Stock on hand
*InventoryApi* | [**listStockMovements**](docs/InventoryApi.md#liststockmovements) | **GET** /v1/inventory/movements | Stock movement ledger
*InventoryApi* | [**updateInventorySettings**](docs/InventoryApi.md#updateinventorysettings) | **PATCH** /v1/inventory/settings | Update inventory settings
*InvoiceApi* | [**createApInvoice**](docs/InvoiceApi.md#createapinvoice) | **POST** /v1/ap/invoices | Create invoice
*InvoiceApi* | [**getApInvoice**](docs/InvoiceApi.md#getapinvoice) | **GET** /v1/ap/invoices/{id} | Get ApInvoice
*InvoiceApi* | [**listApInvoices**](docs/InvoiceApi.md#listapinvoices) | **GET** /v1/ap/invoices | List invoices
*InvoiceApi* | [**postApInvoice**](docs/InvoiceApi.md#postapinvoice) | **POST** /v1/ap/invoices/{id}/confirm | Post invoice to the GL
*InvoiceApi* | [**updateApInvoice**](docs/InvoiceApi.md#updateapinvoice) | **PATCH** /v1/ap/invoices/{id} | Update ApInvoice
*InvoiceApi* | [**voidApInvoice**](docs/InvoiceApi.md#voidapinvoice) | **POST** /v1/ap/invoices/{id}/void | Void invoice
*JournalApi* | [**createJournalEntry**](docs/JournalApi.md#createjournalentry) | **POST** /v1/gl/journal-entries | Post a manual journal entry
*JournalApi* | [**getJournalEntry**](docs/JournalApi.md#getjournalentry) | **GET** /v1/gl/journal-entries/{id} | Get a journal entry
*JournalApi* | [**listJournalEntries**](docs/JournalApi.md#listjournalentries) | **GET** /v1/gl/journal-entries | List journal entries
*JournalApi* | [**reverseJournalEntry**](docs/JournalApi.md#reversejournalentry) | **POST** /v1/gl/journal-entries/{id}/reverse | Reverse a journal entry
*NotificationsApi* | [**getNotificationSettings**](docs/NotificationsApi.md#getnotificationsettings) | **GET** /v1/relay/notification-settings | Get notification settings
*NotificationsApi* | [**updateNotificationSettings**](docs/NotificationsApi.md#updatenotificationsettings) | **PATCH** /v1/relay/notification-settings | Update notification settings
*OrdersApi* | [**cancelPurchaseOrder**](docs/OrdersApi.md#cancelpurchaseorder) | **POST** /v1/purchasing/orders/{id}/cancel | Cancel purchase order
*OrdersApi* | [**closePurchaseOrder**](docs/OrdersApi.md#closepurchaseorder) | **POST** /v1/purchasing/orders/{id}/close | Close purchase order
*OrdersApi* | [**createPurchaseOrder**](docs/OrdersApi.md#createpurchaseorder) | **POST** /v1/purchasing/orders | Create purchase order
*OrdersApi* | [**getPurchaseOrder**](docs/OrdersApi.md#getpurchaseorder) | **GET** /v1/purchasing/orders/{id} | Get purchase order
*OrdersApi* | [**listPurchaseOrders**](docs/OrdersApi.md#listpurchaseorders) | **GET** /v1/purchasing/orders | List purchase orders
*OrdersApi* | [**submitPurchaseOrder**](docs/OrdersApi.md#submitpurchaseorder) | **POST** /v1/purchasing/orders/{id}/submit | Submit for approval
*OrdersApi* | [**updatePurchaseOrder**](docs/OrdersApi.md#updatepurchaseorder) | **PATCH** /v1/purchasing/orders/{id} | Update purchase order
*PaymentApi* | [**allocateApPayment**](docs/PaymentApi.md#allocateappayment) | **POST** /v1/ap/payments/{id}/allocations | Apply payment to bills
*PaymentApi* | [**cancelApPayment**](docs/PaymentApi.md#cancelappayment) | **POST** /v1/ap/payments/{id}/cancel | Cancel payment
*PaymentApi* | [**createApPayment**](docs/PaymentApi.md#createappayment) | **POST** /v1/ap/payments | Record a payment
*PaymentApi* | [**getApPayment**](docs/PaymentApi.md#getappayment) | **GET** /v1/ap/payments/{id} | Get payment
*PaymentApi* | [**listApPayments**](docs/PaymentApi.md#listappayments) | **GET** /v1/ap/payments | List payments
*PaymentApi* | [**postApPayment**](docs/PaymentApi.md#postappayment) | **POST** /v1/ap/payments/{id}/confirm | Post payment to the GL
*PaymentApi* | [**removeApPaymentAllocation**](docs/PaymentApi.md#removeappaymentallocation) | **DELETE** /v1/ap/payments/{id}/allocations/{invoice_id} | Remove a payment allocation
*PaymentApi* | [**updateApPayment**](docs/PaymentApi.md#updateappayment) | **PATCH** /v1/ap/payments/{id} | Update payment
*PaymentApi* | [**voidApPayment**](docs/PaymentApi.md#voidappayment) | **POST** /v1/ap/payments/{id}/void | Void payment
*PlatformApi* | [**getHealth**](docs/PlatformApi.md#gethealth) | **GET** /v1/ref/health | Health check
*PricingApi* | [**getPricing**](docs/PricingApi.md#getpricing) | **GET** /v1/billing/pricing | Get the seat price
*PricingApi* | [**listFeatures**](docs/PricingApi.md#listfeatures) | **GET** /v1/billing/features | List free and paid features
*ProductItemsApi* | [**archiveItem**](docs/ProductItemsApi.md#archiveitem) | **DELETE** /v1/catalog/items/{id} | Archive an item
*ProductItemsApi* | [**createItem**](docs/ProductItemsApi.md#createitem) | **POST** /v1/catalog/items | Create item
*ProductItemsApi* | [**getItem**](docs/ProductItemsApi.md#getitem) | **GET** /v1/catalog/items/{id} | Get an item
*ProductItemsApi* | [**listItems**](docs/ProductItemsApi.md#listitems) | **GET** /v1/catalog/items | List items
*ProductItemsApi* | [**updateItem**](docs/ProductItemsApi.md#updateitem) | **PATCH** /v1/catalog/items/{id} | Update an item
*PurchaseBillApi* | [**createBillFromPurchaseOrder**](docs/PurchaseBillApi.md#createbillfrompurchaseorder) | **POST** /v1/purchasing/orders/{id}/bill | Create a bill from a PO
*PurchaseBillApi* | [**createBillFromReceipts**](docs/PurchaseBillApi.md#createbillfromreceipts) | **POST** /v1/purchasing/bills | Create a bill from receipts
*PurchaseBillApi* | [**getInvoiceDocument**](docs/PurchaseBillApi.md#getinvoicedocument) | **GET** /v1/purchasing/invoice-documents/{id} | Get an uploaded invoice file
*PurchaseBillApi* | [**uploadInvoiceDocument**](docs/PurchaseBillApi.md#uploadinvoicedocument) | **POST** /v1/purchasing/invoice-documents | Upload a vendor invoice file
*PurchasingApi* | [**getApInvoiceMatch**](docs/PurchasingApi.md#getapinvoicematch) | **GET** /v1/ap/invoices/{id}/match | Three-way match for a bill
*PurchasingApi* | [**getPurchasingSettings**](docs/PurchasingApi.md#getpurchasingsettings) | **GET** /v1/purchasing/settings | Get purchasing settings
*PurchasingApi* | [**updatePurchasingSettings**](docs/PurchasingApi.md#updatepurchasingsettings) | **PATCH** /v1/purchasing/settings | Update purchasing settings
*QuotationsApi* | [**createQuotation**](docs/QuotationsApi.md#createquotation) | **POST** /v1/sales/quotations | Create quotation
*QuotationsApi* | [**getQuotation**](docs/QuotationsApi.md#getquotation) | **GET** /v1/sales/quotations/{id} | Get quotation
*QuotationsApi* | [**listQuotations**](docs/QuotationsApi.md#listquotations) | **GET** /v1/sales/quotations | List quotations
*QuotationsApi* | [**updateQuotation**](docs/QuotationsApi.md#updatequotation) | **PATCH** /v1/sales/quotations/{id} | Update quotation
*RFQApi* | [**awardRfq**](docs/RFQApi.md#awardrfq) | **POST** /v1/purchasing/rfqs/{id}/award | Award a quote
*RFQApi* | [**cancelRfq**](docs/RFQApi.md#cancelrfq) | **POST** /v1/purchasing/rfqs/{id}/cancel | Cancel RFQ
*RFQApi* | [**convertRfq**](docs/RFQApi.md#convertrfq) | **POST** /v1/purchasing/rfqs/{id}/convert | Convert RFQ to order
*RFQApi* | [**createRfq**](docs/RFQApi.md#createrfq) | **POST** /v1/purchasing/rfqs | Create RFQ
*RFQApi* | [**createRfqQuote**](docs/RFQApi.md#createrfqquote) | **POST** /v1/purchasing/rfqs/{id}/quotes | Record a vendor quote
*RFQApi* | [**getRfq**](docs/RFQApi.md#getrfq) | **GET** /v1/purchasing/rfqs/{id} | Get RFQ
*RFQApi* | [**getRfqComparison**](docs/RFQApi.md#getrfqcomparison) | **GET** /v1/purchasing/rfqs/{id}/comparison | Compare vendor quotes
*RFQApi* | [**getRfqVendorDocument**](docs/RFQApi.md#getrfqvendordocument) | **GET** /v1/purchasing/rfqs/{id}/vendors/{vendor_id}/document | Get the RFQ PDF
*RFQApi* | [**listRfqs**](docs/RFQApi.md#listrfqs) | **GET** /v1/purchasing/rfqs | List RFQs
*RFQApi* | [**sendRfq**](docs/RFQApi.md#sendrfq) | **POST** /v1/purchasing/rfqs/{id}/send | Send RFQ to vendors
*RFQApi* | [**updateRfq**](docs/RFQApi.md#updaterfq) | **PATCH** /v1/purchasing/rfqs/{id} | Update RFQ
*RFQApi* | [**updateRfqQuote**](docs/RFQApi.md#updaterfqquote) | **PATCH** /v1/purchasing/rfqs/{id}/quotes/{quote_id} | Update a vendor quote
*RegionsApi* | [**getRegion**](docs/RegionsApi.md#getregion) | **GET** /v1/ref/regions/{id} | Get a region
*RegionsApi* | [**listRegions**](docs/RegionsApi.md#listregions) | **GET** /v1/ref/regions | List regions
*ReportsApi* | [**getApAging**](docs/ReportsApi.md#getapaging) | **GET** /v1/reports/ap-aging | AP aging
*ReportsApi* | [**getArAging**](docs/ReportsApi.md#getaraging) | **GET** /v1/reports/ar-aging | AR aging
*ReportsApi* | [**getAssetRegister**](docs/ReportsApi.md#getassetregister) | **GET** /v1/accounting/reports/asset-register | Asset register report
*ReportsApi* | [**getBalanceSheet**](docs/ReportsApi.md#getbalancesheet) | **GET** /v1/accounting/reports/balance-sheet | Balance sheet
*ReportsApi* | [**getBankReconciliationReport**](docs/ReportsApi.md#getbankreconciliationreport) | **GET** /v1/accounting/reports/bank-reconciliation | Bank reconciliation report
*ReportsApi* | [**getCashBalances**](docs/ReportsApi.md#getcashbalances) | **GET** /v1/accounting/reports/cash-balances | Cash account balances
*ReportsApi* | [**getInventoryValuation**](docs/ReportsApi.md#getinventoryvaluation) | **GET** /v1/reports/inventory-valuation | Inventory valuation
*ReportsApi* | [**getPphWithholdingReport**](docs/ReportsApi.md#getpphwithholdingreport) | **GET** /v1/reports/pph-withholding | Withholding report per period
*ReportsApi* | [**getPpnReport**](docs/ReportsApi.md#getppnreport) | **GET** /v1/reports/ppn | PPN input vs output report
*ReportsApi* | [**getProfitAndLoss**](docs/ReportsApi.md#getprofitandloss) | **GET** /v1/accounting/reports/profit-and-loss | Profit and loss
*ReportsApi* | [**getStockCard**](docs/ReportsApi.md#getstockcard) | **GET** /v1/reports/stock-card | Stock card per item
*ReportsApi* | [**getTrialBalance**](docs/ReportsApi.md#gettrialbalance) | **GET** /v1/accounting/reports/trial-balance | Trial balance
*ReturnApi* | [**cancelPurchaseReturn**](docs/ReturnApi.md#cancelpurchasereturn) | **POST** /v1/purchasing/returns/{id}/cancel | Cancel purchase return
*ReturnApi* | [**createPurchaseReturn**](docs/ReturnApi.md#createpurchasereturn) | **POST** /v1/purchasing/returns | Create purchase return
*ReturnApi* | [**getPurchaseReturn**](docs/ReturnApi.md#getpurchasereturn) | **GET** /v1/purchasing/returns/{id} | Get purchase return
*ReturnApi* | [**listPurchaseReturns**](docs/ReturnApi.md#listpurchasereturns) | **GET** /v1/purchasing/returns | List purchase returns
*ReturnApi* | [**postPurchaseReturn**](docs/ReturnApi.md#postpurchasereturn) | **POST** /v1/purchasing/returns/{id}/confirm | Post purchase return
*ReturnApi* | [**updatePurchaseReturn**](docs/ReturnApi.md#updatepurchasereturn) | **PATCH** /v1/purchasing/returns/{id} | Update purchase return
*RolesAndPermissionsApi* | [**createRole**](docs/RolesAndPermissionsApi.md#createrole) | **POST** /v1/iam/roles | Create a custom role
*RolesAndPermissionsApi* | [**deleteRole**](docs/RolesAndPermissionsApi.md#deleterole) | **DELETE** /v1/iam/roles/{id} | Delete a custom role
*RolesAndPermissionsApi* | [**getRole**](docs/RolesAndPermissionsApi.md#getrole) | **GET** /v1/iam/roles/{id} | Get role
*RolesAndPermissionsApi* | [**getUserPermissions**](docs/RolesAndPermissionsApi.md#getuserpermissions) | **GET** /v1/iam/users/{id}/permissions | Get a user\&#39;s permissions
*RolesAndPermissionsApi* | [**listPermissions**](docs/RolesAndPermissionsApi.md#listpermissions) | **GET** /v1/iam/permissions | List the permission catalogue
*RolesAndPermissionsApi* | [**listRoles**](docs/RolesAndPermissionsApi.md#listroles) | **GET** /v1/iam/roles | List roles and permissions
*RolesAndPermissionsApi* | [**setUserPermissions**](docs/RolesAndPermissionsApi.md#setuserpermissions) | **PUT** /v1/iam/users/{id}/permissions | Set direct user permissions
*RolesAndPermissionsApi* | [**updateRole**](docs/RolesAndPermissionsApi.md#updaterole) | **PATCH** /v1/iam/roles/{id} | Update a custom role
*SalesApi* | [**createInvoiceFromSalesOrder**](docs/SalesApi.md#createinvoicefromsalesorder) | **POST** /v1/sales/orders/{id}/invoice | Create invoice from an order
*SalesOrdersApi* | [**cancelSalesOrder**](docs/SalesOrdersApi.md#cancelsalesorder) | **POST** /v1/sales/orders/{id}/cancel | Cancel sales order
*SalesOrdersApi* | [**confirmSalesOrder**](docs/SalesOrdersApi.md#confirmsalesorder) | **POST** /v1/sales/orders/{id}/confirm | Confirm sales order
*SalesOrdersApi* | [**convertQuotation**](docs/SalesOrdersApi.md#convertquotation) | **POST** /v1/sales/quotations/{id}/convert | Convert quotation to order
*SalesOrdersApi* | [**createSalesOrder**](docs/SalesOrdersApi.md#createsalesorder) | **POST** /v1/sales/orders | Create sales order
*SalesOrdersApi* | [**getSalesOrder**](docs/SalesOrdersApi.md#getsalesorder) | **GET** /v1/sales/orders/{id} | Get sales order
*SalesOrdersApi* | [**listSalesOrders**](docs/SalesOrdersApi.md#listsalesorders) | **GET** /v1/sales/orders | List sales orders
*SalesOrdersApi* | [**updateSalesOrder**](docs/SalesOrdersApi.md#updatesalesorder) | **PATCH** /v1/sales/orders/{id} | Update sales order
*StatementsApi* | [**listBankStatementLines**](docs/StatementsApi.md#listbankstatementlines) | **GET** /v1/bank/statements/{id}/lines | List statement lines
*StatementsApi* | [**matchBankStatementLine**](docs/StatementsApi.md#matchbankstatementline) | **POST** /v1/bank/statement-lines/{id}/match | Match a line
*StatementsApi* | [**unmatchBankStatementLine**](docs/StatementsApi.md#unmatchbankstatementline) | **POST** /v1/bank/statement-lines/{id}/unmatch | Remove a match
*StatementsApi* | [**uploadBankStatement**](docs/StatementsApi.md#uploadbankstatement) | **POST** /v1/cash/accounts/{id}/statements | Upload a statement file
*TaxApi* | [**createTaxExport**](docs/TaxApi.md#createtaxexport) | **POST** /v1/tax/exports | Generate a tax export file
*TaxApi* | [**createTaxWithholding**](docs/TaxApi.md#createtaxwithholding) | **POST** /v1/tax/withholdings | Record PPh 23 withholding
*TaxApi* | [**getTaxExport**](docs/TaxApi.md#gettaxexport) | **GET** /v1/tax/exports/{id} | Get tax export status
*TaxApi* | [**getTaxInvoice**](docs/TaxApi.md#gettaxinvoice) | **GET** /v1/tax/invoices/{id} | Get tax invoice
*TaxApi* | [**getTaxSettings**](docs/TaxApi.md#gettaxsettings) | **GET** /v1/tax/settings | Get tenant tax profile
*TaxApi* | [**listTaxInvoices**](docs/TaxApi.md#listtaxinvoices) | **GET** /v1/tax/invoices | List tax invoices
*TaxApi* | [**listTaxWithholdings**](docs/TaxApi.md#listtaxwithholdings) | **GET** /v1/tax/withholdings | List PPh 23 withholdings
*TaxApi* | [**updateTaxInvoice**](docs/TaxApi.md#updatetaxinvoice) | **PATCH** /v1/tax/invoices/{id} | Record tax invoice number
*TaxApi* | [**updateTaxSettings**](docs/TaxApi.md#updatetaxsettings) | **PATCH** /v1/tax/settings | Update tenant tax profile
*TaxAndCurrenciesApi* | [**archiveTaxRate**](docs/TaxAndCurrenciesApi.md#archivetaxrate) | **DELETE** /v1/tax-rates/{id} | Archive TaxRate
*TaxAndCurrenciesApi* | [**createTaxRate**](docs/TaxAndCurrenciesApi.md#createtaxrate) | **POST** /v1/tax-rates | Create tax rate
*TaxAndCurrenciesApi* | [**getTaxRate**](docs/TaxAndCurrenciesApi.md#gettaxrate) | **GET** /v1/tax-rates/{id} | Get TaxRate
*TaxAndCurrenciesApi* | [**listCurrencies**](docs/TaxAndCurrenciesApi.md#listcurrencies) | **GET** /v1/ref/currencies | List supported currencies
*TaxAndCurrenciesApi* | [**listTaxRates**](docs/TaxAndCurrenciesApi.md#listtaxrates) | **GET** /v1/tax-rates | List tax rates
*TaxAndCurrenciesApi* | [**updateTaxRate**](docs/TaxAndCurrenciesApi.md#updatetaxrate) | **PATCH** /v1/tax-rates/{id} | Update TaxRate
*TenantsApi* | [**createTenant**](docs/TenantsApi.md#createtenant) | **POST** /v1/iam/tenants | Create a tenant
*TenantsApi* | [**getTenant**](docs/TenantsApi.md#gettenant) | **GET** /v1/iam/tenant | Get current tenant
*TenantsApi* | [**listMyTenants**](docs/TenantsApi.md#listmytenants) | **GET** /v1/iam/tenants | List tenants you belong to
*TenantsApi* | [**updateTenant**](docs/TenantsApi.md#updatetenant) | **PATCH** /v1/iam/tenant | Update tenant settings
*TransfersApi* | [**createStockTransfer**](docs/TransfersApi.md#createstocktransfer) | **POST** /v1/inventory/transfers | Create warehouse transfer
*TransfersApi* | [**listStockTransfers**](docs/TransfersApi.md#liststocktransfers) | **GET** /v1/inventory/transfers | List warehouse transfers
*TransfersApi* | [**postStockTransfer**](docs/TransfersApi.md#poststocktransfer) | **POST** /v1/inventory/transfers/{id}/confirm | Post transfer
*UsersApi* | [**createUser**](docs/UsersApi.md#createuser) | **POST** /v1/iam/users | Create user
*UsersApi* | [**deactivateUser**](docs/UsersApi.md#deactivateuser) | **DELETE** /v1/iam/users/{id}/activate | Deactivate a user
*UsersApi* | [**getUser**](docs/UsersApi.md#getuser) | **GET** /v1/iam/users/{id} | Get User
*UsersApi* | [**listUsers**](docs/UsersApi.md#listusers) | **GET** /v1/iam/users | List users
*UsersApi* | [**reactivateUser**](docs/UsersApi.md#reactivateuser) | **PUT** /v1/iam/users/{id}/activate | Reactivate a user
*UsersApi* | [**revokeUserInvitation**](docs/UsersApi.md#revokeuserinvitation) | **DELETE** /v1/iam/users/{id} | Revoke an invitation
*UsersApi* | [**updateUser**](docs/UsersApi.md#updateuser) | **PATCH** /v1/iam/users/{id} | Update User
*VendorsApi* | [**archiveVendor**](docs/VendorsApi.md#archivevendor) | **DELETE** /v1/partner/vendors/{id} | Archive Vendor
*VendorsApi* | [**createVendor**](docs/VendorsApi.md#createvendor) | **POST** /v1/partner/vendors | Create vendor
*VendorsApi* | [**getVendor**](docs/VendorsApi.md#getvendor) | **GET** /v1/partner/vendors/{id} | Get Vendor
*VendorsApi* | [**listVendors**](docs/VendorsApi.md#listvendors) | **GET** /v1/partner/vendors | List vendors
*VendorsApi* | [**updateVendor**](docs/VendorsApi.md#updatevendor) | **PATCH** /v1/partner/vendors/{id} | Update Vendor
*WarehousesApi* | [**archiveWarehouse**](docs/WarehousesApi.md#archivewarehouse) | **DELETE** /v1/inventory/warehouses/{id} | Archive a warehouse
*WarehousesApi* | [**createWarehouse**](docs/WarehousesApi.md#createwarehouse) | **POST** /v1/inventory/warehouses | Create a warehouse
*WarehousesApi* | [**getWarehouse**](docs/WarehousesApi.md#getwarehouse) | **GET** /v1/inventory/warehouses/{id} | Get a warehouse
*WarehousesApi* | [**listWarehouses**](docs/WarehousesApi.md#listwarehouses) | **GET** /v1/inventory/warehouses | List warehouses
*WarehousesApi* | [**updateWarehouse**](docs/WarehousesApi.md#updatewarehouse) | **PATCH** /v1/inventory/warehouses/{id} | Update a warehouse
*WebhooksApi* | [**createWebhook**](docs/WebhooksApi.md#createwebhook) | **POST** /v1/relay/webhooks | Register a webhook endpoint
*WebhooksApi* | [**deleteWebhook**](docs/WebhooksApi.md#deletewebhook) | **DELETE** /v1/relay/webhooks/{id} | Remove webhook endpoint
*WebhooksApi* | [**getWebhook**](docs/WebhooksApi.md#getwebhook) | **GET** /v1/relay/webhooks/{id} | Get webhook endpoint
*WebhooksApi* | [**listWebhookDeliveries**](docs/WebhooksApi.md#listwebhookdeliveries) | **GET** /v1/relay/webhooks/{id}/deliveries | List deliveries
*WebhooksApi* | [**listWebhookEventTypes**](docs/WebhooksApi.md#listwebhookeventtypes) | **GET** /v1/relay/webhook-event-types | List event types
*WebhooksApi* | [**listWebhooks**](docs/WebhooksApi.md#listwebhooks) | **GET** /v1/relay/webhooks | List webhook endpoints
*WebhooksApi* | [**rotateWebhookSecret**](docs/WebhooksApi.md#rotatewebhooksecret) | **POST** /v1/relay/webhooks/{id}/rotate-secret | Rotate signing secret
*WebhooksApi* | [**testWebhook**](docs/WebhooksApi.md#testwebhook) | **POST** /v1/relay/webhooks/{id}/test | Send a test event
*WebhooksApi* | [**updateWebhook**](docs/WebhooksApi.md#updatewebhook) | **PATCH** /v1/relay/webhooks/{id} | Update webhook endpoint


### Models

- [AcceptInviteExistingInput](docs/AcceptInviteExistingInput.md)
- [AcceptInviteInput](docs/AcceptInviteInput.md)
- [Account](docs/Account.md)
- [AccountInput](docs/AccountInput.md)
- [AccountListResponse](docs/AccountListResponse.md)
- [AccountResponse](docs/AccountResponse.md)
- [AccountUpdate](docs/AccountUpdate.md)
- [Address](docs/Address.md)
- [AgingReport](docs/AgingReport.md)
- [AgingReportResponse](docs/AgingReportResponse.md)
- [AgingReportRowsInner](docs/AgingReportRowsInner.md)
- [AgingReportTotals](docs/AgingReportTotals.md)
- [AllocationsInput](docs/AllocationsInput.md)
- [ApCreditNote](docs/ApCreditNote.md)
- [ApCreditNoteInput](docs/ApCreditNoteInput.md)
- [ApCreditNoteListResponse](docs/ApCreditNoteListResponse.md)
- [ApCreditNoteRefund](docs/ApCreditNoteRefund.md)
- [ApCreditNoteRefundInput](docs/ApCreditNoteRefundInput.md)
- [ApCreditNoteResponse](docs/ApCreditNoteResponse.md)
- [ApCreditNoteUpdate](docs/ApCreditNoteUpdate.md)
- [ApInvoice](docs/ApInvoice.md)
- [ApInvoiceInput](docs/ApInvoiceInput.md)
- [ApInvoiceListResponse](docs/ApInvoiceListResponse.md)
- [ApInvoiceResponse](docs/ApInvoiceResponse.md)
- [ApInvoiceUpdate](docs/ApInvoiceUpdate.md)
- [ApPayment](docs/ApPayment.md)
- [ApPaymentInput](docs/ApPaymentInput.md)
- [ApPaymentListResponse](docs/ApPaymentListResponse.md)
- [ApPaymentResponse](docs/ApPaymentResponse.md)
- [ApPaymentUpdate](docs/ApPaymentUpdate.md)
- [ApiKey](docs/ApiKey.md)
- [ApiKeyInput](docs/ApiKeyInput.md)
- [ApiKeyListResponse](docs/ApiKeyListResponse.md)
- [ApiKeyWithSecret](docs/ApiKeyWithSecret.md)
- [ApiKeyWithSecretResponse](docs/ApiKeyWithSecretResponse.md)
- [ApiPlan](docs/ApiPlan.md)
- [ApiPlanChange](docs/ApiPlanChange.md)
- [ApiPlanChangeInput](docs/ApiPlanChangeInput.md)
- [ApiPlanChangeResponse](docs/ApiPlanChangeResponse.md)
- [ApiPlanListResponse](docs/ApiPlanListResponse.md)
- [Approval](docs/Approval.md)
- [ApprovalDecisionInput](docs/ApprovalDecisionInput.md)
- [ApprovalListResponse](docs/ApprovalListResponse.md)
- [ApprovalRejectInput](docs/ApprovalRejectInput.md)
- [ApprovalResponse](docs/ApprovalResponse.md)
- [ApprovalRule](docs/ApprovalRule.md)
- [ApprovalRuleInput](docs/ApprovalRuleInput.md)
- [ApprovalRuleListResponse](docs/ApprovalRuleListResponse.md)
- [ApprovalRuleResponse](docs/ApprovalRuleResponse.md)
- [ApprovalRuleUpdate](docs/ApprovalRuleUpdate.md)
- [ArInvoice](docs/ArInvoice.md)
- [ArInvoiceInput](docs/ArInvoiceInput.md)
- [ArInvoiceListResponse](docs/ArInvoiceListResponse.md)
- [ArInvoiceResponse](docs/ArInvoiceResponse.md)
- [ArInvoiceUpdate](docs/ArInvoiceUpdate.md)
- [ArPayment](docs/ArPayment.md)
- [ArPaymentInput](docs/ArPaymentInput.md)
- [ArPaymentListResponse](docs/ArPaymentListResponse.md)
- [ArPaymentResponse](docs/ArPaymentResponse.md)
- [Asset](docs/Asset.md)
- [AssetCategory](docs/AssetCategory.md)
- [AssetCategoryInput](docs/AssetCategoryInput.md)
- [AssetCategoryListResponse](docs/AssetCategoryListResponse.md)
- [AssetCategoryResponse](docs/AssetCategoryResponse.md)
- [AssetCategoryUpdate](docs/AssetCategoryUpdate.md)
- [AssetDisposal](docs/AssetDisposal.md)
- [AssetDisposeInput](docs/AssetDisposeInput.md)
- [AssetFromBillInput](docs/AssetFromBillInput.md)
- [AssetInput](docs/AssetInput.md)
- [AssetListResponse](docs/AssetListResponse.md)
- [AssetRegister](docs/AssetRegister.md)
- [AssetRegisterLinesInner](docs/AssetRegisterLinesInner.md)
- [AssetRegisterResponse](docs/AssetRegisterResponse.md)
- [AssetResponse](docs/AssetResponse.md)
- [AssetUpdate](docs/AssetUpdate.md)
- [AuthAccount](docs/AuthAccount.md)
- [AuthUser](docs/AuthUser.md)
- [BalanceSheet](docs/BalanceSheet.md)
- [BalanceSheetResponse](docs/BalanceSheetResponse.md)
- [BankMatch](docs/BankMatch.md)
- [BankMatchInput](docs/BankMatchInput.md)
- [BankMatchTarget](docs/BankMatchTarget.md)
- [BankReconciliation](docs/BankReconciliation.md)
- [BankReconciliationInput](docs/BankReconciliationInput.md)
- [BankReconciliationListResponse](docs/BankReconciliationListResponse.md)
- [BankReconciliationReport](docs/BankReconciliationReport.md)
- [BankReconciliationReportResponse](docs/BankReconciliationReportResponse.md)
- [BankReconciliationReportUnreconciledBookItemsInner](docs/BankReconciliationReportUnreconciledBookItemsInner.md)
- [BankReconciliationResponse](docs/BankReconciliationResponse.md)
- [BankStatement](docs/BankStatement.md)
- [BankStatementLine](docs/BankStatementLine.md)
- [BankStatementLineListResponse](docs/BankStatementLineListResponse.md)
- [BankStatementLineResponse](docs/BankStatementLineResponse.md)
- [BankStatementResponse](docs/BankStatementResponse.md)
- [BillFromPurchaseOrderInput](docs/BillFromPurchaseOrderInput.md)
- [BillFromReceiptsInput](docs/BillFromReceiptsInput.md)
- [BillingInvoice](docs/BillingInvoice.md)
- [BillingInvoiceDetail](docs/BillingInvoiceDetail.md)
- [BillingInvoiceDetailResponse](docs/BillingInvoiceDetailResponse.md)
- [BillingInvoiceLine](docs/BillingInvoiceLine.md)
- [BillingInvoiceListResponse](docs/BillingInvoiceListResponse.md)
- [BillingPayment](docs/BillingPayment.md)
- [BillingPaymentListResponse](docs/BillingPaymentListResponse.md)
- [BusinessPartner](docs/BusinessPartner.md)
- [CashAccount](docs/CashAccount.md)
- [CashAccountInput](docs/CashAccountInput.md)
- [CashAccountListResponse](docs/CashAccountListResponse.md)
- [CashAccountResponse](docs/CashAccountResponse.md)
- [CashAccountUpdate](docs/CashAccountUpdate.md)
- [CashBalances](docs/CashBalances.md)
- [CashBalancesResponse](docs/CashBalancesResponse.md)
- [CashBalancesRowsInner](docs/CashBalancesRowsInner.md)
- [CashTransfer](docs/CashTransfer.md)
- [CashTransferInput](docs/CashTransferInput.md)
- [CashTransferListResponse](docs/CashTransferListResponse.md)
- [CashTransferResponse](docs/CashTransferResponse.md)
- [CashTransferUpdate](docs/CashTransferUpdate.md)
- [ChangePasswordInput](docs/ChangePasswordInput.md)
- [Checkout](docs/Checkout.md)
- [CheckoutInput](docs/CheckoutInput.md)
- [CheckoutResponse](docs/CheckoutResponse.md)
- [CreditBalance](docs/CreditBalance.md)
- [CreditBalanceResponse](docs/CreditBalanceResponse.md)
- [CreditCard](docs/CreditCard.md)
- [CreditCardInput](docs/CreditCardInput.md)
- [CreditCardListResponse](docs/CreditCardListResponse.md)
- [CreditCardPayment](docs/CreditCardPayment.md)
- [CreditCardPaymentInput](docs/CreditCardPaymentInput.md)
- [CreditCardPaymentListResponse](docs/CreditCardPaymentListResponse.md)
- [CreditCardPaymentResponse](docs/CreditCardPaymentResponse.md)
- [CreditCardPaymentUpdate](docs/CreditCardPaymentUpdate.md)
- [CreditCardResponse](docs/CreditCardResponse.md)
- [CreditCardUpdate](docs/CreditCardUpdate.md)
- [CreditEntry](docs/CreditEntry.md)
- [CreditEntryListResponse](docs/CreditEntryListResponse.md)
- [CreditRefund](docs/CreditRefund.md)
- [CreditRefundListResponse](docs/CreditRefundListResponse.md)
- [CreditRefundResponse](docs/CreditRefundResponse.md)
- [CreditTopUpInput](docs/CreditTopUpInput.md)
- [Currency](docs/Currency.md)
- [CurrencyListResponse](docs/CurrencyListResponse.md)
- [CursorListMeta](docs/CursorListMeta.md)
- [CursorPagination](docs/CursorPagination.md)
- [CustomerInput](docs/CustomerInput.md)
- [CustomerListResponse](docs/CustomerListResponse.md)
- [CustomerResponse](docs/CustomerResponse.md)
- [CustomerUpdate](docs/CustomerUpdate.md)
- [Delivery](docs/Delivery.md)
- [DeliveryInput](docs/DeliveryInput.md)
- [DeliveryInputLinesInner](docs/DeliveryInputLinesInner.md)
- [DeliveryLinesInner](docs/DeliveryLinesInner.md)
- [DeliveryListResponse](docs/DeliveryListResponse.md)
- [DeliveryResponse](docs/DeliveryResponse.md)
- [DepreciationRun](docs/DepreciationRun.md)
- [DepreciationRunInput](docs/DepreciationRunInput.md)
- [DepreciationRunLinesInner](docs/DepreciationRunLinesInner.md)
- [DepreciationRunResponse](docs/DepreciationRunResponse.md)
- [DepreciationSchedule](docs/DepreciationSchedule.md)
- [DepreciationScheduleLinesInner](docs/DepreciationScheduleLinesInner.md)
- [DepreciationScheduleResponse](docs/DepreciationScheduleResponse.md)
- [ErrorError](docs/ErrorError.md)
- [ErrorErrorDetailsInner](docs/ErrorErrorDetailsInner.md)
- [Expense](docs/Expense.md)
- [ExpenseInput](docs/ExpenseInput.md)
- [ExpenseListResponse](docs/ExpenseListResponse.md)
- [ExpenseResponse](docs/ExpenseResponse.md)
- [ExpenseUpdate](docs/ExpenseUpdate.md)
- [Extension](docs/Extension.md)
- [ExtensionEnableMeta](docs/ExtensionEnableMeta.md)
- [ExtensionEnableResponse](docs/ExtensionEnableResponse.md)
- [ExtensionInput](docs/ExtensionInput.md)
- [ExtensionListResponse](docs/ExtensionListResponse.md)
- [ExtensionManifest](docs/ExtensionManifest.md)
- [ExtensionRejectInput](docs/ExtensionRejectInput.md)
- [ExtensionResponse](docs/ExtensionResponse.md)
- [ExtensionStatus](docs/ExtensionStatus.md)
- [Feature](docs/Feature.md)
- [FeatureListResponse](docs/FeatureListResponse.md)
- [FileAttachment](docs/FileAttachment.md)
- [ForgotPasswordInput](docs/ForgotPasswordInput.md)
- [GoodsReceipt](docs/GoodsReceipt.md)
- [GoodsReceiptEvidence](docs/GoodsReceiptEvidence.md)
- [GoodsReceiptInput](docs/GoodsReceiptInput.md)
- [GoodsReceiptInputLinesInner](docs/GoodsReceiptInputLinesInner.md)
- [GoodsReceiptLine](docs/GoodsReceiptLine.md)
- [GoodsReceiptListResponse](docs/GoodsReceiptListResponse.md)
- [GoodsReceiptResponse](docs/GoodsReceiptResponse.md)
- [GoodsReceiptUpdate](docs/GoodsReceiptUpdate.md)
- [GoogleSignInInput](docs/GoogleSignInInput.md)
- [Health](docs/Health.md)
- [HealthResponse](docs/HealthResponse.md)
- [Income](docs/Income.md)
- [IncomeInput](docs/IncomeInput.md)
- [IncomeListResponse](docs/IncomeListResponse.md)
- [IncomeResponse](docs/IncomeResponse.md)
- [IncomeUpdate](docs/IncomeUpdate.md)
- [InventorySettings](docs/InventorySettings.md)
- [InventorySettingsResponse](docs/InventorySettingsResponse.md)
- [InventorySettingsUpdate](docs/InventorySettingsUpdate.md)
- [InventoryValuation](docs/InventoryValuation.md)
- [InventoryValuationLine](docs/InventoryValuationLine.md)
- [InventoryValuationResponse](docs/InventoryValuationResponse.md)
- [InvoiceDocument](docs/InvoiceDocument.md)
- [InvoiceDocumentResponse](docs/InvoiceDocumentResponse.md)
- [InvoiceFromSalesOrderInput](docs/InvoiceFromSalesOrderInput.md)
- [InvoiceLine](docs/InvoiceLine.md)
- [InvoiceLineInput](docs/InvoiceLineInput.md)
- [Item](docs/Item.md)
- [ItemInput](docs/ItemInput.md)
- [ItemListResponse](docs/ItemListResponse.md)
- [ItemResponse](docs/ItemResponse.md)
- [ItemUnit](docs/ItemUnit.md)
- [ItemUpdate](docs/ItemUpdate.md)
- [JournalEntry](docs/JournalEntry.md)
- [JournalEntryInput](docs/JournalEntryInput.md)
- [JournalEntryListResponse](docs/JournalEntryListResponse.md)
- [JournalEntryResponse](docs/JournalEntryResponse.md)
- [JournalLine](docs/JournalLine.md)
- [LocalizedText](docs/LocalizedText.md)
- [LoginInput](docs/LoginInput.md)
- [LoginResult](docs/LoginResult.md)
- [LoginResultResponse](docs/LoginResultResponse.md)
- [ManifestBackend](docs/ManifestBackend.md)
- [ManifestFrontend](docs/ManifestFrontend.md)
- [ManifestPermission](docs/ManifestPermission.md)
- [ManifestRequires](docs/ManifestRequires.md)
- [Me](docs/Me.md)
- [MeResponse](docs/MeResponse.md)
- [Membership](docs/Membership.md)
- [MembershipListResponse](docs/MembershipListResponse.md)
- [Menu](docs/Menu.md)
- [MenuGroup](docs/MenuGroup.md)
- [MenuGroupItemsInner](docs/MenuGroupItemsInner.md)
- [MenuItem](docs/MenuItem.md)
- [MenuResponse](docs/MenuResponse.md)
- [ModelError](docs/ModelError.md)
- [Money](docs/Money.md)
- [NotificationSettings](docs/NotificationSettings.md)
- [NotificationSettingsResponse](docs/NotificationSettingsResponse.md)
- [NotificationSettingsUpdate](docs/NotificationSettingsUpdate.md)
- [PageListMeta](docs/PageListMeta.md)
- [PagePagination](docs/PagePagination.md)
- [PaymentAllocation](docs/PaymentAllocation.md)
- [PaymentMethod](docs/PaymentMethod.md)
- [PaymentMethodListResponse](docs/PaymentMethodListResponse.md)
- [PaymentSource](docs/PaymentSource.md)
- [Period](docs/Period.md)
- [PeriodListResponse](docs/PeriodListResponse.md)
- [PeriodResponse](docs/PeriodResponse.md)
- [Permission](docs/Permission.md)
- [PermissionListResponse](docs/PermissionListResponse.md)
- [PhoneCodeInput](docs/PhoneCodeInput.md)
- [PhoneVerifyInput](docs/PhoneVerifyInput.md)
- [PpnReport](docs/PpnReport.md)
- [PpnReportLinesInner](docs/PpnReportLinesInner.md)
- [PpnReportResponse](docs/PpnReportResponse.md)
- [ProfitAndLoss](docs/ProfitAndLoss.md)
- [ProfitAndLossResponse](docs/ProfitAndLossResponse.md)
- [PurchaseOrder](docs/PurchaseOrder.md)
- [PurchaseOrderInput](docs/PurchaseOrderInput.md)
- [PurchaseOrderLine](docs/PurchaseOrderLine.md)
- [PurchaseOrderListResponse](docs/PurchaseOrderListResponse.md)
- [PurchaseOrderResponse](docs/PurchaseOrderResponse.md)
- [PurchaseOrderUpdate](docs/PurchaseOrderUpdate.md)
- [PurchaseReturn](docs/PurchaseReturn.md)
- [PurchaseReturnInput](docs/PurchaseReturnInput.md)
- [PurchaseReturnInputLinesInner](docs/PurchaseReturnInputLinesInner.md)
- [PurchaseReturnLine](docs/PurchaseReturnLine.md)
- [PurchaseReturnListResponse](docs/PurchaseReturnListResponse.md)
- [PurchaseReturnResponse](docs/PurchaseReturnResponse.md)
- [PurchaseReturnUpdate](docs/PurchaseReturnUpdate.md)
- [PurchasingSettings](docs/PurchasingSettings.md)
- [PurchasingSettingsResponse](docs/PurchasingSettingsResponse.md)
- [PurchasingSettingsUpdate](docs/PurchasingSettingsUpdate.md)
- [Quotation](docs/Quotation.md)
- [QuotationDelivery](docs/QuotationDelivery.md)
- [QuotationDeliveryInput](docs/QuotationDeliveryInput.md)
- [QuotationInput](docs/QuotationInput.md)
- [QuotationLine](docs/QuotationLine.md)
- [QuotationLineInput](docs/QuotationLineInput.md)
- [QuotationListResponse](docs/QuotationListResponse.md)
- [QuotationResponse](docs/QuotationResponse.md)
- [QuotationUpdate](docs/QuotationUpdate.md)
- [ReceiptAttachment](docs/ReceiptAttachment.md)
- [ReceiptLine](docs/ReceiptLine.md)
- [ReceiptLineInput](docs/ReceiptLineInput.md)
- [RefreshInput](docs/RefreshInput.md)
- [Region](docs/Region.md)
- [RegionListResponse](docs/RegionListResponse.md)
- [RegionResponse](docs/RegionResponse.md)
- [RegisterInput](docs/RegisterInput.md)
- [RegistrationLoginAction](docs/RegistrationLoginAction.md)
- [RegistrationMeta](docs/RegistrationMeta.md)
- [RegistrationResponse](docs/RegistrationResponse.md)
- [ReportSection](docs/ReportSection.md)
- [ReportSectionRowsInner](docs/ReportSectionRowsInner.md)
- [ResetPasswordInput](docs/ResetPasswordInput.md)
- [Rfq](docs/Rfq.md)
- [RfqAwardInput](docs/RfqAwardInput.md)
- [RfqComparison](docs/RfqComparison.md)
- [RfqComparisonDelivery](docs/RfqComparisonDelivery.md)
- [RfqComparisonDeliveryOffer](docs/RfqComparisonDeliveryOffer.md)
- [RfqComparisonLine](docs/RfqComparisonLine.md)
- [RfqComparisonOffer](docs/RfqComparisonOffer.md)
- [RfqComparisonResponse](docs/RfqComparisonResponse.md)
- [RfqComparisonVendor](docs/RfqComparisonVendor.md)
- [RfqDelivery](docs/RfqDelivery.md)
- [RfqDeliveryInput](docs/RfqDeliveryInput.md)
- [RfqDocument](docs/RfqDocument.md)
- [RfqDocumentResponse](docs/RfqDocumentResponse.md)
- [RfqInput](docs/RfqInput.md)
- [RfqLine](docs/RfqLine.md)
- [RfqLineInput](docs/RfqLineInput.md)
- [RfqListResponse](docs/RfqListResponse.md)
- [RfqPriceBreak](docs/RfqPriceBreak.md)
- [RfqPriceBreakInput](docs/RfqPriceBreakInput.md)
- [RfqQuote](docs/RfqQuote.md)
- [RfqQuoteDelivery](docs/RfqQuoteDelivery.md)
- [RfqQuoteDeliveryInput](docs/RfqQuoteDeliveryInput.md)
- [RfqQuoteInput](docs/RfqQuoteInput.md)
- [RfqQuoteLine](docs/RfqQuoteLine.md)
- [RfqQuoteLineInput](docs/RfqQuoteLineInput.md)
- [RfqQuoteLineWarning](docs/RfqQuoteLineWarning.md)
- [RfqQuoteResponse](docs/RfqQuoteResponse.md)
- [RfqQuoteUpdate](docs/RfqQuoteUpdate.md)
- [RfqResponse](docs/RfqResponse.md)
- [RfqSendInput](docs/RfqSendInput.md)
- [RfqUpdate](docs/RfqUpdate.md)
- [Role](docs/Role.md)
- [RoleInput](docs/RoleInput.md)
- [RoleListResponse](docs/RoleListResponse.md)
- [RoleResponse](docs/RoleResponse.md)
- [RoleUpdate](docs/RoleUpdate.md)
- [SalesOrder](docs/SalesOrder.md)
- [SalesOrderInput](docs/SalesOrderInput.md)
- [SalesOrderLine](docs/SalesOrderLine.md)
- [SalesOrderListResponse](docs/SalesOrderListResponse.md)
- [SalesOrderResponse](docs/SalesOrderResponse.md)
- [SalesOrderUpdate](docs/SalesOrderUpdate.md)
- [SeatAdditionInput](docs/SeatAdditionInput.md)
- [SeatPrice](docs/SeatPrice.md)
- [SeatPriceListResponse](docs/SeatPriceListResponse.md)
- [SettingsMenu](docs/SettingsMenu.md)
- [SettingsMenuItem](docs/SettingsMenuItem.md)
- [StockAdjustment](docs/StockAdjustment.md)
- [StockAdjustmentInput](docs/StockAdjustmentInput.md)
- [StockAdjustmentInputLinesInner](docs/StockAdjustmentInputLinesInner.md)
- [StockAdjustmentLinesInner](docs/StockAdjustmentLinesInner.md)
- [StockAdjustmentListResponse](docs/StockAdjustmentListResponse.md)
- [StockAdjustmentResponse](docs/StockAdjustmentResponse.md)
- [StockCard](docs/StockCard.md)
- [StockCardResponse](docs/StockCardResponse.md)
- [StockLevel](docs/StockLevel.md)
- [StockLevelListResponse](docs/StockLevelListResponse.md)
- [StockMovement](docs/StockMovement.md)
- [StockMovementListResponse](docs/StockMovementListResponse.md)
- [StockTransfer](docs/StockTransfer.md)
- [StockTransferInput](docs/StockTransferInput.md)
- [StockTransferLinesInner](docs/StockTransferLinesInner.md)
- [StockTransferListResponse](docs/StockTransferListResponse.md)
- [StockTransferResponse](docs/StockTransferResponse.md)
- [SubscribeInput](docs/SubscribeInput.md)
- [Subscription](docs/Subscription.md)
- [SubscriptionResponse](docs/SubscriptionResponse.md)
- [SubscriptionUpdate](docs/SubscriptionUpdate.md)
- [SwitchTenantInput](docs/SwitchTenantInput.md)
- [SwitchTenantResponse](docs/SwitchTenantResponse.md)
- [TaxExport](docs/TaxExport.md)
- [TaxExportInput](docs/TaxExportInput.md)
- [TaxExportResponse](docs/TaxExportResponse.md)
- [TaxInvoice](docs/TaxInvoice.md)
- [TaxInvoiceListResponse](docs/TaxInvoiceListResponse.md)
- [TaxInvoiceResponse](docs/TaxInvoiceResponse.md)
- [TaxInvoiceUpdate](docs/TaxInvoiceUpdate.md)
- [TaxRate](docs/TaxRate.md)
- [TaxRateInput](docs/TaxRateInput.md)
- [TaxRateListResponse](docs/TaxRateListResponse.md)
- [TaxRateResponse](docs/TaxRateResponse.md)
- [TaxRateUpdate](docs/TaxRateUpdate.md)
- [TaxSettings](docs/TaxSettings.md)
- [TaxSettingsResponse](docs/TaxSettingsResponse.md)
- [TaxSettingsUpdate](docs/TaxSettingsUpdate.md)
- [TaxWithholding](docs/TaxWithholding.md)
- [TaxWithholdingInput](docs/TaxWithholdingInput.md)
- [TaxWithholdingListResponse](docs/TaxWithholdingListResponse.md)
- [TaxWithholdingResponse](docs/TaxWithholdingResponse.md)
- [Tenant](docs/Tenant.md)
- [TenantCreateResponse](docs/TenantCreateResponse.md)
- [TenantInput](docs/TenantInput.md)
- [TenantRef](docs/TenantRef.md)
- [TenantResponse](docs/TenantResponse.md)
- [TenantSession](docs/TenantSession.md)
- [TenantSummary](docs/TenantSummary.md)
- [TenantUpdate](docs/TenantUpdate.md)
- [ThreeWayMatch](docs/ThreeWayMatch.md)
- [ThreeWayMatchLinesInner](docs/ThreeWayMatchLinesInner.md)
- [ThreeWayMatchResponse](docs/ThreeWayMatchResponse.md)
- [TokenPair](docs/TokenPair.md)
- [TokenPairResponse](docs/TokenPairResponse.md)
- [TrialBalance](docs/TrialBalance.md)
- [TrialBalanceResponse](docs/TrialBalanceResponse.md)
- [TrialBalanceRowsInner](docs/TrialBalanceRowsInner.md)
- [Usage](docs/Usage.md)
- [UsageAlertSettings](docs/UsageAlertSettings.md)
- [UsageAlertSettingsResponse](docs/UsageAlertSettingsResponse.md)
- [UsageAlertSettingsUpdate](docs/UsageAlertSettingsUpdate.md)
- [UsagePeriod](docs/UsagePeriod.md)
- [UsagePeriodListResponse](docs/UsagePeriodListResponse.md)
- [UsageRateLimit](docs/UsageRateLimit.md)
- [UsageResponse](docs/UsageResponse.md)
- [UsageSummary](docs/UsageSummary.md)
- [UsageSummaryBreakdownInner](docs/UsageSummaryBreakdownInner.md)
- [UsageSummaryResponse](docs/UsageSummaryResponse.md)
- [User](docs/User.md)
- [UserInput](docs/UserInput.md)
- [UserListResponse](docs/UserListResponse.md)
- [UserPermissionGrant](docs/UserPermissionGrant.md)
- [UserPermissions](docs/UserPermissions.md)
- [UserPermissionsInput](docs/UserPermissionsInput.md)
- [UserPermissionsInputGrantsInner](docs/UserPermissionsInputGrantsInner.md)
- [UserPermissionsResponse](docs/UserPermissionsResponse.md)
- [UserResponse](docs/UserResponse.md)
- [UserUpdate](docs/UserUpdate.md)
- [VendorInput](docs/VendorInput.md)
- [VendorListResponse](docs/VendorListResponse.md)
- [VendorResponse](docs/VendorResponse.md)
- [VendorUpdate](docs/VendorUpdate.md)
- [VerifyEmailInput](docs/VerifyEmailInput.md)
- [VerifyEmailMeta](docs/VerifyEmailMeta.md)
- [VerifyEmailResponse](docs/VerifyEmailResponse.md)
- [Warehouse](docs/Warehouse.md)
- [WarehouseInput](docs/WarehouseInput.md)
- [WarehouseListResponse](docs/WarehouseListResponse.md)
- [WarehouseResponse](docs/WarehouseResponse.md)
- [WarehouseUpdate](docs/WarehouseUpdate.md)
- [Webhook](docs/Webhook.md)
- [WebhookDelivery](docs/WebhookDelivery.md)
- [WebhookDeliveryListResponse](docs/WebhookDeliveryListResponse.md)
- [WebhookDeliveryResponse](docs/WebhookDeliveryResponse.md)
- [WebhookEventType](docs/WebhookEventType.md)
- [WebhookEventTypeListResponse](docs/WebhookEventTypeListResponse.md)
- [WebhookInput](docs/WebhookInput.md)
- [WebhookListResponse](docs/WebhookListResponse.md)
- [WebhookResponse](docs/WebhookResponse.md)
- [WebhookTestInput](docs/WebhookTestInput.md)
- [WebhookUpdate](docs/WebhookUpdate.md)
- [WebhookWithSecret](docs/WebhookWithSecret.md)
- [WebhookWithSecretResponse](docs/WebhookWithSecretResponse.md)
- [WithholdingReport](docs/WithholdingReport.md)
- [WithholdingReportLinesInner](docs/WithholdingReportLinesInner.md)
- [WithholdingReportResponse](docs/WithholdingReportResponse.md)
- [XenditCallback](docs/XenditCallback.md)
- [XenditCallbackData](docs/XenditCallbackData.md)

### Authorization


Authentication schemes defined for the API:
<a id="UserJWT"></a>
#### UserJWT


- **Type**: HTTP Bearer Token authentication (JWT)
<a id="ApiKeyAuth"></a>
#### ApiKeyAuth


- **Type**: HTTP Bearer Token authentication
<a id="PlatformKey"></a>
#### PlatformKey


- **Type**: API key
- **API key parameter name**: `X-Platform-Key`
- **Location**: HTTP header

## About

This TypeScript SDK client supports the [Fetch API](https://fetch.spec.whatwg.org/)
and is automatically generated by the
[OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.0.0-draft`
- Package version: `1.0.0`
- Generator version: `7.26.0`
- Build package: `org.openapitools.codegen.languages.TypeScriptFetchClientCodegen`

The generated npm module supports the following:

- Environments
  * Node.js
  * Webpack
  * Browserify
- Language levels
  * ES5 - you must have a Promises/A+ library installed
  * ES6
- Module systems
  * CommonJS
  * ES6 module system


## Development

### Building

To build the TypeScript source code, you need to have Node.js and npm installed.
After cloning the repository, navigate to the project directory and run:

```bash
npm install
npm run build
```

### Publishing

Once you've built the package, you can publish it to npm:

```bash
npm publish
```

## License

[]()
