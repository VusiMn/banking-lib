# banking-lib

`banking-lib` contains reusable errors and logging utilities extracted for use across the banking applications. The current release is `v1.0.2`.

Intended consumers:

- [Banking API](https://github.com/VusiMn/banking)
- [Banking authorization API](https://github.com/VusiMn/banking-auth)

## Install

```sh
go get github.com/vusimn/banking-lib@v1.0.2
```

The module targets Go 1.27 or later.

## Packages

### `errs`

`errs.AppError` represents an application error with an HTTP status code and message. Its JSON fields are `code` and `message`.

```go
package handlers

import (
	"encoding/json"
	"net/http"

	"github.com/vusimn/banking-lib/errs"
)

func writeValidationError(w http.ResponseWriter) {
	appErr := errs.NewValidationError("The account request is invalid")
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(appErr.Code)
	_ = json.NewEncoder(w).Encode(appErr)
}
```

Available constructors:

| Constructor | HTTP status |
| --- | ---: |
| `errs.NewBadRequestError(message)` | 400 |
| `errs.NewNotFoundError(message)` | 404 |
| `errs.NewUnexpectedError(message)` | 500 |
| `errs.NewValidationError(message)` | 422 |
| `errs.NewAuthenticationError(message)` | 401 |
| `errs.NewAuthorizationError(message)` | 403 |

`AppError.AsMessage()` returns a copy containing the message without the status code.

### `logger`

`logger` provides package-level `Info`, `Debug`, and `Error` functions backed by Uber Zap's production logger. Log timestamps use ISO 8601 format.

```go
package service

import (
	"github.com/vusimn/banking-lib/logger"
	"go.uber.org/zap"
)

func logAccountCreated(accountID int64) {
	logger.Info("account created", zap.Int64("account_id", accountID))
}
```

Each logger function accepts a message and optional `zap.Field` values.

## Consumer integration

Import the packages a service needs from this module, for example `github.com/vusimn/banking-lib/errs` or `github.com/vusimn/banking-lib/logger`. The two linked banking applications are the intended consumers of these shared utilities.

**Integration note:** The `banking-auth` repository's current `go.mod` declares `github.com/ashishjuyal/banking-lib v1.0.2`, rather than this module path. Update that dependency to `github.com/vusimn/banking-lib@v1.0.2` if `banking-auth` should consume this release.

## Release and tag updates

After committing the changes for a release, create a version tag at that commit and push the branch and that specific tag:

```sh
git tag v1.0.2
git push origin main
git push origin v1.0.2
```

Use a new version for each release (for example, `v1.0.3` for the next patch release). Published tags should not be changed; if a published release needs a correction, create and publish a new version instead. Pushing a specific tag avoids publishing other local tags unintentionally.