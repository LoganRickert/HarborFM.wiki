# Login and registration

## Signing in

1. Open the HarborFM login page (e.g. `/login` or the “Sign in” link).
2. Enter your **email** and **password**.
3. If you have two-factor authentication enabled, you’ll be prompted for your 2FA code after the password. See [Two-factor auth](two-factor-auth.md).

After a successful login you’re taken to the dashboard.

<img width="1353" height="882" alt="image" src="https://github.com/user-attachments/assets/f8168e88-6001-4a66-8eed-ffcad467ea63" />

**Troubleshooting:** If you see "Server not set up yet," the instance hasn’t been initialized. Open the one-time setup URL from the server logs. See [Getting started](../getting-started.md). For repeated failed logins, the server may temporarily ban your IP; see [Troubleshooting](../admin-and-settings/troubleshooting.md) and the main [README](../../blob/main/README.md).

---

## Registration

Whether new users can create accounts is controlled by the instance admin in **Settings**. If **account registration** is enabled:

1. Open the **Register** link from the login page.
2. Enter email, username (if required), and password.
3. Complete any verification step (e.g. email verification) if the instance has it enabled.
4. Sign in with your new account.

If registration is disabled, only existing users (or users invited by an admin or collaborator) can use the instance.

<img width="991" height="720" alt="image" src="https://github.com/user-attachments/assets/e5a0e118-f441-4c11-9501-87841209e023" />

---

## See also

- [Two-factor auth](two-factor-auth.md)
- [Password reset](password-reset.md)
- [Profile and API keys](profile-and-api-keys.md)
- [Getting started](../getting-started.md)
