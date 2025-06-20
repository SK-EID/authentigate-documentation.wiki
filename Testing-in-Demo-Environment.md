Authentigate offers two options for testing in the demo environment:

1. Explore the user experience (UX/UI)
2. Integrate your system for technical testing

## Option 1: View UX and UI in Demo Environment
Try out the Authentigate flow and user experience directly in your browser - no registration needed.

### How to Try It:
1. Open the demo client page: https://oidc.demo.sk.ee/sample-rp/
2. Set the parameters on the demo page:
> * alco123 – test age verification (e.g., for alcohol purchase)
> * bank321 – test authentication (e.g., for logging in)
> * Scope – select which attributes to request
> * Age comparator – used when age_over or age_under are selected
> * Language – choose your preferred language
> * Demo client – select the client setup to simulate
3. Choose an authentication method:
>*[Smart-ID Demo Accounts](https://github.com/SK-EID/smart-id-documentation/wiki/Environment-technical-parameters#test-accounts-for-automated-testing)
>>Example:
>>Personal number (Lithuania): 50001029996
>*[Mobile-ID Demo Accounts](https://github.com/SK-EID/MID/wiki/Test-number-for-automated-testing-in-DEMO)
>>Example:
>>Mobile: +372 00000766
>>Personal number: 60001019906
4. Start the authentication process. When the verification code appears, wait a few seconds—after successful authentication, you’ll be redirected to the demo client page.

You can also [create your own Smart-ID demo account](https://github.com/SK-EID/smart-id-documentation/wiki/Smart-ID-demo#getting-started) if needed