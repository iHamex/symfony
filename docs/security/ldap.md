# LDAP

Symfony's LDAP component integrates with the security system to authenticate users against an LDAP or Active Directory server. Instead of storing passwords in your database, you verify credentials against the directory. This chapter covers LDAP configuration, user providers, hybrid approaches, edge cases, and troubleshooting.

## What You Will Learn

- How to configure the LDAP component and connect to a directory server
- How to use the LDAP user provider for authentication
- How to combine LDAP with a local user entity (hybrid approach)
- Active Directory specifics
- Edge cases: connection failures, referral chasing, attribute mapping
- Troubleshooting common LDAP issues

## Prerequisites

You should understand authentication, firewalls, and user providers. Basic knowledge of LDAP concepts (DN, attributes, bind) is helpful.

---

## Concept: LDAP Authentication

**LDAP** (Lightweight Directory Access Protocol) is a protocol for accessing directory services. Organizations often use LDAP or Active Directory to centralize user accounts. When a user logs in, your application connects to the LDAP server and attempts to **bind** (authenticate) with the user's credentials. If the bind succeeds, the user is authenticated.

Symfony's LDAP component provides:

- Connection management
- User search and attribute retrieval
- Integration with the security system via the LDAP user provider

---

## Context: Why LDAP Matters

Many enterprises require applications to use existing directory services. Users have one set of credentials for email, file shares, and internal applications. LDAP integration lets your Symfony application reuse those credentials without duplicating user data or passwords.

---

## Installing the LDAP Component

```bash
composer require symfony/ldap symfony/security-ldap
```

The `symfony/ldap` package provides the client; `symfony/security-ldap` provides the user provider and authenticator integration.

---

## Configuring the LDAP Connection

=== "The Code"

    ```php
    <?php

    // config/packages/ldap.php

    use Symfony\Config\LdapConfig;

    return static function (LdapConfig $ldap): void {
        $ldap->connection('default')
            ->host('%env(LDAP_HOST)%')
            ->port(389)
            ->encryption('none')
            ->options([
                'referrals' => false,
            ]);
    };
    ```

=== "The Explanation"

    - **connection('default')**: Defines a named connection. Use this name when configuring the user provider.
    - **host** and **port**: LDAP server address. Use 636 for LDAPS.
    - **encryption**: `none`, `ssl`, or `tls` for secure connections.
    - **referrals**: Set to `false` to disable referral chasing, which can cause issues with some servers.

=== "The Terminal Output"

    ```bash
    php bin/console debug:config ldap
    # default: { host: ..., port: 389, encryption: none }
    ```

---

## LDAP User Provider

The LDAP user provider searches the directory for a user matching the login identifier, then loads their attributes. It returns an `LdapUser` object that implements `UserInterface`.

=== "The Code"

    ```php
    <?php

    // config/packages/security.php

    use Symfony\Config\SecurityConfig;

    return static function (SecurityConfig $security): void {
        $security->provider('ldap_users')
            ->ldap()
                ->ldap('default')
                ->baseDn('dc=example,dc=com')
                ->searchDn('ou=users')
                ->searchAttribute('uid')
                ->defaultRoles(['ROLE_USER'])
                ->extraFields(['mail', 'displayName']);
    };
    ```

=== "The Explanation"

    - **baseDn**: The root of the directory tree to search.
    - **searchDn**: Subtree for user search (e.g. `ou=users`).
    - **searchAttribute**: The attribute used as the login identifier (e.g. `uid`, `mail`).
    - **extraFields**: Additional attributes to load into the user object.

=== "The Terminal Output"

    ```bash
    php bin/console debug:config security providers
    # ldap_users: { ldap: default, base_dn: dc=example,dc=com, ... }
    ```

---

## Form Login with LDAP

Configure the firewall to use the LDAP user provider and form login:

```php
$security->firewall('main')
    ->provider('ldap_users')
    ->formLogin()
        ->loginPath('app_login')
        ->checkPath('app_login');
```

The form login authenticator will:

1. Take the username and password from the form
2. Use the LDAP user provider to find the user and verify the password via LDAP bind
3. Create a security token with the loaded user

---

## Hybrid: LDAP + Local User Entity

Some applications need LDAP for authentication but also store local user data (preferences, roles) in a database. Use a **chain user provider** or a custom user provider that loads from LDAP first, then enriches with database data.

```php
$security->provider('ldap_users')
    ->ldap()
        ->ldap('default')
        ->baseDn('dc=example,dc=com')
        ->searchDn('ou=users')
        ->searchAttribute('uid');

$security->provider('app_user_provider')
    ->entity()
        ->class(\App\Entity\User::class)
        ->property('email');

$security->provider('chain_provider')
    ->chain()
        ->providers(['ldap_users', 'app_user_provider']);

$security->firewall('main')
    ->provider('chain_provider')
    ->formLogin();
```

The chain provider tries each provider in order. If LDAP authenticates the user, the LDAP user is used. You can also implement a custom user provider that loads from LDAP, then fetches or creates a local `User` entity and returns that instead.

---

## Active Directory

For Active Directory, the configuration is similar. Common adjustments:

- **searchAttribute**: Often `sAMAccountName` or `userPrincipalName`
- **baseDn**: Your AD domain, e.g. `dc=company,dc=local`
- **encryption**: Use `ssl` or `tls` for secure connections

!!! note "Active Directory Configuration"
    Active Directory uses different attribute names than generic LDAP. The `sAMAccountName` is typically the Windows login name; `userPrincipalName` is often the email-style identifier (user@domain.com).

```php
$ldap->connection('ad')
    ->host('dc.company.local')
    ->port(636)
    ->encryption('ssl');

$security->provider('ad_users')
    ->ldap()
        ->ldap('ad')
        ->baseDn('dc=company,dc=local')
        ->searchDn('ou=Users,dc=company,dc=local')
        ->searchAttribute('sAMAccountName');
```

---

## Edge Cases and Pitfalls

| Edge Case | Cause | Solution |
|-----------|-------|----------|
| Connection timeout | Firewall, wrong host/port | Verify LDAP server is reachable; use `ldap://` or `ldaps://` in host |
| Invalid credentials (false positive) | Wrong search DN or attribute | Ensure `searchDn` and `searchAttribute` match your directory schema |
| Referral errors | AD with multiple domains | Set `referrals => false` in connection options |
| User not found | Case sensitivity | LDAP is often case-insensitive; ensure identifier format matches |
| Bind fails with "Operations error" | AD requires secure bind first | Use `encryption: tls` or `ssl` |
| Extra attributes empty | Attribute not in schema or wrong name | Use `ldapsearch` to verify attribute names |

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| "Invalid credentials" (LDAP 49) | Wrong password or account locked |
| "Can't contact LDAP server" | Check host, port, firewall; try `ldap://` explicitly |
| "No such object" | Wrong baseDn or searchDn |
| "Invalid DN syntax" | Check DN format; special chars in RDN |
| "Stronger auth required" | Enable TLS/SSL |

Test the connection with a simple bind:

```php
// In a test command or controller
$this->ldap->bind('cn=admin,dc=example,dc=com', 'password');
```

---

## Summary

- **LDAP connection**: Configure host, port, encryption. Disable referrals if needed.
- **LDAP user provider**: Set baseDn, searchDn, searchAttribute. Use `extraFields` for additional attributes.
- **Hybrid**: Chain provider or custom provider to combine LDAP auth with local User entity.
- **Active Directory**: Use `sAMAccountName` or `userPrincipalName`; enable SSL/TLS.
