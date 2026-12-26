# Circle QA — 2026-12-26T13:27Z

Run: https://github.com/krnch/circle-product-test/actions/runs/51953990053 (public-smoke: failure, logged-in-journey: failure)

| job | case | status | note |
|---|---|---|---|
| public | login_ui | FAIL |  |
| public | register_ui | FAIL |  |
| public | signup_validation | FAIL |  |
| public | catalog_ui | BLOCKED | auth_only_route |
| public | console_errors | BLOCKED | vm_only |
| public | perf_timings | PASS |  |
| public | a11y_basics | PASS |  |
| public | navigation | FAIL |  |
| public | payment | BLOCKED |  |
| auth | catalog_ui | BLOCKED | login_failed |
| auth | auth_login | FAIL | locator.fill: Timeout 15000ms exceeded. url=/login auth=refresh:401,code/options:200,oauth/providers:200 |
| auth | auth_browse | BLOCKED | login_failed |
| auth | auth_reload | BLOCKED | login_failed |
| auth | auth_logout | BLOCKED | login_failed |
