## Introduction

`@ibenvandeveire/types-authentication` provides shared TypeScript types used by `@ibenvandeveire/ngx-authentication` and your own authentication services.

These types describe the shape of an authentication response, including the authenticated user, session (features and permissions) and optional metadata.

## Installation

Install the package first:

```shell
npm install @ibenvandeveire/types-authentication
```

## Versioning and build information

This package will follow a semver-like format, `major.minor.patch`, in which:

- `major`: Introduces new features and breaking changes
- `minor`: Introduces new features and non-breaking changes
- `patch`: Fixes bugs and other issues

## Contents

### AuthenticationResponse

The `AuthenticationResponse` type is a generic interface that combines three parts of the authentication state:

| Part | Description |
| ---- | ----------- |
| `user` | The authenticated user object |
| `session` | The session, including features and permissions |
| `metadata` | Optional metadata returned by the authentication API |

```typescript
import {
	AuthenticatedUserSession,
	AuthenticationResponse,
} from '@ibenvandeveire/types-authentication';

interface User {
	name: string;
}

interface Metadata {
	requestPassword: boolean;
}

type Features = 'A' | 'B';
type Permissions = 'Admin' | 'User';

type SignInResponse = AuthenticationResponse<
	User,
	AuthenticatedUserSession<Features, Permissions>,
	Metadata
>;
```

### AuthenticatedUserSession

The `AuthenticatedUserSession` type describes the session of an authenticated user. It is generic over the feature keys and permission keys your application supports.

```typescript
import { AuthenticatedUserSession } from '@ibenvandeveire/types-authentication';

type Features = 'A' | 'B';
type Permissions = 'Admin' | 'User';

type Session = AuthenticatedUserSession<Features, Permissions>;

// Example session value:
const session: Session = {
	features: ['A'],
	permissions: ['User'],
};
```

### Usage with ngx-authentication

When implementing `NgxAuthenticationAbstractService`, pass your `AuthenticationResponse` type as the first generic parameter. See the [ngx-authentication](ngx‐authentication.md) documentation for a full setup example.
