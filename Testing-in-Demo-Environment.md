# Testing in Demo Environment

Authentigate offers two options for testing in the demo environment:

1. **Explore the user experience (UX/UI)**
2. **Integrate your system for technical testing**


## Option 1: View UX and UI in Demo Environment

Try out the Authentigate flow and user experience directly in your browser — no registration needed.

### How to Try It

1. Open the demo client page:  
   [https://oidc.demo.sk.ee/sample-rp/](https://oidc.demo.sk.ee/sample-rp/)

2. Set the parameters on the demo page:
   - **Scope** – select which attributes to request
   - **Age comparator** – used when `age_over` or `age_under` are selected
   - **Language** – choose your preferred language
   - **Demo client** – select the client setup to simulate:
      - **alco123** – test age verification (e.g., for alcohol purchase)
      - **bank321** – test authentication (e.g., for logging in)

3. Choose an authentication method:
   - [Smart-ID Demo Accounts](https://github.com/SK-EID/smart-id-documentation/wiki/Environment-technical-parameters#test-accounts-for-automated-testing)  
     Example:  
     Personal number (Lithuania): `50001029996`
   - [Mobile-ID Demo Accounts](https://github.com/SK-EID/MID/wiki/Test-number-for-automated-testing-in-DEMO)  
     Example:  
     Mobile: `+372 00000766`  
     Personal number: `60001019906`

4. Start the authentication process. When the verification code appears, wait a few seconds — after successful authentication, you’ll be redirected to the demo client page.

> You can also [create your own Smart-ID demo account](https://github.com/SK-EID/smart-id-documentation/wiki/Smart-ID-demo#getting-started) if needed.


## Option 2: Test Integration with Demo Environment

If you want to test how Authentigate works within your own system setup, we support demo integrations **without needing a signed contract**.

### Steps to Get Started

1. Request demo access via our e-service portal:  
   [e-Service Portal](https://portal.skidsolutions.eu/order/authentication-signing?tab=authentigate)  

2. Select the **"Demo Plan"** (free of charge).

3. In the order form, include your test environment details.  
   See section [2. Client Registration](https://github.com/SK-EID/acs-documentation?tab=readme-ov-file#2-client-registration) in the Authentigate documentation.

4. Once your access is configured, you’ll receive a confirmation.

5. Set up the integration between your test system and our demo environment.

6. Start testing using section [3. API Specifications](https://github.com/SK-EID/acs-documentation?tab=readme-ov-file#3-api-specifications).

### Demo Accounts and Technical Parameters

- [Smart-ID Test Accounts](https://github.com/SK-EID/smart-id-documentation/wiki/Environment-technical-parameters#test-accounts-for-automated-testing)
- [Mobile-ID Test Accounts](https://github.com/SK-EID/MID/wiki/Test-number-for-automated-testing-in-DEMO)
- Full list of [Demo Environment Technical Parameters](https://github.com/SK-EID/authentigate-documentation/wiki/Environment-technical-parameters)

> You can also [create your own Smart-ID demo account](https://github.com/SK-EID/smart-id-documentation/wiki/Smart-ID-demo#getting-started) - NB! Smart-ID Basic (NQ) accounts do not function with Authentigate, so please use Smart-ID Qualified (Q) accounts for testing
