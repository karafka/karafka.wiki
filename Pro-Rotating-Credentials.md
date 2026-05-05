> [!IMPORTANT]
> GitHub Wiki is just a mirror of our [online](https://karafka.io/docs/Pro-Rotating-Credentials) documentation.
>
> We highly recommend using our website [docs](https://karafka.io/docs/Pro-Rotating-Credentials) due to Github Wiki limitations. Only some illustrations, links, screencasts, and code examples will work here, and the formatting may be broken.
>
> Additionally, this wiki is only periodically synced and may be slightly outdated compared to the website documentation.
>
> Please use [https://karafka.io/docs/Pro-Rotating-Credentials](https://karafka.io/docs/Pro-Rotating-Credentials).

---


If your credentials leak due to internal or external incidents, you should rotate them.

## Rotating the Primary Credential

To rotate your primary (main) credential:

1. Go to your license credentials page.

    <p align="center">
      <img src="https://karafka.io/assets/misc/printscreens/gems_license_page.png" />
    </p>

1. Press the "Rotate" button next to the main credential.

1. Read the disclaimers.

    <p align="center">
      <img src="https://karafka.io/assets/misc/printscreens/gems_rotate_page.png" />
    </p>

1. Press the "I understand. Send me an email with the rotation link." button.

1. Click on the link received in the email.

1. View your new credentials and replace them in your Gemfile and any other place where you use them.

## Rotating Additional Credentials

If you use [additional credentials](Pro-Getting-Started#additional-credentials) (e.g. for CI or development environments), each one can be rotated independently from the license page. Press the "Rotate" button next to the specific credential you want to rotate and follow the same email confirmation flow. Only the rotated credential is affected; all other credentials remain unchanged.

---

## See Also

- [Pro Security](Pro-Security) - Security best practices
- [Deployment](Infrastructure-Deployment) - Deployment strategies and best practices
- [AWS MSK Guide](Infrastructure-AWS-MSK-Guide) - AWS MSK integration guide
